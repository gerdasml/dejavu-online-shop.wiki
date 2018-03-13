## Dokumentai
* [Susitikimo protokolo dokumentas](documents/2018_02_20_susitikimo_protokolas.docx)
* [Klausimų užsakovui dokumentas](documents/2018_02_20_klausimai_uzsakovui.docx)
## Dalyviai
* Gerda Šimoliūnaitė
* Vytautas Strimaitis
* Margiris Strakšys
* Gabrielė Saletytė
* Mantas Petrikas

## Susitikimo temos
* Startavimas
* Strategijos aptarimas
* Technologinės platformos pasirinkimas
* Reikalavimų peržiūra

## Susitikimo rezultatai
* Įvykdyta projekto startavimo fazė - komandos nariai pasiskirstė rolėmis, iškėlė projekto siekiamus tikslus bei nusprendė, kokie duomenys bus renkami projekto metu.
* Strategijos aptarimo metu nuspręsta dirbti iteracijomis, sutartas iteracijų periodiškumas, projektų užduočių organizavimo tvarka.
* Nutarta naudoti Spring technologinę platformą sistemai kurti bei React.js biblioteką prezentaciniam sluoksniui.
* Peržiūrėti užsakovo pateikti reikalavimai, buvo keliamos diskusijos dėl kiekvieno neaiškaus punkto. Neaiškumai susižymėti ir tuo remiantis paruošti klausimai užsakovui.

## Protokolas
### Startavimas
* Pasiskirstyti rolėmis taip:
  - **Komandos lyderis** - Vytautas Strimaitis
  - **Kūrimo vadovas** - Gerda Šimoliūnaitė
  - **Planavimo vadovas** - Margiris Strakšys
  - **Kokybės proceso vadovas** - Gabrielė Saletytė
  - **Palaikymo vadovas** - Mantas Petrikas
* Projekto siekiami tikslai:
  - Įvykdyti visus užsakovo pagrindinius reikalavimus ir bent šešis (iš aštuonių) papildomus.
  - Baigti projektą laiku.
  - Sukurti kokybišką sistemą.
  - Rašyti tvarkingą, skaitomą, perpanaudojamą ir plečiamą kodą.
* Projekto metu bus renkami šie duomenys:
  - Darbo laikas (kiekvienas komandos narys įsipareigoja fiksuoti, kiek laiko praleido dirbdamas prie kiekvienos užduoties).
  - Atliktų užduočių kiekis (matuojama, kiek užduočių nuo pradžios iki pabaigos atlikta per iteraciją).
  - Defektai (kiek užduočių buvo grąžinta į vykdymo fazę iš testavimo fazės).

### Strategijos aptarimas
* Dirbti iteracijomis
* Iteracijos ilgis: dvi savaitės
* Komandos susitikimai dėl projekto eigos vykdomi kiekvieną antradienį 15:30.
* Kodo versijavimui naudojama Git versijavimo sistema, kodas talpinamas GitHub talpykloje.
* Užduočių pasiskirstymui ir būsenos sekimui naudojama Kanban lenta.

### Technologijos
Kokią naudojam technologiją? Norėtųsi naudoti C#, tačiau tik Gabrielė yra kažką panašaus darius su C#. Kiti daugiau patyrę su Spring. Pasidomėti: kaip intergruoti React prie Spring projekto.

Spring+React:
* Kodas: https://github.com/spring-guides/tut-react-and-spring-data-rest/blob/master/basic/pom.xml
* Tutorial pasiskaitymui: https://spring.io/guides/tutorials/react-and-spring-data-rest/

### Reikalavimų peržiūra
Klausimai dėl reikalavimų:
* Pirkėjas 1. Kas sudaro vartotojo duomenis (kokie laukai privalomi)? Ar užtenka tik vartotojo vardo ir slaptažodžio, o kitų duomenų prašyti vėliau, ar reikia visko iš karto? Ar galima prisijungti naudojant išorines sistemas (Google, Facebook, ...)?
* Pirkėjas 2. Kaip atvaizduojamos prekės - filtravimas, puslapiavimas, rūšiavimas, ...?
* Pirkėjas 4. Kokie leistini mokėjimo būdai (kortele, banko pavedimu, grynais, ...)?
* Administratorius 1. Ar administratoriaus prisijungimui reikia atskiro prisijungimo lango/nuorodos, ar naudoti tą pačią?
* Administratorius 3. Kas yra pirkėjas (bet kuris vartotojas, ar tik jau kažką pirkęs žmogus)? Kokią pirkėjo informaciją mato administratorius? Ar užblokuotas vartotojas yra blokuojamas laikinai, ar jo vartotojo profilis ištrinamas, ar blokuojamas jo kortelės numeris / pristatymo adresas / ...?
* Administratorius 4. Ką reiškia "vykdyti užsakymą"? Kokie žingsniai į tai įeina? Gal galite aprašyti trumpą pavyzdinį scenarijų?
* Pageidaujamas 2. Kokio tipo nuolaidos gali būti (pvz. su nuolaidos kodu, visoms tam tikro tipo prekėms, tam tikriems vartotojams, tam tikrą dieną, ...)?
* Pageidaujamas 3. Kokios kategorijos turėtų būti? Ar administratorius pats kategorizuoja prekes?
* Pageidaujamas 4. Kokie yra galimi požymiai? (svoris, spalva, medžiaga, ...)
* Pageidaujamas 6. Reikėtų patikslinimo - ar tai reiškia, kad galima naudotis sistema tuo pačiu metu, kol prekės yra keliamos iš Excel failo į duomenų bazę? Taip pat, ar yra papildomas peržiūros langas importuotoms prekėms prieš jas įdedant į bendrą sąrašą?
* Pageidaujamas 8. Ar vertinamos konkrečios prekės, ar visas apsipirkimo patirtis bendrai (komentaru, pasiūlymais ir pan.)?

Papildomi klausimai:
* Ar administratorius gali atlikti ir paprasto vartotojo užduotis? Jei taip, tai ar jam suteikiamos kokios nors "privilegijos"?
* Ar įdėjus prekę į krepšelį, atsijungus ir tada vėl prisijungus, prekės vis dar lieka krepšelyje?
* Ar gali dėti prekes į krepšelį ir pirkti, jei esi neprisijungęs vartotojas?
* Kas bus, jei pasibaigs prekės, o kažkuris vartotojas šią prekę dar turi krepšelyje ir bando pirkti?
* Kas turi sudaryti prekės aprašymą? (paveiksliukas, prekė, kaina, ...?)
* Kokio pobūdžio prekės? (maistas, technologijos, ...)


