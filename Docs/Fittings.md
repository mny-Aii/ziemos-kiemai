# Garažo vartų furnitūra

[Apšviestoje peržiūroje](../Preview/Fittings.jpg) raidės A–W žymi 23 atskiras UV sritis. Jų kontūrai, iškilimai, oksidacija ir spalvos apskaičiuoti 4096 × 4096 taškų raiška. Peržiūroje matyti modeliuojamo apšvietimo atspindžiai. Raidės ir fonas skirti tik peržiūrai.

## Žemėlapiai

Visų failų kelias prasideda `Textures/Fittings/T_Fittings_Steel_`. U ir V kryptimis nustatyk `Clamp`. Visas lapas atitinka **1024 × 1024 mm**, tad 1 mm tenka keturi taškai. Žiūrint iš priekio U didėja dešinėn, V – žemyn.

| Failo pabaiga | Duomenys | Jungimas |
|---|---|---|
| `BC.png` | RGBA8, sRGB spalva, tiesinis A | Spalvą junk į `Base Color`, A į `Opacity Mask`. Pradinis kirpimo slenkstis 0,5. Importuodamas išsaugok alfa kanalą. |
| `N.png` | RGB8, tiesinis „DirectX“ | „Unreal“ rinkis `Normalmap`. Jei UV apverti rankiniu būdu, atitinkamai pataisyk iškoduotos normalės kryptį. |
| `ORM.png` | RGB8, tiesinis | R – vietinė okliuzija, G – šiurkštumas, B – metališkumas. |
| `H.png` | 16 bitų pilkumo, tiesinis | Juoda atitinka montavimo plokštumą, balta – 64 mm. Aukštis centimetrais yra `H * 6.4`. |
| `FX.png` | RGB8, tiesinis | R – likę dažai, G – korozija, B – atviras metalas. Tai atskiros medžiagos savybių kaukės. |

Dažydamas vyrius vartų spalva keisk tik R pažymėtą dalį. Išlaikyk esamą dažų šviesumą ir rūdžių dėmes. Veikiant drėgmei labiausiai blizgės B pažymėtos vietos, o G pažymėtos vietos išliks šiurkštesnės. Visus kanalus apribok `BC.a`. Už kontūro esanti pratęsta spalva padeda išvengti tamsaus apvado filtruojant tekstūrą.

## UV sričių lentelė

Matmenys apima skaidrią apsauginę paraštę. Lentelės koordinatės pateiktos dešimtainiu tašku, kad jas būtų galima perkelti į medžiagą. Kiekvienai sričiai `atlasUV = lerp(float2(U0,V0), float2(U1,V1), localUV)`. Laisvai besisukančioms dalims priskirk atskirus objektus, nors jie naudoja tą pačią medžiagą.

| ID | Detalė | Sritis, mm | U0 | V0 | U1 | V1 |
|---|---|---:|---:|---:|---:|---:|
| A | Ilgoji vyrio juosta, tvirtinama prie varčios | 384 × 256 | 0 | 0 | 0.375 | 0.25 |
| B | Nejudanti vyrio plokštė su kaiščiu | 256 × 256 | 0.375 | 0 | 0.625 | 0.25 |
| C | Šešių angų ventiliacijos grotelės | 384 × 256 | 0.625 | 0 | 1 | 0.25 |
| D | Atlenkiama užrakto juosta | 384 × 128 | 0 | 0.25 | 0.375 | 0.375 |
| E | Spynos kilpa su atramine plokšte | 256 × 128 | 0 | 0.375 | 0.25 | 0.5 |
| F | Juostos sukimosi atrama | 128 × 128 | 0.25 | 0.375 | 0.375 | 0.5 |
| G | Vertikali rumbuota rankena | 128 × 256 | 0.375 | 0.25 | 0.5 | 0.5 |
| H | Cilindrinės spynos apkaustas | 128 × 256 | 0.5 | 0.25 | 0.625 | 0.5 |
| I | Šviesaus plieno lankelis | 128 × 128 | 0.625 | 0.25 | 0.75 | 0.375 |
| J | Žalvarinės spynos korpusas | 128 × 128 | 0.625 | 0.375 | 0.75 | 0.5 |
| K | Tamsaus plieno lankelis | 128 × 128 | 0.75 | 0.25 | 0.875 | 0.375 |
| L | Mėlynos spynos korpusas | 128 × 128 | 0.75 | 0.375 | 0.875 | 0.5 |
| M | Vertikalus skląstis su rankenėle | 128 × 256 | 0.875 | 0.25 | 1 | 0.5 |
| N | Emaliuota numerio 17 lentelė | 384 × 256 | 0 | 0.5 | 0.375 | 0.75 |
| O | Apvalios grotelės | 256 × 256 | 0.375 | 0.5 | 0.625 | 0.75 |
| P | Kampinis sutvirtinimas | 384 × 256 | 0.625 | 0.5 | 1 | 0.75 |
| Q | Horizontali traukimo rankena | 384 × 128 | 0 | 0.75 | 0.375 | 0.875 |
| R | Tvirtinimo juosta su išpjova | 384 × 128 | 0 | 0.875 | 0.375 | 1 |
| S | Šešiabriaunė veržlė su poveržle | 128 × 128 | 0.375 | 0.75 | 0.5 | 0.875 |
| T | Apvali kniedės galvutė | 128 × 128 | 0.5 | 0.75 | 0.625 | 0.875 |
| U | Sraigtas su tiesia įpjova | 128 × 128 | 0.375 | 0.875 | 0.5 | 1 |
| V | Varžtas su vidiniu šešiakampiu | 128 × 128 | 0.5 | 0.875 | 0.625 | 1 |
| W | Horizontalus skląstis | 384 × 256 | 0.625 | 0.75 | 1 | 1 |

## Judančių vartų surinkimas

Toliau visos koordinatės vietinės. Milimetrus skaičiuok nuo pasirinktos UV srities viršutinio kairiojo kampo. „Unreal“ geometrijai matmenis padalyk iš 10.

1. Pirmiausia paruošk švarią vartų medžiagą. Jei pirminiame piešinyje jau yra spyna ar vyris, tą vietą užpildyk gretimų dažytų lakštų medžiaga. Patikrink ir jų normalę bei aukštį. Kitaip atidarius liks antra, nejudanti spyna.
2. **Vyris A + B.** B pritvirtink prie staktos, A – prie varčios. Sutapatink A tašką (43, 128) su B tašku (213, 128). Vartų sukimosi ašis eina vertikaliai per kaištį, apytikriai 19 mm prieš montavimo plokštumą. Vidurinė įvorė uždengia kaištį. Abi to paties šono įvores išrikiuok ant vienos ašies.
3. **Užraktas D + E + F.** D tašką (57, 64) sutapatink su F centru (64, 64). D išpjovos centras (311, 64) turi sutapti su E centru (128, 64). Tarp atramų palik 254 mm. Sukdamas juostą apie F atlaisvink E kilpą prieš atidarydamas vartus.
4. **Spyna I + J arba K + L.** Lankelio ir korpuso vidurio linija yra X = 64 mm. Korpuso srities pradžią nuleisk 80 mm žemiau lankelio srities pradžios. Uždarytas lankelis įeis į korpusą 11 mm. Atrakinimo animacijoje pakelk lankelį maždaug 17 mm ir pasuk apie kairę kojelę, kurios centras X = 33 mm. Atkabintą spyną perkelk prieš judindamas juostą.
5. Artimu planu modeliuok realų rankenų skerspjūvį, spynos lankelio vidinę pusę ir vyrių įvores. Vienpusis aukščio laukas neaprašo po rankena esančios ertmės. M ir W vaizduoja vientisus uždarytus skląsčius. Judančiai sklendei jų strypus išskirk į atskirą geometriją. Ant išmodeliuotų dalių naudok susilpnintą normalę, kad nesidubliuotų pagrindinis tūris.

Pasitraukus nuo vartų, smulkias detales galima rodyti ant pagal siluetą apkirptų plokštumų. Smarkiai sumažinus atlasą, gretimų sričių spalvos gali susimaišyti. Tolimiausiam detalumo lygiui tinka vientisas vartų paviršius su jau pritvirtintais apkaustais.
