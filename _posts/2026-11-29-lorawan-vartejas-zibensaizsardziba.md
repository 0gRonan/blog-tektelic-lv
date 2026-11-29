---
layout: post
title: "LoRaWAN vārtejas zibensaizsardzība: iebūvēta vai pievienota"
description: "Kāpēc divas āra vārtejas var abas būt „aizsargātas pret zibeni“, bet negaisā uzvesties atšķirīgi, un ko jautāt pirms pirkuma."
date: 2026-11-29 09:00:00 +0200
slug: lorawan-vartejas-zibensaizsardziba
lang: lv
category: "Ceļvedis"
image: /assets/img/posts/lorawan-gateway-lightning-protection.webp
image_alt: "Āra LoRaWAN vārteja uz jumta, kur zibensaizsardzība ir būtiska"
image_source: https://tektelic.com/expertise/lorawan-gateway-lightning-and-esd-protection-built-in-vs-external/
translations:
  lt: https://blog.tektelic.lt/lorawan-sliuzu-zaibosauga/
  lv: https://blog.tektelic.lv/lorawan-vartejas-zibensaizsardziba/
  et: https://tektelic.ee/blogi/valispaigalduse-lorawan-luusi-piksekaitse/
  fi: https://tektelic.fi/blogi/lorawan-yhdyskaytavan-ukkossuojaus/
---

Divām āra LoRaWAN vārtejām datu lapā var būt viena un tā pati atzīme — „aizsargāta pret zibeni“ —, taču spēcīgā negaisā tās uzvedas ļoti atšķirīgi. Viena turpina darbu, otra var apstāties un prasīt remontu. Atšķirība ir tajā, kā aizsardzība ir projektēta un cik atsevišķus zemējumus jāizveido objektā.

## Kāpēc zibens, ESD un pārspriegums uz jumta ir ikdienišķa darba vide

Iekārtai uz jumta vai masta zibens, elektrostatiskā izlāde un troksnis no barošanas un datu līnijām nav izņēmums, bet ierasta slodze. Atklātos un augstos objektos antenas ir īpaši pakļautas. Vārtejas antena objekta augstākajā punktā kļūst par vienu no pievilcīgākajiem ceļiem uz zemi.

Iekārtu nav jātrāpa tiešam spērienam. Tuvumā esošs zibens var kabeļos un vadītājos inducēt ievērojamus spriegumus un strāvas. Aizsardzības uzdevums ir dot šai enerģijai maza pretestības ceļu uz zemi, projām no jutīgās elektronikas. Tas darbojas tikai tad, ja šis ceļš strāvai patiešām ir viegls — un ja katrs ārējais interfeiss (antena, barošana, datu savienojums) piedāvā to pašu ceļu. Ja kāds interfeiss paliek neaizsargāts, risks pārvietojas uz vājāko punktu.

Tā pati loģika darbojas ēkas zibensaizsardzībā: ja zibensnovedējs ir savienots ar savu zemējumu, nevis ar ēkas galveno zemējumu, abi zemējumi spēriena brīdī var būt atšķirīgā potenciālā. Elektrība mēģina šo starpību izlīdzināt un lec starp tiem — to sauc par sānu uzliesmojumu (side flash). Tāpēc noteikumi prasa vienu kopīgu atskaites punktu. Kad tā pati ideja tiek samazināta līdz vārtejas mērogam — atsevišķi aizsargi antenai, barošanai un datu līnijai, katrs ar savu zemējumu — tie paši fizikas likumi paliek spēkā.

## Divas pieejas, ko objektos patiešām sastop

Pievienotā jeb „uzskrūvētā“ aizsardzība nozīmē, ka daudzām vārtejām pašā iekārtā nav zibens un ESD aizsardzības. Datu lapa iesaka atsevišķi iegādāties pārsprieguma aizsargus antenai, barošanai un dažkārt arī datu līnijai un zemēt tos uz vietas. To bieži izvēlas zemākas bāzes cenas vai elastības dēļ. Zema riska, nojumes vai iekštelpu izvietojumos tas var būt pietiekami.

Iebūvētā aizsardzība nozīmē, ka katrs ārējais interfeiss ir aizsargāts jau rūpnīcā un visa aizsardzība ir savienota ar vienu kopīgu metāla zemējuma plakni iekārtas iekšpusē. Operatora klases konstrukcijās šī plakne bieži ir tas pats šasija, kas kalpo arī kā siltuma novadītājs. Abas pieejas ļauj datu lapā rakstīt „aizsargāts“, taču ilgtermiņa uzvedība āra apstākļos būtiski atšķiras.

Pievienotās aizsardzības pilnās izmaksas parādās objektā. Katram interfeisam jāpiestiprina, jāsavieno un jāzemē atsevišķa iekārta; katrs papildu aizsargs parasti nozīmē arī jaunu kabeļa ievadu korpusā, pa kuru gadu gaitā var iekļūt mitrums. Rezultāts ir atkarīgs no uzstādītāja prasmes. Ja zemējumi ir atšķirīgā spriegumā, tuvs spēriens var radīt zemējuma cilpu: strāva iet garām aizsargiem uz elektroniku. Pasliktināšanos (korozija, vaļīgs savienojums) bieži pamana tikai nākamajā negaisā.

Ja aizsardzība ir daļa no sākotnējās konstrukcijas, ir nosegti visi interfeisi, ne tikai antenas pieslēgums; zemējums ir viens, nevis vairāki; sistēma ir rūpnīcā pārbaudīta kā veselums; uzstādīšana ir vienkāršāka un korpusā ir mazāk atveru. Avots norāda, ka rūpnīcas pārbaude bieži nodrošina aizsardzību, kas būtiski pārsniedz minimālo standartu, un ka sakaru praksē par labu zemējuma pretestību uzskata zem 5 omiem — to vieglāk apstiprināt rūpnīcā uz vienas šasijas nekā ar vairākiem objekta zemējumiem.

## Kad kura pieeja der — un ko jautāt

Pievienotā aizsardzība var būt saprātīga nelielam, maz pakļautam izvietojumam: iekštelpās vai zem nojumes, zemas zibens aktivitātes reģionā, īsā projekta mūžā vai tad, ja pieredzējusi pašu komanda kontrolē katru uzstādīšanu. Iebūvētā aizsardzība ir spēcīgāka izvēle, kad vārteja ir atklāta: mastā vai uz jumta, zibens bīstamā reģionā, izkliedētā tīklā vai tur, kur apmeklējums ir dārgs.

Pirms pirkuma vērts jautāt konkrēti, nevis vispārīgu „aizsargāts“ atzīmi: kuriem interfeisiem (radio, barošana, datu savienojums) ir pārsprieguma aizsardzība un kādā līmenī; cik zemējumu jāizveido uzstādītājam; vai visās ķēdēs ir viens kopīgs, zemas pretestības punkts; pēc kāda standarta līmenis apstiprināts; vai pārbaudīta vesela vārteja; vai korpusā rodas papildu atveres; kā uzzināt, kad aizsardzība laika gaitā pasliktinās. Palūdziet savienošanas shēmu un rūpnīcas testa rezultātus visai iekārtai, nevis atsevišķām daļām.

Ja vārtejai ir iebūvēta aizsardzība, lielākajā daļā izvietojumu nav jāliek klāt atsevišķi pārsprieguma aizsargi; ēkas vai masta līmeņa zibensaizsardzība ir atsevišķs jautājums un jāievēro vietējie noteikumi.

Šos jautājumus vērts uzdot, salīdzinot āra vārtejas, piemēram, [KONA Macro](https://tektelic.lv/produkti/kona-macro), [KONA Enterprise](https://tektelic.lv/produkti/kona-enterprise) vai blīvākiem tīkliem [KONA Mega](https://tektelic.lv/produkti/kona-mega). Produkta lapas vispārīgais aizsardzības izteiciens neaizstāj atbildes par zemējumu skaitu, testa standartu un rūpnīcas pārbaudi. Pārskatu sniedz arī [privāta LoRaWAN tīkla](https://tektelic.lv/risinajumi/lorawan-tikls) lapa.

TEKTELIC produktus Latvijā piegādā 0g Baltics SIA.

Avots un foto: [TEKTELIC](https://tektelic.com/expertise/lorawan-gateway-lightning-and-esd-protection-built-in-vs-external/)
