# Garažų eilė

[4K vartai](Gates.md) · [Furnitūra](Fittings.md) · [Stogai](Roof.md) · [Žaidimo UV0](GarageUV.md)

[Fotorealistiškesnis 4K mūras ir artimo plano sienos medžiaga](Facade.md) naudoja tą patį plytų žingsnį. Toliau aprašytas pradinis 2K rinkinys.

Atskirk sienos, vartų ir apdailos UV. Vartų raštą priskirk visai angai, o mūro siūles tęsk per gretimų garažų ribas. Įvažiavimui tinkamiausias šiltas `Apricot` mūras. Tamsesniu `Kiln` mūru galima pažymėti remontuotą sienos dalį, šviesiu `Lime` mūru – kitą garažų eilę.

| Medžiaga | Vieno UV kvadrato dydis | Kartojimas | Balta aukščio žemėlapyje |
|---|---|---|---|
| `T_Gate_*` | 3,072 × 2,304 m | Vienas motyvas, apriboti UV | 46 mm |
| `T_Brick_*` | 2,08 × 2,04 m | U ir V, 8 plytos × 24 eilės | 17 mm |
| `T_Garage_Trim` | 2,08 × 1,024 m | Tik U | 18 mm |

Visi PNG yra 2048 × 2048 taškų. `_BC` žymi sRGB spalvą. `_N` yra tangentinis „DirectX“ normalių žemėlapis. „Unreal“ aplinkoje palik žalią kanalą tokį, koks yra faile. `_ORM` tiesiniuose R, G, B kanaluose atitinkamai saugo aplinkos okliuziją, šiurkštumą ir metališkumą. `_H` yra tiesinis 16 bitų aukštis nuo nulio. Viršus atitinka V = 0. Tamsios pieštos siūlės priklauso spalvos sluoksniui. AO nekartok tiesioginėje šviesoje.

## Vartai ir furnitūra

- `Pine` ir `Slate` turi mažas įėjimo duris ir neturi numerių. Šiuos variantus galima kartoti dažniau.
- `Clay` (24), `Denim` (17), `Sage` (38), `Oxide` (52) turi trafaretinius numerius. Vienoje eilėje kiekvieną numerį naudok kartą. Pasikartojančiose eilėse trafaretus uždenk atskira dažų kauke.
- Jei vartai atsidaro, skirk kairiajai varčiai U 0,025–0,5, dešiniajai 0,5–0,975. Abiejų V 0,035–0,966. Išorinį rėmą palik vietoje. Prieš animuojant spyną perkelk ant atskiros geometrijos ir uždenk nupieštą spyną medžiagos kauke. Pateiktose tekstūrose spyna yra nupiešta.
- Ant statiško paviršiaus galima naudoti subtilų paralaksą. Jei varčios jau turi 3D standumo briaunas, nekelk geometrijos visu `_H` aukščiu dar kartą. Aukščio žemėlapio kontrastą rinkis pagal atstumą ir kameros kampą.

## Apdailos juostos

Kiekvienos juostos aukštis 0,256 m. Nuo viršaus kas ketvirtį eina stogo skarda, cinkuota nuolaja su kniedėmis, betoninė sąrama ir drėgnas cokolis. Vartok `V = (juostos_indeksas + mix(0.03, 0.97, vietinis_V)) / 4.0`, pradėdamas nuo 0. Nutolus ribok atlaso mip lygį iki 4 arba iškirpk reikalingą juostą prieš importą, kad nesusimaišytų gretimi atspalviai.
