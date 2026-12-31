# Vieno rato pėdsakai

Kataloge `Textures/Tracks` yra 19 rinkinių po keturis 1024 × 2048 px žemėlapius. Papildomi trys `_FX` failai skirti šlapioms žymėms. Vienas rinkinys dengia **56 × 112 cm** ruožą su maždaug 22 cm pločio padangos atspaudu. Likęs plotis skirtas išstumtam gruntui ir purslams. Abiejų ratų atstumą lemia tikrieji kontaktai.

| Rinkinys | Paskirtis |
|---|---|
| `Snow_V`, `Snow_Block` | Suspaustas melsvas sniegas, lamelės ir išstumti pakraščiai |
| `Mud_V`, `Mud_Block` | Gili provėža, drėgnas dugnas, suversti molio gabalėliai |
| `Slush_V`, `Slush_Block` | Pliurzė su praskydusiu gruntu ir tirpstančio ledo lopais |
| `Drift_Snow`, `Drift_Mud` | Šonu slystančios padangos išstumta briauna ir išteptas raštas |
| `Transfer_Snow`, `Transfer_Asphalt` | Ant kitos dangos paliekamas V formos purvinas atspaudas |
| `Transfer_Snow_Block`, `Transfer_Asphalt_Block` | Toks pat purvo pernešimas su stačiakampiais protektoriaus blokais |
| `Transfer_Snow_Drift`, `Transfer_Asphalt_Drift` | Šoninis purvo tepimas slystant |
| `Wet_V`, `Wet_Block`, `Wet_Drift` | Vandens plėvelė ir šlapi padangų atspaudai išvažiavus iš balos |
| `Skid_Asphalt`, `Skid_Drift` | Gumos žymės stabdant ir slystant asfaltu |

## Žemėlapiai

- `_BC.png` turi sRGB spalvą ir tiesinį dengiamumą A kanale. A naudojamas visų kanalų dengimui. Išlaikyk alfa kanalą net jei medžiagos išvestis nepermatoma.
- `_N.png` yra tiesinis „DirectX“ tangentinių normalių žemėlapis. +U eina vaizdo dešinėn, +V žemyn. „OpenGL“ konvencijai vieną kartą apversk žalią kanalą.
- `_ORM.png` kanalai yra tiesiniai. R žymi vietinę aplinkos okliuziją, G šiurkštumą, B metališkumą. Gruntas, guma ir purvas turi nulinį metališkumą.
- `_H.png` yra tiesinis 16 bitų pilkumo žemėlapis. Aukštis centimetrais yra `(H - 0.5) * 12`, kai H yra 0–1. Neigiama reikšmė įspaudžia dangą, teigiama pakelia kraštus. Persidengiant ratams ribok gylį pagal sniego storį. Pėdsakų aukščių nesumuok be ribos.

`Wet_*` rinkiniuose `_FX` R yra ištisinė plėvelė, G atskiri lašai, B kryptinis nutekėjimas. Medžiagoje pirmiausia mažink dangos šiurkštumą, spalvą patamsink saikingai. Rato drėgmę ir likusį purvą saugok atskirai. Ant sauso asfalto pradinė drėgmė gali kristi kaip `exp(-distanceMetres / 5)`. Stovinčio vandens vietoje šlapio pėdsako papildomai neklok. Purvą nuplauk pagal panirimą, perduodamas jį į balos `T_Puddle_Silt` sluoksnį.

## Kaip kloti

1. U pririšk prie juostos kraštų nuo 0 iki 1 (`Clamp`). V kartok (`Wrap`) pagal [rato kampą ir bendrą periodą](Rubber.md). Nominali reikšmė 1,12 m. Riedant be praslydimo fazės pokytis lygus pasirašytam keliui, padalytam iš faktinio periodo. Interpoliuok nepertraukiamą V. Perėjimo 0,99 → 1,01 neišskaidyk į 0,99 → 0,01.
2. V formos ir blokinį protektorių rinkis pagal padangą. Išvažiuojant iš purvo laikyk tą pačią V fazę ant kitos dangos. Ties dangos riba padalyk segmentą.
3. Pirmiausia maišyk grunto ir provėžos žemėlapius. Ant suspausto sniego papildomai uždėk `Transfer_Snow*` pagal padangos užterštumą ir tekstūros A. Ant asfalto tepk `Transfer_Asphalt*`, o švariai padangai leisk palikti gumą tik esant praslydimui. Nusėdusio purvo aukštį pridėk virš įspausto paviršiaus.
4. Slydimo žemėlapiuose stipresnė briauna yra +U pusėje. Priešingai krypčiai imk `1 - U` ir invertuok **iškoduotą** normalės X. Apversk tik slydimo sluoksnį.
5. Artimam planui nukreipk aukštį į pakankamai tankų grunto tinklą arba vietinį deformacijos lauką. Vien projekcinė dėmė geometrijos nekeičia. Tolumoje užtenka spalvos, normalių bei šiurkštumo. Kelios persidengiančios kopijos neturi nevaldomai tamsinti grunto.
6. Rato purvo atsarga lemia tik naują atspaudą. Jau paliktą žymę laikyk pasaulio koordinatėse ir sendink pagal dangą bei orą.
