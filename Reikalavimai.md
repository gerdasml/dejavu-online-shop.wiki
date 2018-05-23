# Užsakovo atsakymai į klausimus
* [2018-02-20](documents/2018_02_20_uzsakovo_atsakymai.docx)
* [2018-03-13](documents/2018_03_13_uzsakovo_atsakymai.docx)
* [2018-05-11](documents/2018_05_11_uzsakovo_atsakymai.docx)
* [2018-05-18](documents/2018_05_18_uzsakovo_atsakymai.docx)
    * [Pavyzdinis Excel dokumentas](documents/2018_05_18_uzsakovo_pavyzdinis_dokumentas.xlsx)

# Patikslinti reikalavimai (2018-05-23)
Kodų prasmės:
* `VaR` - vartotojo reikalavimas
* `AdR` - administratoriaus reikalavimas
* `PrR` - prekės reikalavimas
* `BR` - bendrasis reikalavimas

Būsenos:
* &#x2705; - įvykdytas
* &#x274C; - neįvykdytas
* &#x231B; - vykdomas

| Kodas | Reikalavimas | Svarba | Komentaras | Būsena
--------|--------------|--------|------------|--------
VaR1 | Vartotojas gali susikurti paskyrą sistemoje | Būtinas || &#x2705;
VaR1.1 | Kuriant paskyrą būtina nurodyti elektroninio pašto adresą bei slaptažodį ||| &#x2705;
VaR2 | Vartotojas gali prisijungti prie sistemos naudodamas savo sukurtą paskyrą | Būtinas ||&#x2705;
VaR3 | Vartotojas gali redaguoti savo paskyrą | Būtinas | |&#x2705;
VaR4 | Vartotojas gali pirkti prekes, esančias jo krepšelyje | Būtinas ||&#x2705;
VaR5 | Vartotojas gali peržiūrėti savo pirkimų istoriją | Būtinas ||&#x2705;
VaR6 | Vartotoją turi būti galima unikaliai identifikuoti pagal jo elektroninio pašto adresą | Būtinas ||&#x2705;
VaR7 | Vartotojas gali įdėti prekes į savo krepšelį bei jas iš ten išimti | Būtinas || &#x2705;
VaR8 | Vartotojas nebūtinai turi būti prisijungęs, kad galėtų dėti prekes į krepšelį | Būtinas ||&#x2705;
VaR8.1 | Jei vartotojas turi prekių krepšelyje būdamas neprisijungęs ir tada prisijungia, turimas krepšelis jungiamas su saugomu sistemoje. |||&#x2705;
VaR8.1.1|Krepšeliai jungiami iš lokalaus krepšelio visas prekes pridedant į nutolusį krepšelį |||&#x2705;
VaR9 | Prieš atliekant pirkimą vartotojas privalo prisijungti | Būtinas ||&#x2705;
AdR1 | Administratorius gali prisijungti prie sistemos naudodamas specialų svetainės adresą | Būtinas ||&#x2705;
AdR2 | Administratorius gali peržiūrėti prekių sąrašą | Būtinas || &#x2705;
AdR3 | Administratorius gali peržiūrėti pirkėjų (registruotų vartotojų) sąrašą | Būtinas || &#x2705;
AdR3.1 | Pirkėjų sąraše atvaizduojami pirkėjų elektroninio pašto adresai, užsakymų skaičius, bendra užsakymo suma, vidutinė užsakymo suma ||| &#x2705;
AdR3.2 | Pirkėjų sąraše galime atsidaryti detalesnį pirkėjo langą |||&#x2705;
AdR3.3 | Detalesniame pirkėjo lange vaizduojama visa pirkėjo užsakymų istorija |||&#x2705;
AdR4 | Administratorius gali blokuoti pasirinktą pirkėją | Būtinas || &#x2705;
AdR5 | Administratorius gali atblokuoti užblokuotą pirkėją | Būtinas || &#x2705;
AdR6 | Administratorius gali vykdyti užsakymą, t.y. keisti jo būsenas | Būtinas || &#x2705;
AdR6.1 | Galimos užsakymo būsenos: priimtas (po pavykusio mokėjimo), renkamas, išsiųstas, pristatytas ||| &#x2705;
AdR7 | Administratorius gali prisijungti kaip paprastas vartotojas naudodamas tą patį el. pašto adresą | Būtinas || &#x2705;
PrR1 | Sistemoje yra galimybė peržiūrėti prekes | Būtinas || &#x2705;
PrR2 | Prekės skirstomos į kategorijas | Pageidaujamas || &#x2705;
PrR2.1 | Kategorijas konfigūruoja administratorius ||| &#x2705;
PrR2.2 | Kiekviena kategorija gali turėti nulį ar daugiau subkategorijų ||| &#x2705;
PrR2.3 | Ištrynus kategoriją, kuri turi vaikinių kategorijų, vaikinių kategorijų tėvu tampa ištrintos kategorijos tėvas. ||| &#x2705;
PrR2.4 | Ištrynus kategoriją, kurioje yra produktų, produkto kategorija tampa ištrintos kategorijos tėvas. ||| &#x2705;
PrR2.5 | Jei po kategorijos trynimo prekė nebeturi kategorijos, ji tampa nekategorizuojama ||| &#x2705;
PrR3 | Prekės atvaizduojamos pagal kategorijas | Pageidaujamas || &#x2705;
PrR4 | Jei sąraše prekių daug, prekių sąrašas skaidomas į puslapius | Būtinas | Kiek prekių per puslapį? Ar tas skaičiu fiksuotas ar jį galima keisti? | &#x2705;
PrR5 | Galima filtruoti, kokios prekės atvaizduojamos | Būtinas | Kokie galimi filtrai? | &#x2705;
PrR6 | Galima prekių sąrašą importuoti bei eksportuoti Excel formatu | Pageidaujamas || &#x2705;
PrR6.1 | Vykdant prekių importą ar eksportą turi būti galima naudotis sistema (kurti, redaguoti prekes) | | | &#x2705;
PrR6.2 | Jei importo metu įvyksta klaida, rodomas papildomas peržiūros bei redagavimo langas, leidžiantis patikslinti duomenis ||| &#x2705;
PrR6.3 | Importuojant galima nurodyti URL iki paveikslėlio ||"Griežtų reikalavimų nuotraukų importavimui nėra, todėl jeigu liksime prie pirmo varianto irgi tinka."| &#x274C;
PrR7 | Prekėms gali būti suteikiamos nuolaidos | Pageidaujamas | | &#x231B;
PrR7.1 | Nuolaidos gali būti suteikiamos vienai prekei ||| &#x231B;
PrR7.2 | Nuolaidos gali būti suteikiamos prekių grupei ||| &#x231B;
PrR7.3 | Nuolaidos gali būti suteikiamos visoms prekėms ||| &#x231B;
PrR7.4 | Nuolaida turi galiojimo pradžios ir pabaigos datas  ||| &#x231B;
PrR7.5 | Nuolaida gali būti procentinė arba absoliuti ||| &#x231B;
PrR7.6 | Jei prekei vienu metu yra sukurta daugiau nei viena nuolaida, galioja ta, kuri duoda mažiausią galutinę kainą ||| &#x231B;
PrR7.7 | Prie nuolaidos galima nurodyti minimalią kainą, kurią gali įgyti produktas, kuriam taikoma ši nuolaida ||| &#x231B;
PrR8 | Prekės gali turėti požymius | Pageidaujamas || &#x2705;
PrR8.1 | Prekės požymiai vienodi visai kategorijai ||| &#x2705;
PrR9 | Šalia prekės aprašymo turi būti rodoma prekės nuotrauka | Pageidaujamas || &#x2705;
BR1 | Vartotojo pirkinių krepšelis turi būti saugojamas ir pasiekiamas kituose įrenginiuose | Būtinas || &#x2705;
BR2 | Svetainės dizainas turi būti pritaikytas mobiliems įrenginiams | Pageidaujamas || &#x231B;
BR3 | Apsipirkimą turi būti galima įvertinti | Pageidaujamas || &#x2705;
BR3.1 | Apsipirkimo vertinimą sudaro balas (nuo vieno iki penkių) bei laisvos formos tekstas ||| &#x2705;
BR3.2 | Pirkėjui siūloma įvertinti apsipirkimą tada, kai jo užsakymo būsena pasikeičia į "pristatytas" ||| &#x2705;
BR3.3 | Apsipirkimų įvertinimai rodomi tik administratoriaus puslapyje ||| &#x2705;
BR3.4 | Pirkėjui atmetus pasiūlymą palikti atsiliepimą, daugiau šis pasiūlymas pirkėjui nebepateikiamas ||| &#x2705;
BR4 | Puslapis pateikiamas lietuvių arba anglų kalba | Būtinas || &#x2705;
BR5 | Kainos saugomos dviejų ženklų po kablelio tikslumu | Būtinas ||&#x2705;
BR6 | Atliekant pirkimą turi būti galimybė įvesti pristatymo informaciją |Būtinas||&#x274C;
BR6.1 | Pristatymo informaciją sudaro pristatymo adresas ir gavėjo vardas bei pavardė |||&#x274C;
BR6.2 | Vartotojas gali pasirinkti įvestą informaciją išsaugoti į savo profilį |||&#x274C;
BR7 | Prekės yra rikiuojamos |||&#x274C;
BR7.1 | Rikiavimo būdą galima pasirinkti vartotojui |||&#x274C;
BR7.2 | Galimi rikiavimo būdai yra: pagal kainą, pagal nuolaidą, pagal įkėlimo datą |||&#x274C;
BR7.3 | Numatytasis rikiavimo būdas - pagal nuolaidą |||&#x274C;
BR8 | Pagrindiniame lange rodomas prekių sąrašas, kategorijos bei paieška pagal pavadinimą |||&#x2705;

# Patikslinti reikalavimai (2018-05-21)
Kodų prasmės:
* `VaR` - vartotojo reikalavimas
* `AdR` - administratoriaus reikalavimas
* `PrR` - prekės reikalavimas
* `BR` - bendrasis reikalavimas

Būsenos:
* &#x2705; - įvykdytas
* &#x274C; - neįvykdytas
* &#x231B; - vykdomas

| Kodas | Reikalavimas | Svarba | Komentaras | Būsena
--------|--------------|--------|------------|--------
VaR1 | Vartotojas gali susikurti paskyrą sistemoje | Būtinas || &#x2705;
VaR1.1 | Kuriant paskyrą būtina nurodyti elektroninio pašto adresą bei slaptažodį ||| &#x2705;
VaR2 | Vartotojas gali prisijungti prie sistemos naudodamas savo sukurtą paskyrą | Būtinas ||&#x2705;
VaR3 | Vartotojas gali redaguoti savo paskyrą | Būtinas | |&#x2705;
VaR4 | Vartotojas gali pirkti prekes, esančias jo krepšelyje | Būtinas ||&#x2705;
VaR5 | Vartotojas gali peržiūrėti savo pirkimų istoriją | Būtinas ||&#x2705;
VaR6 | Vartotoją turi būti galima unikaliai identifikuoti pagal jo elektroninio pašto adresą | Būtinas ||&#x2705;
VaR7 | Vartotojas gali įdėti prekes į savo krepšelį bei jas iš ten išimti | Būtinas || &#x2705;
VaR8 | Vartotojas nebūtinai turi būti prisijungęs, kad galėtų dėti prekes į krepšelį | Būtinas ||&#x2705;
VaR8.1 | Jei vartotojas turi prekių krepšelyje būdamas neprisijungęs ir tada prisijungia, turimas krepšelis jungiamas su saugomu sistemoje. |||&#x2705;
VaR9 | Prieš atliekant pirkimą vartotojas privalo prisijungti | Būtinas ||&#x2705;
AdR1 | Administratorius gali prisijungti prie sistemos naudodamas specialų svetainės adresą | Būtinas ||&#x2705;
AdR2 | Administratorius gali peržiūrėti prekių sąrašą | Būtinas || &#x2705;
AdR3 | Administratorius gali peržiūrėti pirkėjų (registruotų vartotojų) sąrašą | Būtinas || &#x2705;
AdR3.1 | Pirkėjų sąraše atvaizduojami pirkėjų elektroninio pašto adresai, užsakymų skaičius, bendra užsakymo suma, vidutinė užsakymo suma ||| &#x2705;
AdR3.2 | Pirkėjų sąraše galime atsidaryti detalesnį pirkėjo langą |||&#x2705;
AdR3.3 | Detalesniame pirkėjo lange vaizduojama visa pirkėjo užsakymų istorija |||&#x2705;
AdR4 | Administratorius gali blokuoti pasirinktą pirkėją | Būtinas || &#x2705;
AdR5 | Administratorius gali atblokuoti užblokuotą pirkėją | Būtinas || &#x2705;
AdR6 | Administratorius gali vykdyti užsakymą, t.y. keisti jo būsenas | Būtinas || &#x2705;
AdR6.1 | Galimos užsakymo būsenos: priimtas (po pavykusio mokėjimo), renkamas, išsiųstas, pristatytas ||| &#x2705;
AdR7 | Administratorius gali prisijungti kaip paprastas vartotojas naudodamas tą patį el. pašto adresą | Būtinas || &#x2705;
PrR1 | Sistemoje yra galimybė peržiūrėti prekes | Būtinas || &#x2705;
PrR2 | Prekės skirstomos į kategorijas | Pageidaujamas || &#x2705;
PrR2.1 | Kategorijas konfigūruoja administratorius ||| &#x2705;
PrR2.2 | Kiekviena kategorija gali turėti nulį ar daugiau subkategorijų ||| &#x2705;
PrR2.3 | Ištrynus kategoriją, kuri turi vaikinių kategorijų, vaikinių kategorijų tėvu tampa ištrintos kategorijos tėvas. ||| &#x274C;
PrR2.4 | Ištrynus kategoriją, kurioje yra produktų, produkto kategorija tampa ištrintos kategorijos tėvas. ||| &#x274C;
PrR2.5 | Jei po kategorijos trynimo prekė nebeturi kategorijos, ji tampa nekategorizuojama ||| &#x274C;
PrR3 | Prekės atvaizduojamos pagal kategorijas | Pageidaujamas || &#x2705;
PrR4 | Jei sąraše prekių daug, prekių sąrašas skaidomas į puslapius | Būtinas | Kiek prekių per puslapį? Ar tas skaičiu fiksuotas ar jį galima keisti? | &#x2705;
PrR5 | Galima filtruoti, kokios prekės atvaizduojamos | Būtinas | Kokie galimi filtrai? | &#x2705;
PrR6 | Galima prekių sąrašą importuoti bei eksportuoti Excel formatu | Pageidaujamas || &#x2705;
PrR6.1 | Vykdant prekių importą ar eksportą turi būti galima naudotis sistema (kurti, redaguoti prekes) | | | &#x2705;
PrR6.2 | Jei importo metu įvyksta klaida, rodomas papildomas peržiūros bei redagavimo langas, leidžiantis patikslinti duomenis ||| &#x2705;
PrR7 | Prekėms gali būti suteikiamos nuolaidos | Pageidaujamas | | &#x231B;
PrR7.1 | Nuolaidos gali būti suteikiamos vienai prekei ||| &#x231B;
PrR7.2 | Nuolaidos gali būti suteikiamos prekių grupei ||| &#x231B;
PrR7.3 | Nuolaidos gali būti suteikiamos visoms prekėms ||| &#x231B;
PrR7.4 | Nuolaida turi galiojimo pradžios ir pabaigos datas  ||| &#x231B;
PrR7.5 | Nuolaida gali būti procentinė arba absoliuti ||| &#x231B;
PrR7.6 | Jei prekei vienu metu yra sukurta daugiau nei viena nuolaida, galioja ta, kuri duoda mažiausią galutinę kainą ||| &#x231B;
PrR8 | Prekės gali turėti požymius | Pageidaujamas || &#x2705;
PrR8.1 | Prekės požymiai vienodi visai kategorijai ||| &#x2705;
PrR9 | Šalia prekės aprašymo turi būti rodoma prekės nuotrauka | Pageidaujamas || &#x2705;
BR1 | Vartotojo pirkinių krepšelis turi būti saugojamas ir pasiekiamas kituose įrenginiuose | Būtinas || &#x2705;
BR2 | Svetainės dizainas turi būti pritaikytas mobiliems įrenginiams | Pageidaujamas || &#x231B;
BR3 | Apsipirkimą turi būti galima įvertinti | Pageidaujamas || &#x2705;
BR3.1 | Apsipirkimo vertinimą sudaro balas (nuo vieno iki penkių) bei laisvos formos tekstas ||| &#x2705;
BR3.2 | Pirkėjui siūloma įvertinti apsipirkimą tada, kai jo užsakymo būsena pasikeičia į "pristatytas" ||| &#x2705;
BR3.3 | Apsipirkimų įvertinimai rodomi tik administratoriaus puslapyje ||| &#x2705;
BR3.4 | Pirkėjui atmetus pasiūlymą palikti atsiliepimą, daugiau šis pasiūlymas pirkėjui nebepateikiamas ||| &#x2705;
BR4 | Puslapis pateikiamas lietuvių arba anglų kalba | Būtinas || &#x2705;
BR5 | Kainos saugomos dviejų ženklų po kablelio tikslumu | Būtinas ||&#x2705;

# Patikslinti reikalavimai (2018-03-20)
Kodų prasmės:
* `VaR` - vartotojo reikalavimas
* `AdR` - administratoriaus reikalavimas
* `PrR` - prekės reikalavimas
* `BR` - bendrasis reikalavimas

Būsenos:
* &#x2705; - įvykdytas
* &#x274C; - neįvykdytas
* &#x231B; - vykdomas

| Kodas | Reikalavimas | Svarba | Komentaras | Būsena
--------|--------------|--------|------------|--------
VaR1 | Vartotojas gali susikurti paskyrą sistemoje | Būtinas || &#x2705;
VaR1.1 | Kuriant paskyrą būtina nurodyti elektroninio pašto adresą bei slaptažodį ||| &#x2705;
VaR2 | Vartotojas gali prisijungti prie sistemos naudodamas savo sukurtą paskyrą | Būtinas ||&#x2705;
VaR3 | Vartotojas gali redaguoti savo paskyrą | Būtinas | Kas sudaro paskyrą? Ką galima redaguoti? |&#x2705;
VaR4 | Vartotojas gali pirkti prekes, esančias jo krepšelyje | Būtinas ||&#x2705;
VaR5 | Vartotojas gali peržiūrėti savo pirkimų istoriją | Būtinas ||&#x2705;
VaR6 | Vartotoją turi būti galima unikaliai identifikuoti pagal jo elektroninio pašto adresą | Būtinas ||&#x2705;
VaR7 | Vartotojas gali įdėti prekes į savo krepšelį bei jas iš ten išimti | Būtinas || &#x2705;
VaR8 | Vartotojas nebūtinai turi būti prisijungęs, kad galėtų dėti prekes į krepšelį | Būtinas ||&#x231B;
VaR9 | Prieš atliekant pirkimą vartotojas privalo prisijungti | Būtinas ||&#x2705;
AdR1 | Administratorius gali prisijungti prie sistemos naudodamas specialų svetainės adresą | Būtinas ||&#x2705;
AdR2 | Administratorius gali peržiūrėti prekių sąrašą | Būtinas || &#x2705;
AdR3 | Administratorius gali peržiūrėti pirkėjų (registruotų vartotojų) sąrašą | Būtinas || &#x2705;
AdR3.1 | Pirkėjų sąraše atvaizduojami pirkėjų elektroninio pašto adresai, užsakymų skaičius, bendra užsakymo suma, vidutinė užsakymo suma ||| &#x2705;
AdR3.2 | Pirkėjų sąraše galime atsidaryti detalesnį pirkėjo langą |||&#x2705;
AdR3.3 | Detalesniame pirkėjo lange vaizduojama visa pirkėjo užsakymų istorija |||&#x2705;
AdR4 | Administratorius gali blokuoti pasirinktą pirkėją | Būtinas || &#x2705;
AdR5 | Administratorius gali atblokuoti užblokuotą pirkėją | Būtinas || &#x2705;
AdR6 | Administratorius gali vykdyti užsakymą, t.y. keisti jo būsenas | Būtinas || &#x2705;
AdR6.1 | Galimos užsakymo būsenos: priimtas (po pavykusio mokėjimo), renkamas, išsiųstas, pristatytas ||| &#x2705;
AdR7 | Administratorius gali prisijungti kaip paprastas vartotojas naudodamas tą patį el. pašto adresą | Būtinas || &#x2705;
PrR1 | Sistemoje yra galimybė peržiūrėti prekes | Būtinas || &#x2705;
PrR2 | Prekės skirstomos į kategorijas | Pageidaujamas || &#x2705;
PrR2.1 | Kategorijas konfigūruoja administratorius ||| &#x2705;
PrR2.2 | Kiekviena kategorija gali turėti nulį ar daugiau subkategorijų ||| &#x2705;
PrR3 | Prekės atvaizduojamos pagal kategorijas | Pageidaujamas || &#x2705;
PrR4 | Jei sąraše prekių daug, prekių sąrašas skaidomas į puslapius | Būtinas | Kiek prekių per puslapį? Ar tas skaičiu fiksuotas ar jį galima keisti? | &#x2705;
PrR5 | Galima filtruoti, kokios prekės atvaizduojamos | Būtinas | Kokie galimi filtrai? | &#x2705;
PrR6 | Galima prekių sąrašą importuoti bei eksportuoti Excel formatu | Pageidaujamas | Kokio formato lentelės Excel? | &#x2705;
PrR6.1 | Vykdant prekių importą ar eksportą turi būti galima naudotis sistema (kurti, redaguoti prekes) | | Reiktų patikslinimo dėl "naudotis sistema" | &#x2705;
PrR6.2 | Jei importo metu įvyksta klaida, rodomas papildomas peržiūros bei redagavimo langas, leidžiantis patikslinti duomenis ||| &#x2705;
PrR7 | Prekėms gali būti suteikiamos nuolaidos | Pageidaujamas | Kokios nuolaidos (su kodu, visoms tam tikro tipo prekėms, tam tikriems vartotojams, tam tikrą dieną, ...)? | &#x274C;
PrR7.1 | Nuolaidos gali būti suteikiamos vienai prekei ||| &#x274C;
PrR7.2 | Nuolaidos gali būti suteikiamos prekių grupei ||| &#x274C;
PrR7.3 | Nuolaidos gali būti suteikiamos visoms prekėms ||| &#x274C;
PrR7.4 | Nuolaida turi galiojimo pradžios ir pabaigos datas  ||| &#x274C;
PrR7.5 | Nuolaida gali būti procentinė arba absoliuti ||| &#x274C;
PrR7.6 | Jei prekei vienu metu yra sukurta daugiau nei viena nuolaida, galioja ta, kuri duoda mažiausią galutinę kainą ||| &#x274C;
PrR8 | Prekės gali turėti požymius | Pageidaujamas || &#x2705;
PrR8.1 | Prekės požymiai vienodi visai kategorijai ||| &#x231B;
PrR9 | Šalia prekės aprašymo turi būti rodoma prekės nuotrauka | Pageidaujamas || &#x2705;
BR1 | Vartotojo pirkinių krepšelis turi būti saugojamas ir pasiekiamas kituose įrenginiuose | Būtinas || &#x2705;
BR2 | Svetainės dizainas turi būti pritaikytas mobiliems įrenginiams | Pageidaujamas || &#x231B;
BR3 | Apsipirkimą turi būti galima įvertinti | Pageidaujamas || &#x2705;
BR3.1 | Apsipirkimo vertinimą sudaro balas (nuo vieno iki penkių) bei laisvos formos tekstas ||| &#x2705;
BR3.2 | Pirkėjui siūloma įvertinti apsipirkimą tada, kai jo užsakymo būsena pasikeičia į "pristatytas" ||| &#x2705;
BR4 | Puslapis pateikiamas lietuvių arba anglų kalba | Būtinas || &#x2705;


# Patikslinti reikalavimai (2018-02-27)
Kodų prasmės:
* `VaR` - vartotojo reikalavimas
* `AdR` - administratoriaus reikalavimas
* `PrR` - prekės reikalavimas
* `BR` - bendrasis reikalavimas

| Kodas | Reikalavimas | Svarba | Komentaras
--------|--------------|--------|------------
VaR1 | Vartotojas gali susikurti paskyrą sistemoje | Būtinas
VaR1.1 | Kuriant paskyrą būtina nurodyti elektroninio pašto adresą bei slaptažodį | Būtinas
VaR2 | Vartotojas gali prisijungti prie sistemos naudodamas savo sukurtą paskyrą | Būtinas
VaR3 | Vartotojas gali redaguoti savo paskyrą | Būtinas | Kas sudaro paskyrą? Ką galima redaguoti?
VaR4 | Vartotojas gali pirkti prekes, esančias jo krepšelyje | Būtinas
VaR5 | Vartotojas gali peržiūrėti savo pirkimų istoriją | Būtinas
VaR6 | Vartotoją turi būti galima unikaliai identifikuoti pagal jo elektroninio pašto adresą | Būtinas
VaR7 | Vartotojas gali įdėti prekes į savo krepšelį bei jas iš ten išimti | Būtinas
VaR8 | Vartotojas nebūtinai turi būti prisijungęs, kad galėtų dėti prekes į krepšelį | Būtinas
VaR9 | Prieš atliekant pirkimą vartotojas privalo prisijungti | Būtinas
AdR1 | Administratorius gali prisijungti prie sistemos naudodamas specialų svetainės adresą | Būtinas
AdR2 | Administratorius gali peržiūrėti prekių sąrašą | Būtinas
AdR3 | Administratorius gali peržiūrėti pirkėjų sąrašą | Būtinas
AdR3.1 | Pirkėjų sąraše atvaizduojami pirkėjų elektroninio pašto adresai, užsakymų skaičius, bendra užsakymo suma, vidutinė užsakymo suma | Būtinas
AdR3.2 | Pirkėjų sąraše galime atsidaryti detalesnį pirkėjo langą | Būtinas
AdR3.3 | Detalesniame pirkėjo lange vaizduojama visa pirkėjo užsakymų istorija | Būtinas
AdR4 | Administratorius gali blokuoti pasirinktą pirkėją | Būtinas
AdR5 | Administratorius gali atblokuoti užblokuotą pirkėją | Būtinas
AdR6 | Administratorius gali vykdyti užsakymą, t.y. keisti jo būsenas | Būtinas
AdR6.1 | Galimos užsakymo būsenos: priimtas (po pavykusio mokėjimo), renkamas, išsiųstas, pristatytas | Būtinas
AdR7 | Administratorius gali prisijungti kaip paprastas vartotojas naudodamas tą patį el. pašto adresą | Būtinas
PrR1 | Sistemoje yra galimybė peržiūrėti prekes | Būtinas
PrR2 | Prekės skirstomos į kategorijas | Pageidaujamas | Kokios gali būti kategorijos? Ar kategorizuoja administratorius?
PrR3 | Prekės atvaizduojamos pagal kategorijas | Pageidaujamas
PrR4 | Jei sąraše prekių daug, prekių sąrašas skaidomas į puslapius | Būtinas | Kiek prekių per puslapį? Ar tas skaičiu fiksuotas ar jį galima keisti?
PrR5 | Galima filtruoti, kokios prekės atvaizduojamos | Būtinas | Kokie galimi filtrai?
PrR6 | Galima prekių sąrašą importuoti bei eksportuoti Excel formatu | Pageidaujamas | Kokio formato lentelės Excel?
PrR6.1 | Vykdant prekių importą ar eksportą turi būti galima naudotis sistema (kurti, redaguoti prekes) | Pageidaujamas | Reiktų patikslinimo dėl "naudotis sistema"
PrR7 | Prekėms gali būti suteikiamos nuolaidos | Pageidaujamas | Kokios nuolaidos (su kodu, visoms tam tikro tipo prekėms, tam tikriems vartotojams, tam tikrą dieną, ...)?
PrR8 | Prekės gali turėti požymius | Pageidaujamas | Kokie galimi požymiai?
PrR9 | Šalia prekės aprašymo turi būti rodoma prekės nuotrauka | Pageidaujamas
BR1 | Vartotojo pirkinių krepšelis turi būti saugojamas ir pasiekiamas kituose įrenginiuose | Būtinas
BR2 | Svetainės dizainas turi būti pritaikytas mobiliems įrenginiams | Pageidaujamas
BR3 | Apsipirkimą turi būti galima įvertinti | Pageidaujamas | Ar vertinamos konkrečios prekės, ar visa apsipirkimo patirtis bendrai?

# Poreikiai
Užsakovas: įmonė importuoja įvairius produktus ir parduoda juos platintojams, kurie prekes parduoda savo parduotuvių tinkluose. Įmonės vadovybė nusprendė, kad reikia plėsti įmonės veiklos sritis – pradėti ir patiems pardavinėti savo importuojamas prekes (internetu). Buvo pasirinktas variantas nusipirkti elektroninės prekybos sistemos kūrimo paslaugas, o ne naudoti vieną iš rinkoje jau esančių produktų.

**Reikiamas funkcionalumas:**

**Pirkėjas:**
1. Susikurti, redaguoti paskyrą. Prisijungti prie sistemos.
1. Peržiūrėti prekes
1. Įdėti, išimti prekes iš krepšelio.
1. Pirkti prekes esančias krepšelyje.
1. Peržiūrėti savo pirkimo istoriją.

**Administratorius:**
1. Prisijungti prie sistemos
1. Peržiūrėti, kurti, trinti, redaguoti prekes.
1. Peržiūrėti pirkėjų sąrašą, blokuoti pirkėjus
1. Vykdyti užsakymus

**Pageidaujami sistemos išplėtimai:**
1. Prekių eksportas / importas (Excel formatu)
1. Nuolaidos
1. Prekių skirstymas į kategorijas
1. Prekės gali turėti požymius
1. Pridėti prekių nuotraukas prie aprašymų
1. Vykdant importą/eksportą galima naudotis sistema - kurti, redaguoti prekes.
1. Dizaino pritaikymas mobiliems įrenginiams (responsive design)
1. Apsipirkimo įvertinimas