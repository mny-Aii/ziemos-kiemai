# Stilizuoti lašai ir dėmės prie laiptinės

[06_Laiptine](../Concepts/06_Laiptine.png) kadre pagrindinis akcentas yra veikėjų judesys. Keli tamsiai raudoni lašai matomi trumpai. Išlaikyk ploną kontūrą, santūrų vyno raudonumo atspalvį ir vos vieną šviesų kraštą. Dėmių nepadaryk šviesos šaltiniu. Ant šlapio betono ir šaltame sniege jos turi skirtingai atspindėti aplinką.

[Peržiūroje](../Preview/Blood.jpg) viršuje parodyta 16 paviršiaus dėmių, apačioje – penkios judesio sekos ir du pavienių formų atlasai. [Judesio potėpiai, dulkės ir garai](Action.md) yra atskiras rinkinys.

## Esamas įvykis ir medžiagos

[Projekto versijoje 6993b473](https://github.com/kiprasmorkyte-debug/Project1995/tree/6993b473dde449ba8fff96eaad0380cb054f8e1c/Content/Project1995) patikrintos „Unreal“ failų nuorodos ir simboliai. Žemiau keliai prasideda nuo `/Game/Project1995/`. Failo nuoroda nepatvirtina, kuris įvykis vykdomas konkrečiame lygyje.

| Išteklius | Ką patikrinti redaktoriuje |
|---|---|
| `Blueprints/World/BP_KA_Smugis` | Matomi `Paleisti`, `Paisyk`, `Kraujas`, `Blokas`, `Dydis`, `Seed`, `Dmi`, `Kortele`, `CreateDynamicMaterialInstance`, `SetScalarParameterValue` ir `SetLifeSpan`. Patikrink jau perduodamas reikšmes ir efekto gyvavimo laiką. |
| `Art/Anime/M_KA_Blyksnis` | `BP_KA_Smugis` turi nuorodas į šią medžiagą bei `/Engine/BasicShapes/Plane`. Medžiagos tipas yra `Surface / Masked / Unlit`, yra `Blokas`, `Kraujas` ir `Seed`. Trumpą blyksnį laikyk atskirai nuo ant paviršiaus liekančios dėmės. |
| `Blueprints/Player/BP_P95Player_KA` | Yra `Kliudo`, `KfZala`, `Smugisi` ir nuoroda į `BP_KA_Smugis`. |
| `Blueprints/World/BP_KA_Priesas` | Yra `Gauna`, `PorosSmugis`, `Smugisi`, `Svyti` ir nuorodos į `BP_KA_Smugis` bei `M_KA_Raudona`. Pastaroji yra atskira permatoma, neapšviesta medžiaga. |

**Vienam patvirtintam įvykiui skirk vieną vaizdo efektą.** Jei tas pats kontaktas matomas abiejuose veikėjų failuose, rinkis jau aktyvų efekto šaltinį. Kai kontakto nėra, raudonų lašų nerodyk. Kai esamas įvykis žymi bloką, palik „Action“ potėpį, dulkes arba trumpą blyksnį. Raudoną sluoksnį rodyk tik gavęs aiškų esamos sistemos patvirtinimą, kad šiam įvykiui jis numatytas.

Apsiribok medžiagų ir vaizdo efektų variantais. Išlaikyk „Blueprint“ grafus, kodą, žaidimo taisykles, animacijų laiką, kamerą, garsą ir laiko mastelį. Jei nėra patvirtinto kontakto duomenų ar tinkamo paviršiaus įvykio, papildomą variantą peržiūrėk atskiroje efektų peržiūroje. Failų analizė nepatvirtino jau veikiančios ilgalaikių dėmių sistemos.

## Paviršiaus žemėlapiai

`Textures/Blood/T_Blood_<vardas>_<kanalai>.png` turi 16 rinkinių po penkis 1024 × 1024 px failus. Vienas visas plotas atitinka **20 × 20 cm**. Abiem ašims naudok `Clamp`. Tas pačias vietines UV koordinates perduok visiems penkiems žemėlapiams.

| Vardai | Kur naudoti |
|---|---|
| `Speck`, `Scatter`, `Arc` | Nedidelė žymė, keli atskiri lašai arba jų lankas |
| `Radial`, `Splash` | Platesnė apvali arba kryptinė dėmė. Naudok saikingai |
| `Skim`, `Dash`, `Rub`, `Cloth` | Plonas, trumpas, lenktas arba audinio faktūros potėpis |
| `WallPin`, `WallThin`, `WallRun` | Pavienės, plonos arba kelios siena nubėgančios srovelės |
| `SnowDot`, `SnowFan`, `Slush`, `Wash` | Žymės ant sniego, pliurzėje ir vandens praskalauta dėmė |

- **BC** saugo sRGB spalvą ir tiesinį dengiamumą A. Juo ribok ir kitų kanalų įtaką paviršiui.
- **N** yra tiesinė „DirectX“ tangentinė normalė. „OpenGL“ konvencijai vieną kartą apversk žalią kanalą.
- **ORM** yra tiesiniai aplinkos okliuzijos, šiurkštumo ir metališkumo kanalai. R žymi okliuziją, G šiurkštumą, B metališkumą.
- **H** yra 16 bitų aukštis nuo nulio. Juoda sutampa su paviršiumi, balta reiškia 0,94 mm. Smulkioms žymėms pakanka normalės.
- **FX** yra tiesinės kaukės. R išskiria kraštą, G drėgmę, B nurodo vietos pasirodymo laiką. Kai normalizuotas efekto amžius pasiekia B reikšmę, švelniai atverk tą vietą pagal BC alfa kanalą. Ant sienos +V orientuok žemyn pagal gravitaciją. Potėpiai ryškėja iš kairės į dešinę, daugelis lašų nuo centro į išorę.

Scenoje `L_P95_KvartalasAnime` sienų medžiagos `MI_KA_V_LaiptineApacia` bei `MI_KA_V_LaiptineVirsus` nurodo `M_KA_V_Plokste` ir `T_B_Laiptine`. `MI_KA_V_Betonas` nurodo `M_KA_V_Spalva`, o `MI_KA_V_Plyteles` nurodo `M_KA_V_Plokste` bei `T_B_Plyteles`. Jų pagrindinėse medžiagose yra `MDR_ColorNormalRoughness`. Patikrink konkretaus komponento `Receives Decals` ir DBuffer atvaizdavimą. Dėmė turi likti tik ant paliesto paviršiaus. Siaurink projekcijos gylį, kad žymė nepersimestų ant turėklų ar gretimos pakopos.

## Lašai ore ir atlasai

Artimam planui naudok uždarus `Meshes/Drop_01.obj`, `Drop_02.obj`, `Drop_03.obj` arba `Drop_04.obj` tinklus su atskira tamsiai raudona medžiaga. Išsaugok vandeniui skirtą originalią medžiagą. Kelių smulkių apšviestų tūrių pakanka. Didesniame nuotolyje rinkis trumpą atlaso seką. To paties lašo nedubliuok abiem būdais.

Visi septyni `Textures/Flecks/T_Flecks_<vardas>_FX.png` failai yra 2048 × 2048 px. Tinklelis 4 × 4, vienas langelis 512 × 512 px. Išjunk sRGB, naudok `Masks` ir `Clamp`. Skaičiuok nuo viršutinio kairiojo langelio, eilėmis iš kairės į dešinę.

- `Glance`, `Fine`, `BeadArc`, `Fall` ir `Flick` yra vienkartinės 16 kadrų sekos. Pirmas ir paskutinis kadrai tušti. Tarp gretimų kadrų maišyk reikšmes pagal [Action.md](Action.md) aprašytą UV skaičiavimą.
- `Beads` ir `Spots` turi po 16 savarankiškų formų. Vieną langelį pasirink atsiradimo metu ir išlaikyk visą efekto laiką.
- R yra dengiamumas, G yra tankis, jau padaugintas iš R, B yra blyksnis, jau padaugintas iš R. Taikant įprastą alfa maišymą tankiui ir blyksniui atkurti dalyk G ir B iš `max(R, 0.001)`. Galutinį dengiamumą taikyk tik kartą.

Patikrink tą pačią sceną be kontakto, blokuojant ir esant patvirtintam efektui. Palygink įprastą kamerą ir artimą planą. Neturi likti stačiakampių kraštų, dvigubų blyksnių, pakibusių lašų ar ant kelių paviršių persimetusių dėmių.
