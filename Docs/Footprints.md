# Pėdsakai sniege, purve ir išlipus iš balos

[Peržiūroje](../Preview/Footprints.jpg) matyti du skirtingi padai, po šešias dangų ir pernešimo būsenas kiekvienai pėdai. Kataloge `Textures/Footprints` yra 24 rinkiniai, iš viso 96 PNG failai. Kiekvienas atspaudas yra atskiras, jo kraštai skaidrūs.

## Failų parinkimas

Pavadinimo pavyzdys yra `Boot_L_Snow_BC.png`. Pirmoji dalis nusako batą, antroji – pėdą, trečioji – dangą arba ant pado likusią medžiagą, paskutinė – žemėlapį.

- `Boot` žymi žieminį batą su stambiais protektoriaus blokais. Pado ilgis apie 30 cm.
- `Runner` žymi sportbatį su išskaidytu kulnu ir žiediniu raštu po priekine pėdos dalimi. Pado ilgis apie 28 cm.
- `L` žymi kairę, `R` dešinę pėdą. Grunto trupiniai ir išteptos vietos abiem pusėms sugeneruoti atskirai.

| Būsena | Kada kloti | Ką parodo |
|---|---|---|
| `Snow` | Žingsnis sniege | Suspaustą sniegą, gilesnį kulną, įspaustas lameles ir iškeltą briauną |
| `Mud` | Žingsnis purve | Drėgnas įdubas ir išstumtą molį |
| `Slush` | Žingsnis pliurzėje | Šlapią, minkštesnių kraštų įspaudą |
| `TransferSnow` | Purvinas padas ant sniego | Purvo lopus virš jau įspausto sniego |
| `TransferAsphalt` | Purvinas padas ant asfalto | Atskirai nutrūkstančias tamsaus purvo žymes |
| `Wet` | Žingsnis ant kietos dangos išlipus iš balos | Vandens plėvelę ir smulkius lašelius |

## Mastelis ir kanalai

Vienam žingsniui projektuok **20 × 40 cm** stačiakampį, 512 × 1024 px. Pirštai nukreipti į paveikslo viršų, t. y. −V kryptimi. Abu adresavimo būdai yra „Clamp“. Atspaudo centrą derink prie pado vidurio. Jei kontaktą gauni ties kulnu, centrą pastumk apie 10 cm link pirštų. Priglausk prie grunto normalės ir orientuok pagal konkrečios pėdos kryptį.

| Priesaga | Naudojimas |
|---|---|
| `_BC` | RGB yra sRGB spalva, A yra tiesinis dengiamumas visiems sluoksniams |
| `_N` | Tiesinė „DirectX“ tangentinė normalė. „OpenGL“ sistemai vieną kartą apversk žalią kanalą |
| `_ORM` | Tiesiniai kanalai. R yra aplinkos okliuzija, G šiurkštumas, B metališkumas |
| `_H` | 16 bitų tiesinis pilkumo žemėlapis. Kai mėginys yra 0–1, aukštis centimetrais yra `(H - 0.5) * 8` |

Neigiamas aukštis spaudžia gruntą, teigiamas kelia briauną arba palieka nuosėdą. Matomam silueto pokyčiui artimame plane reikia grunto deformacijos. Jei naudojama tik projekcinė dėmė, gylį perteikia normalė ir okliuzija. Ant asfalto grunto neįspausk.

## Žingsnio seka

1. Kiekvienai pėdai atskirai laikyk purvo ir vandens atsargas nuo 0 iki 1. Kontaktą nustatyk pagal kulno nusileidimą arba animacijos įvykį. Vienas atramos etapas turi sukurti vieną atspaudą. Pakibusi pėda jo nepalieka.
2. Sniege, purve ar pliurzėje pirmiausia įrašyk atitinkamą grunto žemėlapį. Su ankstesniais įspaudais derink pagal gylį ir ribok jį iki minkšto sluoksnio storio. Jei reikia svorio perkėlimo, atverk tą patį atspaudą nuo kulno pirštų link.
3. Po purvo sniege dėk `TransferSnow` virš `Snow`, ant asfalto dėk `TransferAsphalt`. Dengiamumą daugink iš tos pėdos purvo atsargos. Pradinis derinimo pasiūlymas yra po kiekvieno švaraus žingsnio dauginti likutį iš 0,55.
4. Bala papildo vandens atsargą ir nuplauna dalį purvo. Išlipus ant asfalto, šlapią žymę kurk pagal `Wet` alfa ir šiurkštumą. Palik vietinį asfalto grūdėtumą. Galima derinti nuo 0,65 vandens likučio po kiekvieno tos pėdos žingsnio. Džiūstant grąžink pradinį dangos šiurkštumą ir spalvą.
5. Paliktų pėdsakų vietas saugok pasaulio koordinatėse. Atsargų pokytis reguliuoja tik naujus pėdsakus. Esamų žymių trukmę lemia paviršius, krituliai ir džiūvimas.
