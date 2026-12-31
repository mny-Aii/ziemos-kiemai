# Daugiabučio išorė

Abu 4096 × 4096 px rinkiniai skirti tik nepermatomoms išorinėms sienų plokštumoms. [Peržiūra](../Preview/Exterior.jpg) rodo apšviestą paviršių, artimą iškarpą ir jos žemėlapius. Ten plokštė pastumta UV erdvėje, kad matytųsi vertikalios ir horizontalios siūlių sankirta. Pačiuose failuose siūlių centrai sutampa su tekstūros kraštais.

| Failo pagrindas | Vieta | UV 0–1 plotis × aukštis | FX.R |
|---|---|---|---|
| `T_Exterior_Panel` | Šiltai pilkas betonas, smulkus užpildas, nutrupėjusios briaunos ir elastingos siūlės | 3,20 × 2,82 m | Tarpplokštinė siūlė |
| `T_Exterior_Plinth` | Rusvai violetinis cokolis su pažeista mineraline danga ir po atodrėkio likusia druska | 2,40 × 1,20 m | Nusilupusi apdaila |

## UV ir angos

Plokštės dydis atitinka `Blocks/T_Block_Panel`. Seną sienos medžiagą gali keisti išlaikydamas jos mastelį. Jei aukšto matmenys projekte kitokie, svarbiau sutapatinti siūles su esamų aukštų ir sekcijų ribomis. Kiekvieną vientisą aklinos sienos atkarpą, įskaitant plotus tarp langų, virš angų ir po palangėmis, imk iš bendros fasado koordinačių sistemos. Kad neatsirastų pasikartojančių siūlių, kiekvienam trumpam fragmentui priskirk tik jį atitinkantį bendros sienos UV intervalą.

Abiem ašimis įjunk `Wrap`, +U nukreipk išilgai sienos, +V žemyn. Cokolį pradėk ties jo viršutine briauna. Plokštės medžiagą ribok esamu sienos medžiagos lizdu arba nepermatomo mūro kauke. Palik vietoje visus originalius angokraščių profilius, langus, balkonus, duris, turėklus bei jų angas. Esamų šešėlių nuo balkonų ir medžių į spalvą įmaišyti nereikia.

## Aukštis, drėgmė ir apšvietimas

- **BC** yra sRGB spalva. Likę keturi PNG yra tiesiniai.
- **N** naudoja „DirectX“ tangentinę kryptį. „OpenGL“ medžiagoje vieną kartą apversk žalią kanalą. **ORM** turi vietinį aplinkos užtemdymą, šiurkštumą ir nulinį metališkumą.
- **H** yra vieno kanalo 16 bitų aukštis. Abiem rinkiniams aukštis milimetrais lygus `H × 16`. Geometrijos poslinkį skaičiuok nuo maždaug 10,5 mm betono ir 9,8 mm cokolio plokštumos. Ties angomis bei tolimuose planuose reljefą rodyk vien normalėmis.
- **FX.G** yra polinkis sugerti drėgmę, **FX.B** žymi druską ir kalkių apnašas. Lietui prasidėjus G daugink iš sieną pasiekusio vandens kiekio. Drėgnas vietas šiek tiek patamsink ir sumažink jų šiurkštumą. Džiūstančioje sienoje B išryškink palaipsniui. FX.R reikšmė priklauso nuo medžiagos ir nurodyta lentelėje.
