Sistema naudoja duomenų bazę saugoti visiems su sistema susijusiems duomenims.

Žemiau pateikiama duomenų bazės struktūra.

## Vartotojai ir prisijungimai
Su vartotojais susijusiai informacijai saugoti duomenų bazėje naudojama lentelė `User`:

![Vartotojų lentelė](./images/diagrams/db_user/diagram.png)

Lentelė `User` skirta saugoti paties vartotojo informacijai - prisijungimo bei asmeniniams duomenims. Šioje lentelėje vartotoją unikaliai identifikuoja `id` ir elektroninio pašto adresas (`email`).