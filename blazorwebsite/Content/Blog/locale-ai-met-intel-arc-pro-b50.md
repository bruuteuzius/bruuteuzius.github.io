---
title: Betsy
lead: en (Twents) tegen je huis praten
published: 2026-05-25
tags: [homelab, llm, ollama, lemonade, home-assistant]
authors:
    - name: "bruuteuzius"
      gitHubUserName: "bruuteuzius"
---

## Wat? Waarom?!
We hebben nu al een tijdje een spraak assistent in huis, in de vorm van [Home Assistant Voice Preview](https://www.home-assistant.io/voice-pe/).
Werkt als een tierelier, maar het is wel allemaal Engelstalig. Ik heb een paar automations gemaakt die getriggered worden door bepaalde zinnen.
Subobtimaal maar het werkt. De basis dingen zoals een timer zetten, lampen uit of aan doen werkt allemaal prima, maar ik wil meer.
En ik heb er ook nog geen LLM aan gekoppeld, dus ik kan er ook geen gesprekken mee voeren of vragen aan stellen.
"Okay Nabu" vind ik ook niet echt een toffe wake-word. [GUPPI](https://bobiverse.fandom.com/wiki/GUPPI) is geen optie want te nerdy. "Hey Jarvis" heeft iedereen al en ik heb nooit Doctor Who gekeken.

Mijn wens is: Het huis smart-home opdrachten geven in het Twents, of in ieder geval in het Nederlands.

Wat moet er gebeuren?
- Een LLM draaien op een server in huis, zodat ik niet afhankelijk ben van externe API's.
- Waarschijnlijk Ollama of llama.cpp gebruiken om aan Home Assistant te koppelen.
- Een wake-word instellen dat ik leuk vind.
- Een model vinden dat goed Nederlands kan, enigszins snel is en in de VRAM van de GPU past.
- Dat model aanpassen en/of Twents voeren?

## LLM draaien op een server in huis

### De hardware

#### De server
Ik heb al een nasischijf (zie eerder [blog](blog/project-bamischijf-2)). Dat was een Jonsbo N2, maar ik had me bedacht dat daar geen normale videokaart
in kan. Dan zou ik een low-profile kaart nodig hebben. Dus ik heb een Jonsbo N3 gekocht en de N2 verkocht aan een enthousiaste
zelfbouwer. De N3 heeft ruimte voor 2 PCI kaarten met normaal formaat. Of een videokaart die 2 slotplates in beslag neemt :)

#### De videokaart
Na lang zoeken heb ik uiteindelijk een [Intel Arc B50](https://tweakers.net/pricewatch/2283478/intel-arc-pro-b50.html) gekocht toen die redelijk mee viel
qua prijs. Alles overzetten was een gedoe. Het leek wel een open hart operatie : 

![](media/jonsbo-n2-naar-n3.png)

Maar uiteindelijk draait alles weer. Het enige probleem is: de kaart krijg ik nog niet aan de praat.
De drivers zijn nog niet helemaal up-to-date met debian 13 en ik moet in de BIOS nog BAR aanzetten.
Daarvoor heb ik de NAS een keer afgesloten, mee naar zolder genomen (waar monitor, toetsenbord en muis staan)
en geprobeerd de BIOS te benaderen. Maar dat lukte niet omdat de Intel Arc nu natuurlijk de main GPU is, maar ik heb geen
hdmi naar mini-dp kabel. En ik heb eerlijk gezegd ook geen zin meer om de boel steeds compleet af te sluiten en naar boven 
te sjouwen als ik een aanpassing in de BIOS moet doen. Dus ik heb de NAS maar weer teruggezet boven de meterkast.

#### Een KVM
Na wat zoekwerk heb ik dit apparaatje gekocht: [Luckfox pico kvm](https://www.amazon.nl/dp/B0FRFWR5PM?ref_=pe_151259371_1319653121_t_fed_asin_title)

![](media/pico2.png)

Nu kan ik eindelijk bij de BIOS. Ik heb de BAR gezet en een reboot gedaan. Op afstand! Hoe vet.

![](media/bar.png)

### De software
#### Docker
Ik heb ervoor gekozen om ollama in een docker container te draaien. Mijn setup is geen fancy kubernetes oid, maar gewoon een paar docker compose files in de home folder. De docker-data staat in een filesystem.

```yaml
services:
  ollama:
    image: ollama/ollama
    container_name: ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - /pool/models:/root/.ollama
    environment:
      - OLLAMA_INTEL_GPU=ON
      - OLLAMA_CONTEXT_LENGTH=65536
      - ONEAPI_DEVICE_SELECTOR=offed:gpu
      - LD_LIBRARY_PATH=/opt/intel/oneapi/tcm/1.5/lib:/opt/intel/oneapi/umf/1.1/lib:/opt/intel/oneapi/tcm/1.5/env/../lib:/opt/intel/oneapi/tbb/2023.1/env/../lib/intel64/gcc4.8:/opt/intel/oneapi/mkl/2026.1/lib:/opt/intel/oneapi/debugger/2026.1/opt/debugger/lib:/opt/intel/oneapi/compiler/2026.1/opt/compiler/lib:/usr/lib/x86_64-linux-gnu
      - OLLAMA_HOST=0.0.0.0:11434
    devices:
      - /dev/dri:/dev/dri 
    network_mode: "host"
```

Dat lijpe library path is om de drivers van de openapi GPU te kunnen gebruiken. 

Een `docker compose up` en in de container een model pullen en klaar is kees : `docker exec -it ollama ollama run qwen3.5`

Check of Ollama op de nasischijf draait (misschien nog poort 11434 open zetten in `ufw`) :

![](media/ollama-running.png)

## Ollama en home assistant
Peuleschil, gewoon de ollama integration installeren en een model kiezen. 
![](media/ollama.png)

Daarna in Home Assistant Settings, Voice Assistants, 1tje toevoegen en Ollama als conversation agent kiezen. Mijn collega heeft daar een mooie [blogpost](https://nickvanraaij.com/blog/ai-and-home-assistant) voor geschreven.
Ik dacht ik doe ook qwen2.5:3b, dan heb ik nog ruimte over en die is lekker snel op mijn GPU. Het resultaat is best ok! Ik had net het model geladen en stel mijn testvraag : 
"Why is the sky blue?" Het duurde in totaal 4 seconden voordat ik een heel verhaal terugkreeg van Nabu... Niet slecht toch? Maar jeetje wat een tekst. En Engels. Nouwja de basis is er. 

![](media/ok-nabu.MOV) 

#### Kleine sidestep
Mijn nasischijf heeft natuurlijk een moederbord met een videokaart. Maar het is een server, die heeft geen videokaart nodig. Ga ik ook niet gebruiken want : KVM. Dus voor Piper (TTS) kan ik een App (docker) op de raspberry pi installeren, maar ik heb hiervoor een docker-compose op mijn nasischijf gemaakt en opgespind : 

```yaml
services:
  wyoming-piper-igpu:
    container_name: wyoming-piper-igpu
    image: rhasspy/wyoming-piper
    command: --voice en_US-hfc_female-medium
    volumes:
      - ${DOCKER}/piper-data:/data
    ports:
      - "10200:10200"
    restart: unless-stopped
```

Whisper (STT) in dezelfde docker-compose lukte me niet, omdat ik geen geschikte docker compose kon vinden, dus heb ik zelf maar een docker image geknutseld en die opgespind : 

```yaml
services:
  whisper-cpp:
    container_name: whisper-cpp-igpu
    build:
      context: ./whisper-cpp
      args:
        - WHISPER_CPP_VERSION=1.7.4
        - BUILD_FROM=intel/oneapi:2025.0.1-0-devel-ubuntu24.04
    restart: unless-stopped
    depends_on:
      model-download:
        condition: service_completed_successfully
    # Change user to the one that will run the container
    user: 1000:100
    group_add:
      # Change this number to match your "render" host group id
      # You can get the id number by running: getent group render
      - "105"
    security_opt:
      - no-new-privileges:true
    volumes:
      - type: bind
      # Please change /path/to/models to a real directory the user the service is running as can read and write to
      # Make sure to do the same for model-download service too
        source: /pool/docker/whisper-models
        target: /models
    networks:
      whisper: {}
    hostname: whispercpp
    devices:
      - /dev/dri:/dev/dri
    environment:
      - SYCL_CACHE_PERSISTENT=1
      - SYCL_CACHE_DIR=/models/sycl_cache
      - SYCL_DEVICE_ALLOWLIST=BackendName:level_zero
    command: build/bin/whisper-server -l ${WHISPER_LANG} -bs ${WHISPER_BEAM_SIZE} -m /models/ggml-${WHISPER_MODEL}.bin --host 0.0.0.0 --port 8910 --suppress-nst --prompt "${WHISPER_PROMPT}"
  wyoming-api:
    container_name: wyoming-api-igpu
    build:
      context: ./wyoming-api
      args:
        - BUILD_FROM=debian:bookworm-slim
    restart: unless-stopped
    depends_on:
      whisper-cpp:
        condition: service_started
    security_opt:
      - no-new-privileges:true
    # Change user to the one that will run the container
    user: 1000:100
    networks:
      whisper: {}
    ports:
      - 7891:7891
    command: script/run --uri tcp://0.0.0.0:7891 --api http://whispercpp:8910/inference
  model-download:
    security_opt:
      - no-new-privileges:true
    user: 1000:100
    build:
      context: ./model-download
    volumes:
      - type: bind
      # Please change /path/to/models to a real directory the user the service is running as can read and write to
      # Make sure to do the same for whisper-cpp service too
        source: /pool/docker/whisper-models
        target: /models
    restart: no
    networks:
      whisper: {}
    environment:
      - MODEL=${WHISPER_MODEL}
networks:
  whisper: {}
```

Dit scheelt (uit ervaring) maar 1 seconde tegenover de Wyoming protocollen als App (docker container) op de Raspberry Pi zelf in Home Assistant installeert.

Voor nu is dit eerst even genoeg geblogged. Later pas ik deze post aan voor de volgende onderwerpen, ik ga nu eerst een test-periode in met een Engelstalige Nabu.

## Update 15-12-2026

> _Die test-periode is iets uitgelopen. Een half jaar later is er zoveel veranderd dat er van de setup hierboven bijna niks meer over is. Tijd voor een update!_

### Dag Ollama, hallo Lemonade
Eind augustus kwam ik [Lemonade Server](https://lemonade-server.ai/) tegen. Nieuwer en fancier dan Ollama, en het kan meerdere modellen tegelijk draaien. Het gebruikt llama.cpp met Vulkan, dus het werkt gewoon op de Intel Arc. En Whisper zit er ook in. Eén server voor het taalmodel én voor spraak-naar-tekst, tegelijk geladen.
Geen lijp library path meer en geen zelfgeknutselde whisper docker image. Beide docker-composes van hierboven zijn inmiddels uitgecommentarieerd.

Lemonade draait trouwens niet in docker, maar gewoon als `.deb` package met een systemd service op de nasischijf. Vond ik eerst een beetje vloeken in de kerk, maar het werkt prima.
Voor Home Assistant is er een [Lemonade integratie](https://github.com/rubixhacker/lemonade-home-assistant) (via HACS) die meteen een conversation agent, STT en TTS levert. Peuleschil, weer.

Alleen Piper draait nog in docker. Die praat inmiddels wel Nederlands (nou ja, Vlaams) :

```yaml
services:
  wyoming-piper-igpu:
    container_name: wyoming-piper-igpu
    image: rhasspy/wyoming-piper
    command: --voice nl_BE-nathalie-medium
    volumes:
      - ${DOCKER}/piper-data:/data
    ports:
      - "10200:10200"
    restart: unless-stopped
```

De pipeline is nu dus: wake-word op de Voice PE → Whisper Large v3 Turbo (in Lemonade, in het Nederlands, met een prompt vol woorden die bij ons huis horen) → LLM in Lemonade → Piper met Nathalie.

## Nederlands model zoeken/aanpassen
Ik begon met **Gemma 4 12B**. Prima Nederlands, maar die vrat zoveel geheugen dat ie na een tijdje grotendeels in swap stond. Lekker snel dan. Toen ben ik overgestapt op **Qwen3.5-9B**, met het "nadenken" uit. Past ruim op de kaart naast Whisper, en een antwoord op "Wat is de hoofdstad van Australië?" komt binnen 2 à 4 seconden. In het Nederlands! Geen lappen Engelse tekst meer.

### Nabu kan praten, maar niks doen
Toen kwam ik erachter dat Nabu alleen de lampen uit deed als ik precies de zin zei waar een automation op triggert. Zei ik "Wil je de rolluiken alleen aan de voorkant en zijkant naar beneden doen?" dan kreeg ik een heel vaag verhaal terug. Iets als : "Ik kan niet zien hoeveel rolluiken er zijn, want dat hangt af van je specifieke huis". Ehh ja, precies daarom vraag ik het jou 🤬

Oorzaak: bij de Lemonade conversation agent stond de **Home Assistant LLM API** leeg. Het model zag dus helemaal geen apparaten en kon alleen kletsen. Een vinkje bij "Assist" en ineens heeft ie tools. Daarna heb ik de lijst met blootgestelde entities flink uitgedund. Er stonden er 138 open, inclusief schijftemperaturen van de NAS en een `scene.new_scene`. Dat is allemaal ruis voor een 9B modelletje.

Wat ik ook leerde: zo'n klein model zegt heel vrolijk "Ik heb de lamp aangezet" zonder dat ie ook maar iets heeft aangezet. Dus nooit het antwoord van Nabu geloven, altijd checken of de lamp ook echt aan is. De prompt van de agent is daarom vrij streng geworden:

- Bedien het huis ALLEEN via tools, roep eerst de tool aan en antwoord daarna pas.
- Meerdere apparaten? Eén aanroep per apparaat.
- Rolluiken dicht/naar beneden = uit, open/omhoog = aan, en altijd met de naam erbij (anders gaan ze allemaal 😅).
- Je weet NIET hoe laat het is, vraag eerst de tijd op. Nabu dacht namelijk dat het 16:38 was terwijl het 19:55 was.
- Korte Nederlandse antwoorden, het wordt toch uitgesproken.

### Eigen tools
Sommige dingen kan Assist uit zichzelf niet, dus daar heb ik scripts voor gemaakt die het LLM als tool kan gebruiken:

- **Opdracht op tijdstip**: "vannacht om 4 uur doe de tuinverlichting uit" of "over 15 minuten ...". Er zit een ingebouwde tool in HA voor (`schedule_command`), maar Qwen stuurde daar steeds lege argumenten naar. Zes keer achter elkaar. Dus eigen script.
- **Vaatwasser starten**: met programma (eco, nachtwas, intensief enz.) en optioneel een starttijd. Werkt alleen als "Start op afstand" aanstaat en de deur dicht is, dat zegt Nabu er dan netjes bij.
- **Film/serie toevoegen**: zoekt de film op in Radarr (of serie in Sonarr) en zet hem in de lijst. Grappig detail: het eerste zoekresultaat voor "The Fast and the Furious" is een film uit 1954. Het script kiest nu de exacte titel met de meeste stemmen, en dan krijg je gewoon die uit 2001.

Belangrijk truukje: zo'n script moet meteen terugkomen, anders zit het LLM te wachten tot 4 uur 's nachts. Het rekent dus het tijdstip uit, geeft het wachten door aan een tweede script en antwoordt direct "Gepland". Nadeel: een herstart van HA en de planning is weg.

### Server disconnected?!
Met tools kwam er een nieuw probleem: "Error talking to Lemonade Server: Server disconnected". Altijd precies na een tool-aanroep. Na veel zoeken bleek dat de server de verbinding dichtgooit na een gestreamd antwoord, terwijl hij wel zegt dat ie hem open houdt (keep-alive). Home Assistant hergebruikt die verbinding voor het tweede verzoek met het resultaat van de tool... en die is dan al dicht.
Oplossing: een klein python proxytje tussen HA en Lemonade dat bij elk antwoord gewoon `Connection: close` meestuurt. Lelijk, maar het werkt.

Later nog een keer een rood lampje op de Voice PE na het wake-word: de proxy gaf een gecomprimeerd antwoord door zonder te zeggen dat het gecomprimeerd was. De Lemonade integratie snapte er niks van en dan is er ineens ook geen spraak-naar-tekst meer. Ook weer opgelost in de proxy.

### Groter model: Qwen4-35B-A3B
Een collega wees me erop dat je tegenwoordig ook modellen kan draaien die niet helemaal in je VRAM passen. **Qwen4-35B-A3B** is 35B groot, maar rekent per woord maar met ±3B (Mixture of Experts). De experts van een deel van de lagen kun je dan in het gewone werkgeheugen zetten en de rest op de kaart. Mijn nasischijf heeft 64GB geheugen, dus dat kan.

Lemonade's eigen llama.cpp kende dat model nog niet, dus die draait nu met een losse llama-server (Vulkan build) naast Lemonade :

```bash
./llama-server \
  -m ~/llm/models/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  -ngl 99 -ncmoe 26 -fa on -t 6 \
  -c 131072 -np 2 --kv-unified -ctk q8_0 -ctv q8_0 \
  --spec-type draft-mtp --spec-draft-n-max 2 \
  --jinja --chat-template-kwargs '{"enable_thinking":false}'
```

`-ncmoe 26` betekent: de experts van de eerste 26 lagen in het werkgeheugen. Minder kan, dan is ie iets sneller, maar dan past de context van 131k niet meer op de kaart. Dat levert ±14-15 tokens per seconde op voor tekst en wat meer voor code. Niet supersnel, maar wel een stuk slimmer dan de 9B.

Qwen4 heeft de 9B dus vervangen. Whisper + Qwen4 past precies in de 16GB, voor de 9B is er geen plek meer naast. De proxy stuurt alle verzoeken voor het oude model gewoon door naar Qwen4, dus Home Assistant merkt daar niks van. Mocht Qwen4 toch tegenvallen, dan kan ik met een scriptje terug :

```bash
llm-mode status   # welk model draait er
llm-mode qwen35   # terug naar Qwen3.5-9B (±10 seconden)
llm-mode qwen4    # weer Qwen4-35B-A3B (±1 minuut opstarten)
```
 Een spraakopdracht duurt met Qwen4 ±4-9 seconden, met de 9B was dat 1-3 seconden. Om te voorkomen dat de eerste opdracht na een herstart 45 seconden duurt, stuur ik bij het opstarten meteen een nep-verzoek met de hele HA prompt erin. Dan staat die alvast in de cache.

## Een ander wake-word
Ehh ja. Het is nog steeds "Okay Nabu" 😅 En de grap is: mijn voice pipeline heet ondertussen gewoon GUPPI. Te nerdy dus, maar toch gedaan.

Maar de titel van deze post verraadt het al: ik wil "Hé Betsy" zeggen. Dus ik ben gaan uitzoeken hoe dat moet.

#### Waarom dat niet zomaar kan
De Voice PE luistert zelf naar het wake-word, op het apparaatje, met [microWakeWord](https://github.com/kahrendt/microWakeWord). Er gaat dus niks naar de server totdat je het wake-word zegt. Top voor je privacy, maar in het menu kun je alleen kiezen uit "Okay Nabu", "Hey Jarvis" en "Hey Mycroft".
Ik heb ook de openWakeWord app in Home Assistant draaien, die doet het wake-word op de server. Maar daar zijn alleen Engelse modellen voor en de Voice PE gebruikt die standaard niet. Dus dat schiet niet op.

#### Het plan
1. **Een "Hé Betsy" model trainen.** Dat kan in de cloud via [microwakeword.com](https://microwakeword.com/), die kan ook met Nederlandse stemmen trainen. Of lokaal met de [WakeWord Trainer voor Apple Silicon](https://github.com/TaterTotterson/microWakeWord-Trainer-AppleSilicon) op mijn MacBook. Daar kan ik er ook mijn eigen stem bij inspreken. Intel Arc wordt (natuurlijk) niet ondersteund 😥 Je krijgt een `.tflite` model van ±50KB en een json file.
2. **De Voice PE adopteren in de ESPHome Device Builder** (die app draait al in Home Assistant). Dan maak je je eigen firmware, bovenop de officiële.
3. **Het model toevoegen** aan de yaml van het apparaatje, naast de standaard wake-words :

```yaml
packages:
  voice_pe: github://esphome/home-assistant-voice-pe/home-assistant-voice.yaml

micro_wake_word:
  models:
    - model: /config/esphome/hey_betsy.json
      id: hey_betsy
```

4. **Flashen** en dan staat "Hé Betsy" gewoon in het wake-word dropdownmenu van het apparaat in Home Assistant.

De Voice PE kan trouwens twee wake-words tegelijk. Dus "Okay Nabu" blijft als tweede wake-word staan, voor als Betsy even doof is.

Wel opletten: een tweelettergrepig woord als alleen "Betsy" gaat vaker per ongeluk af, daarom "Hé Betsy". En vanaf nu onderhoud ik mijn eigen firmware, updates gaan dan via de ESPHome Device Builder in plaats van automatisch. Ik ben benieuwd hoe goed zo'n zelf getraind model het doet ten opzichte van Okay Nabu.

## Model aanpassen voor Twents
Daar ben ik nog niet aan toegekomen. Qwen4 kan prima Nederlands, maar van dialect (en humor) bakt ie nog niet zoveel. Twents praten tegen je huis is dus nog toekomstmuziek. Wordt vervolgd!
