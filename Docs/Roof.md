# Garažo stogo danga

Abu 4096 × 4096 px rinkiniai skirti plokščio garažo stogo viršui. [Peržiūra](../Preview/Roof.jpg) rodo apšviestą paviršių, natūralaus dydžio iškarpas ir atskirus žemėlapius. Dešinėje šlapios vietos atspindi pavyzdinį dangų pagal vandens kaupimosi kaukę. Bazinėje spalvoje dangaus atspindžių nėra.

| Failo pagrindas | Danga | Juostų kryptis |
|---|---|---|
| `T_Roof_Felt` | Melsvai pilka bituminė danga su skalūno pabarstu, užlaidomis ir pavieniais taisymais | Išilgai V |
| `T_Roof_Patched` | Drėgnesnė sena danga su stačiakampiais lopais, mastika užtaisytais įtrūkimais ir įdubomis | Išilgai U |

Abiem ašimis pasirink `Wrap`. Vienas UV kvadratas dengia **3,60 × 3,60 m**. Keturių juostų žingsnis yra 90 cm. Norint išlaikyti juostų kryptį keičiant rinkinį, pasuk UV 90° ir atitinkamai persuk iškoduotą normalės XY vektorių. Gretimiems garažams UV pradžią keisk ties stogų ribomis. Kraštų skardą, latakus ir parapetus palik atskiroje geometrijoje.

## Kanalai ir oras

- **BC** yra sRGB bituminės dangos spalva. Likę keturi PNG yra tiesiniai.
- **N** yra „DirectX“ tangentinės normalės. „OpenGL“ medžiagoje vieną kartą apversk G. **ORM** turi vietinį aplinkos užtemdymą, šiurkštumą ir nulinį metališkumą.
- **H** yra vieno kanalo 16 bitų aukštis. H × 24 duoda milimetrus. Plokštumos atskaitai naudok maždaug 8,5 mm. Arti kameros aukštis išryškina juostų užlaidas ir lopus.
- **FX.R** išskiria siūlėse bei aplink lopus išsispaudusią bituminę mastiką. **FX.G** išryškina žemesnes vietas, kuriose kaupiasi vanduo. **FX.B** žymi paviršiaus gebėjimą sulaikyti sniegą.

Lietaus ir atlydžio metu G daugink iš sukaupto vandens kiekio. Balos centre slopink grūdėtą normalę, mažink šiurkštumą ir atspindėk scenos dangų. „Patched“ rinkinyje dalis paviršiaus jau patamsinta bei išlyginta pagal drėgmę. Pradėk nuo nedidelio papildomo spalvos pokyčio. Sniego kaupimuisi B derink su esamu stogo nuolydžiu bei vėjo lauku. Atlydžio metu mažėjant sniego storiui G zonose gali išlikti vanduo. Stogo kraštą, lietvamzdžių vietas ir tikrą nutekėjimo kryptį nustatyk pagal garažo geometriją.
