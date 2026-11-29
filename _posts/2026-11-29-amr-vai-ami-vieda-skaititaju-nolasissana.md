---
layout: post
title: "AMR vai AMI: kā izvēlēties viedo skaitītāju nolasīšanu"
description: "Kā atšķiras brauciena nolasīšana (AMR) no pastāvīga AMI tīkla, ko tas nozīmē noplūdēm un kā LoRaWAN savieno skaitītājus."
date: 2026-11-29 09:00:00 +0200
slug: amr-vai-ami-vieda-skaititaju-nolasissana
lang: lv
category: "Ceļvedis"
image: /assets/img/posts/amr-ami-smart-metering.webp
image_alt: "Ūdens skaitītāju nolasīšana un viedās uzskaites tīkls"
image_source: https://tektelic.com/expertise/amr-or-ami-which-to-choose-for-smart-metering/
translations:
  lt: https://blog.tektelic.lt/amr-ar-ami-ismanieji-skaitikliai/
  lv: https://blog.tektelic.lv/amr-vai-ami-vieda-skaititaju-nolasissana/
  et: https://tektelic.ee/blogi/amr-voi-ami-nutikas-arvestus/
  fi: https://tektelic.fi/blogi/amr-vai-ami-alykas-mittarointi/
---
Katram ūdens, gāzes, elektroenerģijas vai siltumapgādes uzņēmumam vajag ticamus patēriņa datus rēķiniem, pieprasījumam, novirzēm un tīkla plānošanai. Kad skaitītāji ir izkaisīti pa ēkām, pazemes akām un attāliem punktiem, rodas jautājums, kā šos datus savākt. Divas izplatītas arhitektūras ir automatizētā skaitītāju nolasīšana (AMR) un uzlabotā uzskaites infrastruktūra (AMI). Abas samazina nepieciešamību katrā punktā lasīt rādījumu ar aci. Galvenā atšķirība ir ceļš, pa kuru dati nonāk pie uzņēmuma.

## AMR: tiek automatizēta nolasīšana, nevis maršruts

AMR parasti ir vienvirziena sakaru sistēma. Katram skaitītājam pievieno radio moduli. Darbinieks brauc vai iet pa apkalpošanas zonu ar mobilo uztvērēju, un, kad tas nonāk pārklājuma zonā, tiek savākts skaitītāja identifikators, uzkrātais patēriņš, statuss un ierobežota avārijas informācija. Dati vispirms paliek rokas ierīcē vai transportlīdzeklī un pēc tam tiek pārnesti uz norēķinu platformu. Dažas sistēmas datus pārsūta jau ceļā, citas — tikai pēc maršruta beigām.

Salīdzinājumā ar pilnīgi rokas nolasīšanu AMR uzlabo efektivitāti un drošību: vairs nav jāieiet katrā īpašumā un jāskatās katrā ciferblatā. Tomēr transportlīdzeklim vai gājējam joprojām ir jāveic ceļš. Tā ir AMR raksturīgā robeža: nolasīšana ir automatizēta, bet nolasīšanas maršruts paliek.

AMR var būt piemērots, ja uzņēmums ir neliels, skaitītāju blīvums zems, rādījumi vajadzīgi tikai reizi mēnesī, esošos skaitītājus var papildināt ar moduli vai kapitāls fiksētam tīklam šobrīd ir ierobežots. To var izmantot arī kā starposmu ceļā uz AMI. Tomēr darba un transporta izmaksas atkārtojas. Izlaists pārraidījums var prasīt jaunu izbraukumu, un laikapstākļi vai piekļuves ierobežojumi var pārtraukt vākšanu. Datu retums ierobežo arī to, ko var ieraudzīt: noplūde, kas sākas tūlīt pēc mēneša nolasījuma, var turpināties nedēļām, līdz parādās nākamajā rēķinā. Pārtraukta noplūde, neparasts nakts patēriņš, pretēja plūsma vai pēkšņas patēriņa izmaiņas paliek grūti pamanāmas.

## AMI: pastāvīgi pieslēgts uzskaites tīkls

AMI izmanto fiksētu sakaru tīklu. Viedie skaitītāji datus sūta paši uz vārtejām vai kolektoriem, un tās tos tālāk nodod pa mobilo sakaru, Ethernet, optisko vai citu atvilktni uz tīkla serveri un lietotnēm. Tipiskā sistēmā ietilpst paši skaitītāji vai saskarnes, radio moduļi, fiksētās vārtejas, atvilktne, tīkla pārvaldības programmatūra, mērdato sistēma un norēķinu vai analīzes lietotnes.

Bateriju darbināmiem ūdens un gāzes skaitītājiem radio nav jābūt ieslēgtam nepārtraukti. Skaitītājs var bieži mērīt, saglabāt rādījumus un noteiktos intervālos nosūtīt kompaktus ziņojumus. Piemēram, ūdens skaitītājs var ziņot četras reizes dienā, nevis reizi mēnesī. Tā patēriņa dati no periodiska rēķina ievada kļūst par operatīvu informāciju.

## Kā šajā shēmā strādā LoRaWAN

Viedās uzskaites risinājumu var būvēt ar LoRaWAN: skaitītāji un sensori vāc patēriņu un, ja vajadzīgs, arī mitrumu vai iekārtu stāvokli. Ierīces sūta nelielus radioziņojumus lielā attālumā ar zemu enerģijas patēriņu. TEKTELIC vārtejas, piemēram, [KONA Macro](https://tektelic.lv/produkti/kona-macro) āra tīkliem un [KONA Micro](https://tektelic.lv/produkti/kona-micro) iekštelpu pārklājumam, šos ziņojumus uztver un droši pārsūta tīkla serverim. Vienu un to pašu raidījumu var uztvert vairākas vārtejas, kas uzlabo pārklājumu un uzticamību. Tīkla serveris datus nodod norēķinu, analīzes vai klientu lietotnēm. Āra objektos noder arī [KONA Enterprise](https://tektelic.lv/produkti/kona-enterprise). Plašāk par privāta tīkla izveidi: [LoRaWAN tīkls](https://tektelic.lv/risinajumi/lorawan-tikls).

Patēriņa dati var norādīt uz iespējamu noplūdi, bet tas ir secinājums, nevis pierādījums. [COMFORT v2](https://tektelic.lv/produkti/comfort) palīdz pievienot tiešāku liecību: impulsa ieeja var nolasīt saderīgu ūdens skaitītāju, bet noplūdes auklas vai zondes var novietot pie caurulēm, tvertnēm vai sūkņiem. Konstatējot neatbilstošu mitrumu, sistēma var ģenerēt brīdinājumu; ja ir uzstādīta automātiska noslēgšana, reakcija var iet tālāk par paziņojumu. Tas saskan ar [ūdens noplūžu noteikšanas](https://tektelic.lv/risinajumi/udens-noplude) risinājumu ēkās.

## Ko AMI dod papildus rēķinam — un kad pietiek ar AMR

Labi izveidots AMI tīkls ļauj saņemt vairākus atjauninājumus dienā, pamanīt nepārtrauktu plūsmu, noplūdes un mitruma trauksmes, pretēju plūsmu vai iejaukšanos, nolasīt ievācējus un izvācējus bez izbraukuma un atbalstīt klientu portālus. Svarīgi, ka tas pats vārteju tīkls vēlāk var nest arī gāzes skaitītājus, spiediena un plūsmas sensorus, ūdens kvalitātes mērījumus vai ēku vides monitoringu. Infrastruktūra kļūst par kopīgu platformu, nevis par viena uzdevuma nolasīšanas sistēmu.

Īsi: AMR vāc datus pa maršrutu, parasti reizi mēnesī, un transportlīdzekļi paliek nepieciešami; AMI izmanto pastāvīgas vārtejas un var sniegt datus vairākas reizes dienā, parasti bez ikdienas izbraukumiem. AMR sākotnējais tīkla ieguldījums ir zemāks, bet darbaspēks paliek augstāks; AMI prasa lielāku sākuma ieguldījumu, bet ļauj vieglāk pievienot jaunas ierīces esošajam tīklam. Noplūdes AMI gadījumā potenciāli kļūst redzamas stundu, nevis nedēļu laikā. Tie ir avotā aprakstītie darbības principi, nevis projekta izmaksu aprēķins.

TEKTELIC produktus Latvijā piegādā 0g Baltics SIA. Ja vērtējat pāreju no brauciena nolasīšanas uz fiksētu tīklu, palīdzēsim izvēlēties vārtejas un sensorus jūsu teritorijai.

Avots un foto: [TEKTELIC](https://tektelic.com/expertise/amr-or-ami-which-to-choose-for-smart-metering/)
