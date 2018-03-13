Projekto kodui grupuoti naudojama *Maven* modulių sistema.

Projekto modulių pavadinimų šablonas: `djv-moduliopavadinimas`.

Toliau aprašomi projektą sudarantys moduliai.

## `djv-shop`
Tai - pagrindinis projekto modulis. Jis savyje kodo neturi, tačiau jis yra tėvinis visų kitų modulių modulis.

Pagrindinė jo paskirtis - laikyti sąrašą modulių, nuo kurių priklauso sistema, bei jų versijas. Ši informacija laikoma pagrindiniame `pom.xml` faile. 

`<properties>` skiltyje rašomos išorinių modulių versijos formatu `<kitas-modulis.version>1.1.3</kitas-modulis.version>`. Toliau šios aprašytos konstantos gali būti pasiekiamos likusiose `pom.xml` failo vietose rašant `${kitas-modulis.version}`.

`<dependencyManagement>` skiltyje aprašomi patys išoriniai moduliai bei jų versijos. Taip padarius susidaro galimybė vaikiniuose moduliuose naudoti šiuos išorinius modulius nenurodant jų versijos. Vadinasi, versijas tvarkyti galima vienoje vietoje - šiame `pom.xml` faile.

## `djv-web`
Modulio paskirtis - laikyti paties internetinio puslapio kodą, nurodyti kelią, kaip jį pasiekti, bei surinkti REST API metodus iš kitų modulių.

Internetinio puslapio kodas, parašytas naudojant *TypeScript* programavimo kalbą bei *React* biblioteką, laikomas aplanke `src/main/webapp/`. 

Aplanke `src/main/resources/` yra du svarbūs failai - `application.yml` bei `application-prod.yml`. Šie failai skirti sistemos konfigūracijai - čia laikomi įvairūs nustatymai. `application.yml` naudojamas, kuomet nenurodoma konkreti sistemos veikimo aplinka, o `application-prod.yml` - kuomet naudojama aplinka `prod`. Šio atskyrimo paskirtis - naudoti skirtingą konfigūraciją skirtingose aplinkose (pvz., galima naudoti *in-memory* duomenų bazę dirbant lokaliai, tačiau *MySQL* duomenų bazę paleidus sistemą serveryje).

Aplanke `src/main/java/` yra Java klasės:
* `lt.dejavu.web.ShopApplication` - pagrindinis sistemos įeities taškas
* `lt.dejavu.web.ShopController` - kontroleris, atsakingas už internetinio puslapio prieigą. Jis nurodo, kad nuejus kelu `/` bus pasiekiamas `index.html` failas, o jame bus klientas, paimtas iš jau aptarto `src/main/webapp/` aplanko.
* `lt.dejavu.web.configuration.*` - klasės, nurodančios visam projektui bendrą konfigūraciją.

**Svarbu:** `pom.xml` faile, `<dependencies>` skiltyje reikia nurodyti vaikinius modulius, kuriuose yra nors vienas REST kontroleris. To nepadarius, leidžiant sistemą tų kontrolerių neras *Spring* konteineris ir jie nebus paleisti.

## `djv-user`
Modulio paskirtis - apibrėžti su sistemos naudotojais susijusias esybes bei veiksmus su jomis.

## `djv-security`
Modulio paskirtis - aprašyti logiką, susijusią su naudotojų autentikavimu. Pagrindinė modulio klasė - `lt.dejavu.auth.security.service.SecurityServiceImpl`. Ji implementuoja interfeisą `lt.dejavu.auth.service.SecurityService`, esantį jau aptartame `djv-user` modulyje. Ši klasė įgyvendina du svarbius metodus: `String generateToken (User user)` bei `void authorize (String authHeader, Endpoint endpoint)`. Pirmasis metodas atsakingas už prieigos rakto (angl. *access token*) generavimą tam tikram vartotojui, o antrasis - už tikrinimą, ar užklausa su tam tikru prieigos raktu gali pasiekti nurodytą REST API metodą.

### Prieigos raktų mechanizmas
Prieigos raktų paskirtis - suteikti prisijungusiems (ir tik prisijungusiems) vartotojams galimybę kviesti apsaugotus REST API metodus.

#### Konfigūracija 
Kokiais metodais kurie naudotojai gali naudotis yra nurodoma jau anksčiau aptartoje konfigūracijoje (`application.yml`) po raktu `auth.rights`. Konfigūracijos pavyzdys:
```
auth:
  secret: changeit
  rights:
    REGULAR:
      - GET /api/user/{id}
      - POST /api/user/{id}
    ADMIN:
      - GET /api/user/*
      - GET /api/user/
      - POST /api/user/*/ban
``` 
Kaip galima pastebėti, konfigūracija skirstoma pagal naudotojo tipą (`REGULAR` arba `ADMIN`). Kiekvienas API metodas aprašomas formatu `METHOD URL`, kur `METHOD` - HTTP metodas (pvz., `GET`, `POST` ar kiti), o `URL` - pasiekiamos adreso šablonas. Šablone galima naudoti žvaigždutes bei parametrus. Žvaigždutė reiškia bet kokį tekstą (taigi `/api/user/*` atitiktų adresus `/api/user/1` bei `/api/user/123456` ir panašius). Parametrai naudojami įstatyti konkretaus naudotojo tam tikrai informacijai (apie tai - šiek tiek toliau). Parametrų formatas: `{paramVardas}`. Šiame pavyzdyje matomas parametras `{id}`. Tai reiškia, kad vietoj jo bus įstatomas konkretus prisijungusio vartotojo ID. Pavyzdžiui, jei prisijungia vartotojas, kurio ID yra lygus `2`, tai jis galės pasiekti kelią `/api/user/2`, tačiau kelio `/api/user/1` - ne.

#### Prieigos raktų formatas
Prieigos raktai su kiekviena užklausa į mūsų API turi būti siunčiame `Authorization` header'yje, prieš patį raktą pridedant tekstą `Bearer `. Pats raktas susideda iš dviejų tašku atskirtų dalių - informacijos (payload) bei parašo (signature). Tiek viena, tiek kita dalys - *Base64* formatu užkoduota informacija.

*Payload* dalyje saugoma informacija, reikalinga nustatyti, ar užklausa gali kviesti tam tikrus API metodus. Čia saugoma ši užkoduota informacija:
* `userId` - naudotojo, kuriam išduotas prieigo raktas, identifikacinis numeris.
* `expiration` - UNIX laiko žymė, nurodanti, kada prieigos raktas baigs galioti (numatytuoju atveju - po valandos nuo prisijungimo).
* `endpoints` - sąrašas API metodų aprašų. Juos sudaro dvi dalys - `method` ir `path`. `method` - HTTP metodas, kurį leidžiama naudoti, o `path` - reguliari išraiška (*RegEx*), nurodanti, kokius metodus galima kviesti.

*Signature* dalies paskirtis - patikrinti, ar *payload* dalis nėra pažeista. *Signature* dalis sugeneruojama išduodant prieigos raktą. Generuojama yra pritaikant *HmacSHA256* algoritmą ir užkoduojant *payload* dalį su slaptu, tik sistemai žinomu raktu. Šis raktas nurodomas parametru `auth.secret`.

#### Pavyzdys

Pavyzdinis prieigos raktas:
`eyJ1c2VySWQiOjEsImV4cGlyYXRpb24iOjE1MjA4NjA4ODYuMzQ0MDAwMDAwLCJlbmRwb2ludHMiOlt7Im1ldGhvZCI6IkdFVCIsInBhdGgiOiJeL2FwaS9hdXRoL3VzZXIvMSQifSx7Im1ldGhvZCI6IlBPU1QiLCJwYXRoIjoiXi9hcGkvYXV0aC91c2VyLzEkIn1dfQ==.ZJcVQ60KGgR2sf10a7UMUvPxlM+iMG1Ub1scT9PwTkY=`

Jo *payload* dalis: `eyJ1c2VySWQiOjEsImV4cGlyYXRpb24iOjE1MjA4NjA4ODYuMzQ0MDAwMDAwLCJlbmRwb2ludHMiOlt7Im1ldGhvZCI6IkdFVCIsInBhdGgiOiJeL2FwaS9hdXRoL3VzZXIvMSQifSx7Im1ldGhvZCI6IlBPU1QiLCJwYXRoIjoiXi9hcGkvYXV0aC91c2VyLzEkIn1dfQ==`

*Signature* dalis:
`ZJcVQ60KGgR2sf10a7UMUvPxlM+iMG1Ub1scT9PwTkY=`

*Payload* dalį atšifravus naudojant Base64 dekoderį, gauname tokią informaciją (čia ji tik suformatuota, kad būtų lengviau skaityti):
```
{
    "userId" : 1,
    "expiration" : 1520860886.344000000,
    "endpoints" : [
        {
            "method" : "GET",
            "path" : "^/api/auth/user/1$"
        },
        {
            "method" : "POST",
            "path" : "^/api/auth/user/1$"
        }
    ]
}
```

Iš kliento šis prieigos raktas turėtų būti siunčiamas naudojant `Authorization` HTTP header'į, kurio reikšmė turėtų būti `Bearer eyJ1c2VySWQiOjEsImV4cGlyYXRpb24iOjE1MjA4NjA4ODYuMzQ0MDAwMDAwLCJlbmRwb2ludHMiOlt7Im1ldGhvZCI6IkdFVCIsInBhdGgiOiJeL2FwaS9hdXRoL3VzZXIvMSQifSx7Im1ldGhvZCI6IlBPU1QiLCJwYXRoIjoiXi9hcGkvYXV0aC91c2VyLzEkIn1dfQ==.ZJcVQ60KGgR2sf10a7UMUvPxlM+iMG1Ub1scT9PwTkY=`