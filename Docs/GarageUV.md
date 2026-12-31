# Garažų vartų ir stogų UV0

Prieš keičiant medžiagą patikrink komponento `Static Mesh` ir `Override Materials`. Žemėlapyje `/Game/Project1995/Maps/L_P95_KvartalasAnime` yra nuorodų ir į šešių garažų eiles, ir į atskirą garažą. Šie modeliai naudoja skirtingus atlasus. Lentelės pagrįstos [„Project1995“ versijos 6993b473](https://github.com/kiprasmorkyte-debug/Project1995/tree/6993b473dde449ba8fff96eaad0380cb054f8e1c) išteklių nuorodomis ir UE 5.9 eksportuoto LOD0 trikampiais. Koordinatės nurodytos vietinėje modelio erdvėje centimetrais, prieš keičiant mastelį. UV0 reikšmės suapvalintos. UV1 palik nepakeistą.

## Šešių garažų eilės

`/Game/Project1995/Art/Kvartalas/Meshes/SM_Garazai_6A` ir `SM_Garazai_6B` turi po tris medžiagų lizdus. Patys modeliai nurodo `WorldGridMaterial`. Scenoje patikrink konkretaus komponento medžiagas. Lentelėje pateikti esami atitinkami ištekliai iš `Art/Kvartalas/Materials` ir `Art/Kvartalas/Textures`.

| Indeksas | Lizdas | Medžiagos egzempliorius | Pradinė tekstūra |
|---|---|---|---|
| 0 | `M_Garazai_front` | `MI_KV_Garazai_front` | `T_Garazai_front_k3`, 3120 × 820 |
| 1 | `M_Garazai_side` | `MI_KV_Garazai_side` | `T_Garazai_side`, 2048 × 900 |
| 2 | `M_Garazai_roof` | `MI_KV_Garazai_roof` | `T_Garazai_roof`, 1536 × 1536 |

Visi trys egzemplioriai remiasi `M_KV_Env`. Išsaugok esamą atspalvį, šiurkštumą, atspindžio nustatymus ir `MPC_P95_World` ryšius. Pirmą bandymą daryk medžiagos kopijoje. Kiekvienus vartus dengia du trikampiai. Atskiro medžiagos lizdo vienoms vartų varčioms čia nėra.

### Penkios vartų sritys dvylikai angų

Abiejų eilių vietinė X ašis eina nuo −900 iki +900. Numeruok nuo mažiausio X. Vartų plokštuma yra ties Y = −16, mūras ties Y = 0. Vartų apačia yra Z = 0. Visoms angoms U didėja kartu su X, V didėja žemyn. Lentelės raidės žymi senojo atlaso sritis. Naują [vartų variantą](Gates.md) kiekvienai sričiai galima parinkti atskirai.

| Sritis | Plotis × aukštis cm | U min | U max | V viršuje | V apačioje |
|---|---|---|---|---|---|
| A | 240 × 206,990 | 0.029007 | 0.188965 | 0.212891 | 0.992188 |
| B | 237 × 192,854 | 0.224487 | 0.382568 | 0.266113 | 0.992188 |
| C | 240 × 192,854 | 0.419922 | 0.580078 | 0.266113 | 0.992188 |
| D | 240 × 192,854 | 0.617188 | 0.776855 | 0.266113 | 0.992188 |
| E | 237 × 192,854 | 0.813477 | 0.971680 | 0.266113 | 0.992188 |

| Vartai | X centras cm | 6A sritis | 6B sritis |
|---|---|---|---|
| 1 | −750 | A | D |
| 2 | −450 | B | C |
| 3 | −150 | C | E |
| 4 | 150 | D | A |
| 5 | 450 | E | B |
| 6 | 750 | B | C |

Pavyzdžiui, aukštesniuosius vartus rasi pirmoje 6A angoje ir ketvirtoje 6B angoje. Jei 6A antriems ir šeštiems vartams reikia skirtingų spalvų, vien UV0 nepakanka. Abi angos rodo tą pačią B sritį. Pasirinkimą papildyk vietinės X koordinatės apskaičiuotu numeriu.

```text
BayIndex = clamp(floor((LocalX + 900) / 300), 0, 5)
GateUV   = (UV0 - float2(Umin,Vtop)) / float2(Umax-Umin,Vbottom-Vtop)
```

1. Indeksas formulėje prasideda nuo nulio. Reikšmes paimk iš pasirinkto modelio lentelės. Prieš ribodamas UV patikrink, ar abi `GateUV` koordinatės patenka tarp 0 ir 1. Kaukę papildomai ribok priekiniu paviršiumi ties `abs(LocalY + 16) < 0.5` ir į priekį nukreipta geometrine normale. Taip apsaugosi angokraščius, sąramą, mūrą ir skardos kraštą.
2. [Visą vartų komplektą](../Textures/Gates) imk pagal `GateUV` su `Clamp` abiem ašimis. Visiems kanalams naudok vienodą transformaciją. Išorėje grąžink pirminį rezultatą. Vien pakeitus visą lizdo 0 spalvos tekstūrą, vartai uždengtų ir mūrą.
3. Jei naujame piešinyje jau matoma spyna, vyriai ir rankenos, jų nedubliuok. Atskiriems modeliuotiems vartams galima rinktis [skardą](Sheet.md) su 80 cm kartojimu ir atskiras [furnitūros](Fittings.md) dalis. Pagal tikrą plotį bei aukštį skardos koordinates duoda `GateUV × float2(WidthCm,HeightCm) / 80`. Furnitūrą derink tikru centimetro masteliu, kad keičiant angos proporcijas apvali spyna išliktų apvali.

### Stogo viršus

Abiejuose modeliuose viršus sudarytas iš 12 trikampių, po du kiekvienam 300 × 616 cm laukui. Jo vietinės ribos yra X nuo −900 iki 900, Y nuo −600 iki 16 ir Z ≈ 260. UV0 kiekviename lauke naudoja **U nuo 0.090027 iki 0.839844 ir V nuo 0.099976 iki 0.919922**. V didėja kartu su Y. Pirmame, trečiame ir penktame lauke didėjant X, U mažėja. Kituose trijuose laukuose U didėja.

- Tikrinant senojo atlaso užpildymą, vieno lauko koordinatės yra `(UV0 - float2(0.090027,0.099976)) / float2(0.749817,0.819946)`. Palikus šią projekciją gretimi lopai bus veidrodiniai.
- Vientisai [bituminei dangai](Roof.md) abiem ašimis naudok `Wrap` ir `RoofUV = (LocalXY + float2(900,600)) / 360`, kai objekto mastelis yra 1. Taip 18 m ilgio stoge telpa penki 3,60 m pakartojimai, o 6,16 m gylyje maždaug 1,71. Jei komponentas ištemptas, atstumus apskaičiuok faktiniais centimetrais. Visų šešių laukų pradžia turi būti bendra.
- Iškoduotą normalę suderink su pasirinktos projekcijos U ir V kryptimis. Jei naudoji vietinę XY projekciją ir senojo UV0 tangentų pagrindą, patikrink apverstus laukus. Patikimiau normalę iš naujos projekcijos pagrindo perkelti į pasaulio erdvę ir tada į medžiagos tangentų erdvę. Išvengsi kas antrame lauke apsiverčiančios užlaidos.
- Dangą ribok viršun nukreiptais paviršiais ties stogo aukščiu. Priekinė vertikali skarda yra ties Y = 16, Z ≈ 238–261. Jos apdailą rinkis pagal [krašto skardos aprašą](Coping.md). `M_KV_StogoSnV` ir `MI_KV_StogoSn` yra atskiros sniego medžiagos. Prieš įjungiant antrą sniego sluoksnį patikrink scenoje esančią dangą.

## Pavienis anime garažas

`/Game/Project1995/Art/Etalonas/SM_Garazas_anime` apima maždaug 340 × 439 × 260 cm. Modelis turi vieną lizdą 0, `tripo_material_dbcb24d2-7b35-43df-86b0-189eac5ad58f`. Visi keturi `Art/Anime/MI_KA_Garazas_a` … `MI_KA_Garazas_d` variantai remiasi `M_KA_Piestas` ir `Art/Etalonas/T_Garazas_anime` (4096 × 4096, BC7).

Šio modelio priekio ir stogo trikampiai paskirstyti per daug UV salų. **6A ir 6B lentelės šiam modeliui netinka.** Redaktoriuje iš priekio pažymėk vartų trikampius, patikrink šoninį vaizdą ir išmatuok angos ribas. Atskiroje kopijoje naudok veidų kaukę ir vietinę projekciją pagal išmatuotus kraštus. Stogui taip pat atskirk viršutinius trikampius pagal aukštį ir geometrinę normalę. Vieno patikimo UV stačiakampio pavienio garažo vartams nepatvirtinta.

Prieš taikydamas visam kiemui parodyk kiekvieną vartų kaukę skirtinga spalva. Patikrink visas dvylika angų, jų viršutinius kampus, stogo sandūras ir atskirą anime modelį. Palygink vaizdą iš arti ir pravažiuodamas pro šalį. Vartų nišose turi likti matomas mūras, o stogo kraštai turi išlaikyti skardos profilį. Žaidimo logikos, kolizijų ir pirminių išteklių nekeisk.
