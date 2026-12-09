---
layout: post
title: "Temperatūras monitorings bez mākoņa: sistēma uz jūsu servera"
description: "Kāpēc uzņēmumi uztur LoRaWAN temperatūras un mitruma monitoringu uz sava servera: arhitektūra, trauksmes un ieviešana bez abonementa."
date: 2026-12-09 10:00:00 +0200
slug: temperaturas-monitorings-bez-makona
lang: lv
category: "Ceļvedis"
image: /assets/img/posts/temperature-monitoring-on-premise.webp
image_alt: "TEKTELIC KONA Micro vārteja, TUNDRA un COMFORT sensori"
translations:
  lt: https://blog.tektelic.lt/temperaturos-stebejimas-be-debesijos/
  lv: https://blog.tektelic.lv/temperaturas-monitorings-bez-makona/
  et: https://tektelic.ee/blogi/temperatuuri-seire-ilma-pilveta/
  fi: https://tektelic.fi/blogi/lampotilan-valvonta-ilman-pilvea/
---
Pārtikas, farmācijas un loģistikas uzņēmumiem temperatūras monitorings nav izvēles jautājums. Katrai aukstuma kamerai, ledusskapim un saldētavai jāpaliek noteiktajās robežās, un ierakstiem jābūt gataviem nākamajam auditam. Lielākā daļa bezvadu monitoringa piedāvājumu šodien ir mākoņpakalpojumi ar ikmēneša maksu. Ja IT nodaļa vēlas, lai ražošanas dati paliktu lokālajā tīklā, ir cits ceļš: privāts LoRaWAN tīkls un uzraudzības platforma, kas uzstādīta uz uzņēmuma paša servera.

## Kāpēc monitoringu turēt uz sava servera

- **Dati paliek pie jums.** Mērījumi, trauksmes un vēsture tiek glabāti uz jūsu servera un atvērti pārlūkā lokālajā tīklā.
- **Bez abonementa.** Platformai ir vienreizēja licence; nav ikmēneša mākoņa maksas par sensoru vai lietotāju.
- **Atbilst stingrai IT politikai.** Nav ārēju kontu, dati neiziet ārpus uzņēmuma, un jūsu IT komanda kontrolē serveri un tā rezerves kopijas.
- **Nav atkarības no ārēja pakalpojuma.** Tīkla serveris un platforma darbojas lokāli, tāpēc datu ierakstīšana nav atkarīga no trešās puses mākoņa.

## Kā izskatās arhitektūra

**Sensori.** [TEKTELIC COMFORT](https://tektelic.lv/produkti/comfort) sensori mēra mēreni vēsas un vēsas telpas. Industriālie [TEKTELIC TUNDRA](https://tektelic.lv/produkti/tundra) sensori (IP67) aptver aukstuma kameras, ledusskapjus, saldētavas un konteinerus. Pēc noklusējuma mērījums notiek ik pēc 30 minūtēm (attālināti iestatāms līdz 5 minūtēm), un sliekšņa pārsniegums tiek nosūtīts nekavējoties. TUNDRA glabā mērījumus lokālajā atmiņā un pēc savienojuma zuduma tos nosūta atkārtoti, tāpēc vēsturē nerodas robi.

**Vārtejas.** [KONA Micro](https://tektelic.lv/produkti/kona-micro) iekštelpu vārtejas ar Ethernet un LTE rezervi uztver radiosignālus. Parasti dažas iekštelpu vārtejas pārklāj visu objektu; ja kāds punkts paliek ārpus zonas, var pievienot papildu vai āra vārteju.

**Serveris.** LoRaWAN tīkla serveris, MQTT brokeris un uzraudzības platforma darbojas kā Docker lietotnes vienā virtuālajā mašīnā (2 vCPU, 4 GB RAM, 50 GB disks, Ubuntu 22.04 LTS vai jaunāka).

## Kas jāspēj platformai

- paneļi pa zonām un mērpunktiem;
- sliekšņi un trauksmes aizture katram punktam, lai durvju atvēršana neizraisītu viltus trauksmi;
- eskalācija pa e-pastu un SMS vairākos līmeņos, piemēram, maiņas meistars, ražošanas vadītājs, pēc tam direktors;
- ikdienas Excel atskaite pa e-pastu kvalitātes komandai;
- lietotāju konti ar lomās balstītām tiesībām;
- audita žurnāls par trauksmēm, apstiprinājumiem un konfigurācijas izmaiņām;
- neierobežota datu vēsture.

## Kā norit projekts

1. **Mērpunktu saraksts.** Kopā nosakām mērpunktus un to sliekšņus.
2. **Aprīkojums.** Sensori un vārtejas tiek piegādāti gatavi montāžai, ar montāžas instrukciju. Jūsu komanda tos uzstāda; pēc pieprasījuma montāžu uz vietas var veikt vietējais montētājs.
3. **Attālināta nodošana ekspluatācijā.** Mēs konfigurējam vārtejas, tīkla serveri un MQTT datu plūsmu, izvietojam un nostiprinām platformu uz jūsu servera, iestatām rezerves kopijas un pārbaudām katru punktu.
4. **Nodošana.** Attālināta apmācība, lietotāja rokasgrāmata un nodošanas atskaite.

Pirms nodošanas ekspluatācijā sagatavojiet virtuālo mašīnu ar administratora piekļuvi, SMTP releju e-pastam, SMS API kontu uz uzņēmuma vārda un LTE SIM kartes vārtejām.

## Īpaši zemas temperatūras un verificēšana

Saldētavām, kas darbojas daudz zemāk par parastu saldētavu temperatūru, nepieciešams raidītājs ar ārējo zondi atbilstošam diapazonam; modelis katram projektam tiek saskaņots ar ražotāju. Sensori tiek piegādāti ar ražotāja kalibrēšanas datiem un ES atbilstības deklarācijām. Oficiālu metroloģisko verificēšanu veic akreditēta laboratorija, un mēs varam palīdzēt ar kontaktu.

## Viens piegādātājs no A līdz Z

No mērpunktu saraksta līdz darbojošai sistēmai — sensori, vārtejas, tīkls, platforma un apmācība no vienas komandas. Skatiet pilnu [risinājuma lapu](https://tektelic.lv/risinajumi/temperaturas-mitruma-monitorings-bez-makona) vai pieprasiet piedāvājumu savam objektam.

TEKTELIC produktus Latvijā piegādā 0g Baltics SIA.
