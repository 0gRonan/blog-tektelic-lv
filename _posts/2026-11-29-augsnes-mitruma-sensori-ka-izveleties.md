---
layout: post
title: "Kā izvēlēties augsnes mitruma sensoru"
description: "Ar ko atšķiras tilpuma ūdens saturs un augsnes ūdens spriegums, kādā dziļumā montēt sensoru un kā LoRaWAN nodod datus no lauka."
date: 2026-11-29 09:00:00 +0200
slug: augsnes-mitruma-sensori-ka-izveleties
lang: lv
category: "Ceļvedis"
image: /assets/img/posts/soil-moisture-sensors.webp
image_alt: "Augsnes mitruma sensors sakņu zonā, paredzēts laistīšanas lēmumiem"
image_source: https://tektelic.com/expertise/soil-moisture-sensors/
translations:
  lt: https://blog.tektelic.lt/dirvozemio-dregmes-jutikliai-kaip-pasirinkti/
  lv: https://blog.tektelic.lv/augsnes-mitruma-sensori-ka-izveleties/
  et: https://tektelic.ee/blogi/mullaniiskuse-andurid-kuidas-valida/
  fi: https://tektelic.fi/blogi/maankosteusanturit-kuinka-valita/
---

Laistīšana pēc kalendāra vai pēc augsnes virsmas izskata bieži atstāj svarīgus jautājumus bez atbildes: vai ūdens sasniedza dziļākās saknes, vai tas jau iztecējis cauri sakņu zonai un vai augi vēl var paņemt palikušo ūdeni. Augsnes mitruma sensors šos minējumus aizstāj ar skaitli no pašas sakņu zonas, ja vien ir izvēlēts pareizais mērījums, dziļums un datu ceļš.

## Divi lielumi: cik daudz ūdens un cik cieši tas tiek turēts

Katrs šāds sensors mēra vienu no divām lietām. Tilpumiskais ūdens saturs (VWC) parāda, kādu augsnes tilpuma daļu aizņem ūdens, un parasti tiek izteikts procentos. Tas pasaka, cik ūdens ir, bet nepasaka, vai augs to var paņemt: vienāds VWC smiltī un mālā augam nozīmē atšķirīgu situāciju, jo māls ūdeni tur daudz ciešāk.

Augsnes ūdens spriegums (soil water tension jeb matric potential) mēra spēku, kas saknēm jāpieliek, lai ūdeni izvilktu. Vienības ir kilopaskāli (kPa) vai centibāri — skaitliski tie sakrīt. Piesātinātā augsnē spriegums ir tuvu 0 kPa un pieaug, augsnei žūstot. Tā kā šis lielums apraksta to, ko izjūt augs, viens un tas pats intervāls daudzās tekstūrās nozīmē līdzīgu stāvokli un tādēļ laistīšanas brīdim der labāk nekā procenti.

## Tehnoloģijas laukā

Komercpraksē visbiežāk paliek divi ceļi. Kapacitātes (FDR) un laika apgabala reflektometrijas (TDR) sensori sniedz VWC: pirmie ir ātri nepārtrauktai reģistrācijai, bet jutīgi pret kontaktu, sāļumu un kalibrēšanu; TDR parasti ir precīzāks, taču dārgāks. Tensiometri nolasa spriegumu tieši un nav jākalibrē, bet darbojas tikai mitrākajā diapazonā un prasa apkopi. Granulārās matricas sensori (piemēram, Watermark tipa) arī sniedz spriegumu: tie ir izturīgi, aptver plašāku diapazonu un prasa mazāk apkopes, taču reaģē lēnāk. Atklātu elektrodu sensori der galvenokārt īslaicīgai lietošanai, jo elektrodi korodē. Rokas mērītājs noder viena punkta pārbaudei, bet neparāda tendences dziļāk pēc laistīšanas.

## Kā izvēlēties: jautājums, augsne un dziļums

Vislabākais sensors atbild uz jūsu laistīšanas jautājumu jūsu augsnē un tajos dziļumos, kurus izmanto kultūra. Ja jāzina, kad laistīt un vai ūdens sasniedza sakņu zonas apakšu, mēriet spriegumu vairāk nekā vienā dziļumā. Ja pietiek pārbaudīt, vai virsējais slānis paliek intervālā, pietiek ar ūdens saturu pie virsmas.

Dažādas tekstūras laukumiem vajag atsevišķas mērīšanas vietas. Dziļsakņu kultūrām — vīnogulājiem, augļu kokiem — zondēm jāsasniedz dziļāk nekā seklasakņu dārzeņiem. Divi vai vairāki dziļumi parāda, kā ūdens kustas cauri sakņu zonai. Papildu parametri — augsnes un gaisa temperatūra, relatīvais mitrums, apgaismojums — palīdz saprast, kāpēc viens laukums žūst ātrāk. Lauka iekārtai jāiztur saule, lietus, sals un tehnika; meklējiet IP67 korpusu un vairāku gadu baterijas darbību. Vērtējiet visu sistēmu, ne tikai zondes cenu.

TEKTELIC šiem kritērijiem ir piedāvājis divus LoRaWAN sensorus. [KIWI](https://tektelic.lv/produkti/kiwi) mēra augsnes ūdens spriegumu un augsnes temperatūru divos dziļumos, kā arī gaisa temperatūru, relatīvo mitrumu un apgaismojumu; tas paredzēts vīna dārziem, dārziem, dārzeņiem un siltumnīcām. CLOVER tiek montēts pie virsmas: iebūvētie zari tiek iespiesti gruntī un mēra mitruma saturu un temperatūru zālienam un golfa laukumiem. Latvijā atsevišķas CLOVER produkta lapas pašlaik nav.

## Kā lasīt rādījumus un izlemt, kad laistīt

Viena „pareiza“ mitruma procenta nav. VWC jābūt starp konkrētās augsnes lauka ietilpību un papildināšanas punktu, un šīs robežas smiltī un mālā atšķiras. Sprieguma intervāli pārnesas vieglāk. Pēc avotā minētajām orientējošajām robežām lauka ietilpība ir ap 10 kPa vieglās augsnēs un ap 33 kPa smagās; daudzām kultūrām daudzās augsnēs laistīšanu sāk ap 20–40 kPa. Pastāvīgais vītšanas punkts — ap 1 500 kPa — jau ir ārpus lauka sensoru diapazona. Tie ir sākuma orientieri, kas jāapstiprina, skatoties uz pašu kultūru sezonas laikā.

Divu dziļumu salīdzinājums parāda, kur aizgāja ūdens. Laistīšanu sāciet, kad galvenās sakņu zonas spriegums sasniedz slieksni jūsu kultūrai un augsnei. Laistīšanas ilgumu nosaka dziļākā zonde: kad tā reaģē, ūdens ir sasniedzis sakņu zonas apakšu; ja nākamajās laistīšanās tā paliek arvien mitrāka, saīciniet ciklu.

Kad sensori ir izkaisīti pa daudziem laukiem, komerciezīšanā bieži izmanto bezvadu LoRaWAN sensorus un [KONA sērijas vārtejas](https://tektelic.lv/produkti/kona-macro). Tas pats tīkls pēc ražas novākšanas var turpināt uzraudzību aukstuma ķēdē: [TUNDRA](https://tektelic.lv/produkti/tundra) seko temperatūrai un relatīvajam mitrumam aukstuma telpās un transportā un saglabā ap 3 000 rādījumu savienojuma pārrāvumiem. Plašāk par [augsnes monitoringu](https://tektelic.lv/risinajumi/augsnes-monitorings) lasiet risinājumu lapā.

TEKTELIC produktus Latvijā piegādā 0g Baltics SIA. Ja plānojat sensoru tīklu laukos, palīdzēsim izvēlēties mērījumu, dziļumus un vārtejas.

Avots un foto: [TEKTELIC](https://tektelic.com/expertise/soil-moisture-sensors/)
