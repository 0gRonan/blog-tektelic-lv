---
layout: post
title: "WBGT sensors: kāpēc ar gaisa temperatūru vien nepietiek karstuma riska novērtēšanai"
description: "Kas ir WBGT, kā to mēra un kāpēc ar temperatūras sensoru vien nepietiek karstuma stresa novērtēšanai. TEKTELIC LoRaWAN WBGT sensors."
date: 2026-11-30 08:00:00 +0200
slug: wbgt-sensors-karstuma-stress
lang: lv
category: "Ceļvedis"
image: /assets/img/posts/wbgt-heat-stress-sensor.webp
image_alt: "TEKTELIC WBGT sensors ar melnu lodi karstuma stresa mērīšanai"
image_source: https://tektelic.com/expertise/wbgt-explained-heat-stress/
translations:
  lt: https://blog.tektelic.lt/wbgt-karscio-streso-daviklis/
  lv: https://blog.tektelic.lv/wbgt-sensors-karstuma-stress/
  et: https://tektelic.ee/blogi/wbgt-andur-kuumastress/
  fi: https://tektelic.fi/blogi/wbgt-anturi-lampostressi/
---

Viena un tā pati gaisa temperatūra sausā, vējainā parkā var būt pilnīgi panesama, bet mitrā, saules apspīdētā sporta laukumā — bīstama. Parasts termometrs vai temperatūras sensors šo atšķirību neparāda. To var parādīt WBGT (angļu val. Wet Bulb Globe Temperature — mitrā termometra un melnās lodes temperatūra). Šajā rakstā skaidrojam, ko WBGT mēra, kā to aprēķina un kā nepārtraukti vietējie mērījumi palīdz organizācijām rīkoties laicīgāk. Tāpat kā gaisa kvalitātes mērījumi telpās, arī karstuma slodzes mērījumi ir noderīgi tikai tad, ja tie atspoguļo apstākļus vietā, kur atrodas cilvēki.

## Kas ir WBGT

WBGT ir vides karstuma stresa indekss, ko izsaka Celsija grādos. Tas vienā vērtībā apvieno gaisa temperatūru, mitrumu, starojuma siltumu un gaisa kustību. Starptautiskais standarts ISO 7243 apraksta WBGT kā karstuma stresa skrīninga metodi.

Tāpēc WBGT atšķiras no ierastajām temperatūrām. Gaisa (sausā termometra) temperatūra parāda, cik karsts ir gaiss. Mitrā termometra temperatūra atspoguļo gaisa temperatūru un mitrumu caur iztvaikošanas dzesēšanu. Ķermeņa temperatūra ir cilvēka iekšējā temperatūra. WBGT 31 °C nenozīmē, ka gaiss ir 31 °C — šī vērtība parāda vides faktoru kopējo ietekmi.

## Kāpēc mitrums, saule un gaisa plūsma maina bīstamību

Karstumā ķermenis atdziest galvenokārt svīstot, taču sviedri dzesē tikai tad, kad iztvaiko. Augsts mitrums palēnina iztvaikošanu. Saule un sakarsušas virsmas pievieno starojuma siltumu. Ierobežota gaisa plūsma samazina dzesēšanu. Fiziska slodze darbā vai sportā rada papildu siltumu ķermenī, tāpēc tie paši apstākļi darba laikā ir riskantāki. Turklāt risks nav vienāds visiem: vecākiem cilvēkiem, bērniem un klimatam nepieradušiem cilvēkiem var būt vajadzīga lielāka aizsardzība. Tāpēc viena vērtība, kas ietver visus šos apstākļus, ir labāks lēmumu pamats nekā gaisa temperatūra vien.

## Kā mēra WBGT

Klasiskā metode izmanto trīs termometrus. Dabiskais mitrais termometrs ar mitru dakti fiksē iztvaikošanas dzesēšanu, kas atkarīga no mitruma un gaisa kustības. Melnās lodes termometrs fiksē saules un karstu virsmu starojuma siltumu. Sausais termometrs mēra gaisa temperatūru.

Rādījumus apvieno ar svērtām formulām. Ārā, saules ietekmē: WBGT = 0,7 × mitrais + 0,2 × lodes + 0,1 × gaisa temperatūra. Telpās vai bez saules: WBGT = 0,7 × mitrais + 0,3 × lodes temperatūra. Abos gadījumos mitrā termometra rādījums veido 70 % svara — tas parāda, cik spēcīgi karstuma stresu nosaka mitrums.

Daudzi elektroniskie instrumenti dažas komponentes aprēķina, nevis mēra ar mitru dakti, tāpēc svarīga ir aprēķina metode un tās validācija. Aprēķins tikai no gaisa temperatūras un mitruma nevar patstāvīgi atspoguļot mainīgu saules starojumu un gaisa plūsmu. Instruments jānovieto tur, kur cilvēki patiešām atrodas, un jānogaida norādītais stabilizācijas laiks.

## Kāds WBGT līmenis ir bīstams

Universālas robežas, pie kuras visiem jāpārtrauc jebkura darbība, nav. Rīcība ir atkarīga no slodzes, apģērba, aklimatizācijas, iedarbības ilguma un veselības. Nacionālās vadlīnijas tomēr sniedz atskaites punktus: piemēram, Japānas vadlīnijas sportam parasti iesaka pārtraukt fiziskās aktivitātes pie WBGT 31 °C vai vairāk, bet Singapūra 33 °C un vairāk klasificē kā augstu karstuma stresu. Tie ir konkrētu valstu pasākumi, nevis universālas drošas robežas; āra darbiem vienmēr ievērojiet savas valsts darba aizsardzības noteikumus.

## Kā palīdz TEKTELIC WBGT LoRaWAN sensors

TEKTELIC WBGT LoRaWAN sensors pārvērš karstuma stresu no reģionāla novērtējuma vietējā, nepārtraukti atjaunotā rādījumā. Tas sūta aprēķināto WBGT no vietām, kur cilvēki ir pakļauti karstumam — ēnainā atpūtas zonā un saulainā laukumā riska līmenis var atšķirties. Baterija darbojas līdz 10 gadiem atkarībā no konfigurācijas un ekspluatācijas apstākļiem.

Sensors sūta rādījumus pa LoRaWAN uz vārteju, bet vārteja caur tīkla serveri tos nodod lietotnei, kas var vadīt informācijas paneļus, publiskus ekrānus un paziņojumus. Katrā punktā nav vajadzīgs ne Wi-Fi, ne SIM karte. TEKTELIC ražo arī LoRaWAN vārtejas, piemēram, āra [KONA Macro](https://tektelic.lv/produkti/kona-macro) vai [KONA Enterprise](https://tektelic.lv/produkti/kona-enterprise), tāpēc sensoru un tīklu var iegūt no viena piegādātāja; vairāk — lapā par [LoRaWAN tīklu](https://tektelic.lv/risinajumi/lorawan-tikls).

Pilsētas un parku apsaimniekotāji var parādīt karstuma apstākļus rotaļu un sporta laukumos, skolas — pielāgot āra stundas un starpbrīžus, darba devēji — iekļaut objekta datus karstuma pārvaldības programmā. Sensors sniedz vides informāciju: tas nemēra cilvēka ķermeņa temperatūru un nediagnosticē karstuma dūrienu.

## Ieviešanas kontrolsaraksts

- Novietojiet sensorus tur, kur cilvēki ir pakļauti karstumam, ievērojot TEKTELIC uzstādīšanas instrukcijas.
- Pirms rādījumu izmantošanas formāliem atbilstības lēmumiem pārbaudiet WBGT aprēķina metodi, precizitāti un piemērotību videi.
- Nosakiet sūtīšanas intervālus, robežvērtības un atbildību, lai visi zinātu, kurš un kad rīkojas.
- Sagatavojiet skaidrus paziņojumus: vieta, atjaunināšanas laiks, riska līmenis un konkrēta rīcība.
- Saglabājiet pamatus: ēnu, dzesēšanu, dzeramo ūdeni un ārkārtas rīcības kārtību.

Temperatūras monitoringa pamatus aplūkojām arī rakstā par [temperatūras un aukstuma ķēdes monitoringu](/temperaturas-un-aukstuma-kedes-monitorings/).

TEKTELIC produktus Latvijā piegādā 0g Baltics SIA.

Avots un foto: [TEKTELIC](https://tektelic.com/expertise/wbgt-explained-heat-stress/)
