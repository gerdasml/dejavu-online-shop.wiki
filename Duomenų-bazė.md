Sistema naudoja duomenų bazę saugoti visiems su sistema susijusiems duomenims.

Žemiau pateikiama duomenų bazės struktūra.

## Vartotojai ir prisijungimai
Su vartotojais susijusiai informacijai saugoti duomenų bazėje naudojamos dvi lentelės:

![Vartotojų lentelės](./images/diagrams/db_user/diagram.png)

Lentelė `User` skirta saugoti paties vartotojo informacijai - prisijungimo bei asmeniniams duomenims. Šioje lentelėje vartotoją unikaliai identifikuoja `id` ir elektroninio pašto adresas (`email`).

Lentelė `UserToken` skirta saugoti vartotojo autorizavimo informacijai. Kiekvienam vartotojui yra priskiriamas unikalus kodas (`accessToken`), kuris išduodamas vartotojui, kai šis teisingai įveda savo prisijungimo duomenis (el. paštą bei slaptažodį). Šį kodą vartotojas toliau gali naudoti darydamas užklausas į apsaugotus mūsų API metodus. Vartotojui atsijungus šis kodas sugeneruojamas iš naujo, kad nebebūtų įmanoma prisijungti su senuoju.