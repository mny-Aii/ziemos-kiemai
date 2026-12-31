# Garažo vartų skarda

Abu rinkiniai sukurti iš karto **4096 × 4096 px** raiška. Kiekvienas dengia 80 × 80 cm skardos plotą, kartojasi abiem ašimis ir neturi ant paviršiaus nupieštų spynų, vyrių ar rankenų. [Peržiūra](../Preview/Sheet.jpg) rodo pagal žemėlapius apšviestą paviršių, natūralaus dydžio iškarpą ir penkis atskirus kanalų rinkinius.

| Failo pagrindas | Paviršius | Aukštis mm |
|---|---|---|
| `T_Sheet_Enamel` | Melsvas emalis, smulkios šlifavimo linijos, pavienės rūdžių dėmelės ir įrėžiai | (H − 0,5) × 2 |
| `T_Sheet_Flaked` | Suskilęs žalsvas emalis, iškilę dažų pakraščiai, gilūs korozijos židiniai ir nutekėjimai | (H − 0,5) × 6 |

## Žemėlapiai

- **BC** yra sRGB skardos spalva. Likę keturi failai yra tiesiniai.
- **N** yra „DirectX“ tangentinės normalės. „OpenGL“ medžiagoje vieną kartą apversk G. **H** yra vieno kanalo 16 bitų aukštis. H = 0,5 sutampa su atskaitos plokštuma.
- **ORM** saugo aplinkos okliuziją, šiurkštumą ir metališkumą. Metališkumas didelis tik ten, kur matyti plikas plienas.
- **FX** atskiria išlikusius dažus (R), oksidą (G) bei atvirą plieną (B). Svorio suma lygi vienetui su 8 bitų apvalinimo paklaida.

## Kaip pritaikyti vartams

1. Imk vietines varčios koordinates. Abiem ašims pasirink `Wrap`, +V nukreipk žemyn. 1,3 × 2,1 m varčiai tekstūra kartosis 1,625 × 2,625 karto. Skirtingoms varčioms priskirk atskirus UV poslinkius. Tvirtinimo detales laikyk atskiroje geometrijoje.
2. Keičiant spalvą daugink **tiesinę** BC spalvą iš naujo ir esamo dažų atspalvių santykio. Gautą variantą sumaišyk su originalu pagal FX.R. Taip išliks oksido ir metalo spalvos. Bazinis melsvo emalio sRGB tonas yra `#325364`, žalio – `#3D5F58`.
3. Prie jau tekstūruotų vartų pradėk nuo papildomos normalės ir šiurkštumo. Vietinę rūdžių kaukę derink prie varčios apačios, pažeidimų ir vyrių. Jei spalvą jau pateikia didelis vartų vaizdas, naują skardos BC įmaišyk tik norimose vietose.
4. Artimame plane prieš naudojant H reljefui patikrink matavimo vienetus. Pritaikęs tą patį reljefą geometrijai ir normalėms, sumažink normalės stiprumą. Toliau nuo kameros naudok mip lygius ir palik platesnį dėvėjimosi raštą.
