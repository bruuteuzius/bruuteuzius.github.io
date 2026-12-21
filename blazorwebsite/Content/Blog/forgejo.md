---
title: Van GitHub naar Forgejo
lead: alles naar huis, behalve dit blog
published: 2026-12-21
tags: [homelab, git, forgejo, docker, ci]
authors:
    - name: "bruuteuzius"
      gitHubUserName: "bruuteuzius"
---

## Wat? Waarom?!
In 2020 schreef ik in [docker galore](blog/docker-galore) dat ik nog van plan was om "jenkins, gitea en sonarqube" te gaan draaien.
Nou, zes jaar later is het dan eindelijk zover. Een beetje. Het is geen Gitea geworden maar [Forgejo](https://forgejo.org/), de community fork van Gitea.
En Jenkins is het ook niet geworden, maar daarover zo meer.

Forgejo draait sinds november op de nasischijf. Eerst alleen voor een paar private repo's met mijn docker-compose files en scripts.
Maar de rest van mijn code stond nog gewoon op GitHub. De volleybal app, wat oude SQL-dingen, mijn Obsidian vault, noem maar op.
Terwijl die nasischijf hier toch al staat te zoemen boven de meterkast. Net als met [home-assistant](blog/locale-ai-met-intel-arc-pro-b50): het liefst alles lokaal. Speelt misschien ook wel klein beetje mee dat er zo'n gekke meneer met wazig kapsel allemaal dingen vindt van dingen.

Het plan:
- Al mijn eigen repo's van GitHub naar Forgejo. Echt de repo's die ik zelf heb gemaakt, niet de forks van anderen.
- Met issues, pull requests en releases erbij, niet alleen de code.
- Daarna alles van GitHub af. Behalve dit blog, want dat draait op GitHub Pages.
- De CI/CD en de dependency updates werkend krijgen op Forgejo.

## Forgejo draaien
Peuleschil. Gewoon een service erbij in een docker-compose file:

```yaml
  forgejo:
    image: codeberg.org/forgejo/forgejo:17
    container_name: forgejo
    environment:
      - USER_UID=${PUID}
      - USER_GID=${PGID}
    restart: always
    volumes:
      - ${DOCKER}/forgejo:/data
      - /etc/localtime:/etc/localtime:ro
    ports:
      - '3000:3000'
      - '222:22'
```

Poort 222 voor ssh, omdat poort 22 al bezet is door de nasischijf zelf.

## De verhuizing
Het verhuizen zelf heb ik niet met de hand gedaan. Dat heeft Hermes, mijn AI-assistent, voor me gedaan. Ik heb gevraagd of hij al mijn repo's naar Forgejo wilde halen en ze daarna van GitHub wilde verwijderen. Klaar is kees. Nouwja, bijna.

Forgejo heeft een ingebouwde migratie die met GitHub kan praten. Je geeft een GitHub-token mee en Forgejo haalt niet alleen de git-historie op, maar ook issues, labels, milestones, pull requests en releases. Per repo komt het neer op één API-call:

```json
POST /api/v1/repos/migrate
{
  "clone_addr": "https://github.com/bruuteuzius/<repo>.git",
  "service": "github",
  "auth_token": "<github-token>",
  "repo_owner": "bruuteuzius",
  "repo_name": "<repo>",
  "private": true,
  "mirror": false,
  "issues": true, "labels": true, "milestones": true,
  "pull_requests": true, "releases": true, "lfs": true
}
```

`mirror: false` omdat het een verhuizing is en geen kopie die GitHub blijft volgen. Wat op GitHub publiek was, is op Forgejo ook publiek, en wat privé was, bleef privé.

12 van de 14 repo's waren zo binnen. En toen kwam VolleybalTasks. Die had 14 issues en... 1.542 pull requests. Jeetje. Bijna allemaal van Dependabot (zie [Dependabot](blog/dependabot), daar komen we nog op terug). GitHub geeft die maar mondjesmaat vrij, dus dat duurde wel even. Geïmporteerde PR's hebben op Forgejo trouwens "Ghost" als auteur, omdat die GitHub-gebruiker hier niet bestaat. Een beetje spooky. 😅

Voordat er ook maar iets van GitHub af ging, is per repo gecontroleerd of alle branches, tags, issues, PR's en releases op Forgejo hetzelfde waren als op GitHub. Pas toen alles klopte zijn ze verwijderd: de 14 eigen repo's én 9 oude forks waar ik toch niks meer mee deed. Om repo's te mogen verwijderen moest het GitHub-token eerst nog het recht `delete_repo` krijgen. Dat moest ik zelf goedkeuren met een device-code. Prima, liever zo dan andersom.

Op GitHub staat nu nog precies één repo: dit blog.

## Wat er stuk ging
Natuurlijk gaat er altijd wat stuk. Dingen die nog naar GitHub wezen:

- **De Azure-deploy** van de volleybal app ging via GitHub Actions. Weg is weg. Dat wist ik vooraf, dus daar moest een vervanger voor komen (zie hieronder).
- **Dependabot** bestaat alleen op GitHub. Forgejo doet helemaal niets met `.github/dependabot.yml`. Er stond ook nog een `renovate.json` in de repo, maar daar draaide niks mee.
- **Scripts die `gh` gebruiken** vallen om met `GraphQL: Could not resolve to a Repository`. Logisch, die repo is er niet meer.
- **Mijn eigen `~/.gitconfig`** had nog een `insteadOf`-regel die elke https-URL naar GitHub stiekem omzette naar ssh. Mijn ssh-keys werden door GitHub niet meer geaccepteerd, dus updates van andere tools die van GitHub komen faalden ineens. Regel eruit, opgelost.
- **De Obsidian vault** synct nu naar Forgejo. De systemd-service heet alleen nog steeds "Sync Obsidian vault to GitHub". Boeie, het werkt.

## CI/CD met Forgejo Actions
Forgejo heeft [Forgejo Actions](https://forgejo.org/docs/latest/user/actions/), wat erg lijkt op GitHub Actions. Dus geen Jenkins nodig. Je hebt er wel een runner bij nodig, en die draait ook gewoon in docker op de nasischijf:

```yaml
services:
  forgejo-runner:
    container_name: forgejo-runner
    image: data.forgejo.org/forgejo/runner:12
    command: forgejo-runner --config /data/config.yml daemon
    user: "1000:1000"
    group_add:
      - "989" # docker
    environment:
      - DOCKER_HOST=unix:///var/run/docker.sock
    network_mode: bridge
    restart: unless-stopped
    volumes:
      - ${DOCKER}/forgejo-runner:/data
      - /var/run/docker.sock:/var/run/docker.sock
```

De docker socket zit erin zodat deploy-jobs containers op de nasischijf kunnen bouwen en herstarten. Let op: dat geeft jobs effectief root op de host. Voor mijn eigen repo's in mijn eigen huis vind ik dat prima.

De jobs draaien in het `catthehacker/ubuntu:act-24.04` image. Ik gebruik geen `uses:` GitHub-actions meer: de checkout is gewoon een git-stap tegen de lokale Forgejo.

```yaml
      - name: Checkout
        run: |
          git init -q .
          AUTH=$(printf 'x-access-token:%s' "$TOKEN" | base64 -w0)
          git -c http.extraHeader="Authorization: Basic $AUTH" fetch -q --depth=1 "$FORGEJO_URL/${{ github.repository }}.git" "${{ github.sha }}"
          git checkout -q --detach FETCH_HEAD
        env:
          TOKEN: ${{ github.token }}
```

En .NET komt uit de `mcr.microsoft.com/dotnet/sdk` container. Geen afhankelijkheid meer van wat er toevallig op GitHub staat.

De pipeline van de volleybal app ziet er nu zo uit:
- Pull request naar master: build en unittests, de status staat netjes bij de PR.
- Merge naar master: build, tests, docker image, deploy naar pre-prod en dan Playwright-tests tegen pre-prod.
- Naar productie gaat alleen met de hand, met een aparte workflow.

Pre-prod en prod draaien dus allebei op de nasischijf, in plaats van in Azure. Het versienummer van de build staat in de footer van de app en op `/versie`, zodat ik altijd zie wat er draait.

Eén ding moest ik nog wel inregelen: de runner mag per job maximaal 8 van de 20 cores gebruiken. Een flinke build met Playwright erbij trok de load anders boven de 20, en dan krijg ik een mailtje van OpenMediaVault. 🤬

## Renovate in plaats van Dependabot
In 2020 schreef ik in de [Dependabot](blog/dependabot)-post:

> _Wat ik nog niet direct voor elkaar heb is dat dependabot zn eigen pullrequests ook merged zodra de unittests zijn gelukt. Ga ik nog even uitzoeken, kom ik nog op terug._

Zes jaar later: ik kom erop terug! 😁 Op Forgejo gebruik ik [Renovate](https://docs.renovatebot.com/). Die draait elke nacht als een gewone workflow, met `docker run ghcr.io/renovatebot/renovate`. En die kan wél zijn eigen PR's mergen:

```json
"packageRules": [
  {
    "matchUpdateTypes": ["minor", "patch", "pin", "digest"],
    "automerge": true,
    "automergeType": "pr"
  }
],
"platformAutomerge": false
```

Kleine updates worden automatisch gemerged zodra de CI groen is. Renovate doet dat bij de volgende run, en als er een conflict is rebaset hij zelf. Major updates blijven open, die wil ik zelf zien. Daar draait op zondag nog een aparte job voor.

Een valkuil: als Renovate een fout krijgt bij het praten met Forgejo, stopt hij wel, maar eindigt hij toch met exitcode 0. Groene job, niks gedaan. Hmmmz. Dus nu kijkt de workflow zelf in de log of er een `ERROR` of `Host error` in staat, en maakt de job dan rood.

## De guppi's
Renovate heeft een eigen gebruiker nodig in Forgejo, zodat je ziet welke PR's van de bot komen. Die heet `guppi`. Ja, [GUPPI](https://bobiverse.fandom.com/wiki/GUPPI). 

En het zijn er inmiddels drie geworden:
- **guppi**: alleen Renovate, voor de dependency updates.
- **guppi-coder**: als Hermes code schrijft, doet hij dat als guppi-coder. Eigen branch, eigen PR.
- **guppi-reviewer**: reviewt PR's met een echt oordeel, approve of request changes. Die draait op het lokale model van Betsy.

Met een `CODEOWNERS`-bestand krijgt elke PR automatisch een reviewer. En met branch protection op master mag alleen ik pushen en mergen. Dus de bots kunnen voorstellen wat ze willen, maar ik druk op de knop. Hoe vet.

Kijk, ben al best druk :) En soms is guppi druk :)

![](media/forgejo.png)

## En toen?!
- Dit blog staat nog op GitHub. Dat mag voorlopig zo blijven, GitHub Pages werkt prima.
- De naam van die Obsidian sync-service. Ooit.

Wordt vervolgd!
