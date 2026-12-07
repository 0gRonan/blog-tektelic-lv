---
layout: post
title: "Enerģijas taupīšana ēkās: LoRaWAN sensori, kas papildina esošo BMS"
description: "Kā CO2, klātbūtnes un temperatūras LoRaWAN sensori palīdz samazināt apkures, ventilācijas un apgaismojuma izmaksas, nemainot esošo BMS."
date: 2026-12-07 08:00:00 +0200
slug: energijas-taupisana-ekas-lorawan-bms
lang: lv
category: "Ceļvedis"
image: /assets/img/posts/building-energy-efficiency-lorawan-bms.webp
image_alt: "Roka tur spuldzi ar CO2, ūdens un enerģijas ikonām — enerģijas taupīšana ēkās"
image_source: https://tektelic.com/expertise/energy-efficiency-with-iot-solutions/
translations:
  lt: https://blog.tektelic.lt/energijos-taupymas-pastatuose-lorawan-bms/
  lv: https://blog.tektelic.lv/energijas-taupisana-ekas-lorawan-bms/
  et: https://tektelic.ee/blogi/hoonete-energiasaast-lorawan-bms/
  fi: https://tektelic.fi/blogi/rakennusten-energiansaasto-lorawan-bms/
---

Apkures maksa un elektrības rēķini ēku pārvaldniekiem sen vairs nav tikai kārtējā izdevumu pozīcija. Enerģija ir kļuvusi par sviru, no kuras atkarīga rentabilitāte, ilgtspējas mērķi un darba vides kvalitāte. Lielākajai daļai organizāciju jau ir ēkas vadības sistēma (BMS), taču tā bieži neredz tur, kur enerģija patiešām tiek izšķiesta — atsevišķās telpās. Šajā rakstā, balstoties uz TEKTELIC pieredzi, skaidrojam, kā bezvadu LoRaWAN sensori papildina esošo BMS un no kurienes rodas enerģijas ietaupījums.

## Kāpēc BMS telpu līmenī ir „akla“

Pēc TEKTELIC datiem, kas atsaucas uz IEA, ēkas patērē aptuveni 30 % no pasaules galīgās enerģijas un vairāk nekā pusi no pasaulē patērētās elektroenerģijas. Ēkās lielākā patēriņa daļa parasti ir apkurei, ventilācijai un gaisa kondicionēšanai (HVAC) — bieži ap 35 %. Tāpēc pat neliels efektivitātes pieaugums būtiski ietekmē ekspluatācijas izmaksas.

Tradicionālā BMS tika veidota centralizētai vadībai pa stāviem un zonām, nevis nepārtrauktiem mērījumiem katrā telpā. Biežākās nepilnības:

- nav klātbūtnē balstītas vadības telpas vai zonas līmenī;
- trūkst CO2 un gaisa kvalitātes mērījumu telpās, lai ventilāciju vadītu pēc pieprasījuma;
- maz izmantotas telpas tiek pārkurinātas vai pārdzesētas;
- apkope reaģē uz bojājumiem, nevis tos paredz.

Jaunu vadu punktu ierīkošana jau iekārtotās telpās ir dārga, traucē darbu, bet vecākās ēkās dažreiz nav iespējama. Tāpēc daudzi projekti apstājas pēc pilotfāzes.

## Kāpēc LoRaWAN der ēkām

LoRaWAN ir radīts lielam darbības attālumam un mazam enerģijas patēriņam. Tas darbojas zem 1 GHz frekvencēs, tāpēc signāls iziet cauri sienām un pārsegumiem. Dažas vārtejas bieži nosedz vairākstāvu ēku, un zvaigznes topoloģijai nav vajadzīga sarežģīta tīklveida (mesh) uzturēšana. Tipiski LoRaWAN sensori no baterijas darbojas 5–10 un vairāk gadus, savienojums ir šifrēts ar AES-128, un standarts nepiesaista vienam piegādātājam.

## Dati tieši jūsu BMS

TEKTELIC vārtejās ir iebūvēts LoRaWAN tīkla serveris (LNS). Sensoru dati — temperatūra, CO2, klātbūtne, noplūdes, vibrācija, enerģijas patēriņš — nonāk BMS caur BACnet/IP, Modbus TCP (ar Node-RED), MQTT/HTTP vai REST API. Tie izskatās kā parasti BACnet vai Modbus objekti, tāpēc parādās tajās pašās shēmās, tendencēs un trauksmēs, piemēram, Niagara, Honeywell, Schneider vai Siemens platformās. Vairāk — mūsu [BMS integrācijas](https://tektelic.lv/risinajumi/bms-integracija) lapā.

## No kurienes rodas ietaupījums

- **Pieprasījuma vadīta ventilācija (DCV) pēc CO2.** Saskaņā ar TEKTELIC citētajiem lauka un modelēšanas pētījumiem ventilācijas enerģijas ietaupījums ir aptuveni 9–33 % atkarībā no klimata un sākuma stāvokļa.
- **Vadība pēc klātbūtnes.** Apgaismojuma vadības metaanalīzes uzrāda vidēji ap 24–30 % ietaupījumu; HVAC klātbūtnes stratēģijas daudzos pētījumos dod papildu efektu.
- **Mērījumi katrā telpā** ļauj vairs nekurināt un nedzesēt maz izmantotas zonas un saskaņot gaisa apmaiņu ar reālo vajadzību.
- **Mazāks risks:** noplūžu noteikšana un motoru un sūkņu vibrācijas vai temperatūras uzraudzība palīdz plānot apkopi.

TEKTELIC iesaka sākt ar [CO2 monitoringu](https://tektelic.lv/risinajumi/co2-monitorings): CO2, klātbūtnes un temperatūras un mitruma sensori uzreiz ļauj ieviest DCV, iestatījumu samazināšanu ārpus darba laika un komforta rādītājus.

## Praktisks piemērs un iekārtas

Francijas BACS dekrēts paredz, ka lielās komercēkās jābūt automātiskām vadības sistēmām, kas uzskaita enerģijas patēriņu un automātiski regulē apkuri, dzesēšanu un apgaismojumu. TEKTELIC šādiem projektiem piedāvā [KONA Micro](https://tektelic.lv/produkti/kona-micro) vārteju ar rezerves bateriju un sensorus: [BREEZE-V](https://tektelic.lv/produkti/breeze-v) (CO2, temperatūra, mitrums, apgaismojums, spiediens, klātbūtne), [COMFORT](https://tektelic.lv/produkti/comfort) (temperatūra, mitrums, apgaismojums, noplūde), VIVID (klātbūtne, temperatūra un mitrums) un [TUNDRA](https://tektelic.lv/produkti/tundra) (no –40 °C līdz +70 °C).

## Ieviešana 90 dienās

1. **1.–30. diena:** pilotprojekts stāvos ar lielāko potenciālu — vārtejas un CO2, klātbūtnes un temperatūras sensori, punktu sasaiste ar BMS.
2. **31.–60. diena:** DCV un klātbūtnē balstīti grafiki, noplūžu sensori riska vietās, bāzes rādītāju (kWh/m², gaisa apmaiņa pret CO2, sūdzības) noteikšana.
3. **61.–90. diena:** to pašu profilu pārnešana uz citiem stāviem un ēkām, ikmēneša enerģijas un gaisa kvalitātes pārskati.

Secinājums ir vienkāršs: enerģijas taupīšanai nav jāmaina BMS — vajag labākus datus sistēmā, ko jau izmantojat.

TEKTELIC produktus Latvijā piegādā 0g Baltics SIA.

Avots un foto: [TEKTELIC](https://tektelic.com/expertise/energy-efficiency-with-iot-solutions/)
