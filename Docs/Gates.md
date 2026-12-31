# Šešeri plieniniai garažo vartai

[Peržiūroje](../Preview/Gates.jpg) parodyti visi šeši variantai ir jų spynos iš arti. [Vartų kataloge](../Textures/Gates) kiekvienam variantui skirti šeši 4096 × 4096 px PNG. Spalvos kompozicijos pagrindas – 1448 × 1086 px „ImageGen“ piešinys. 4K raiška papildomai sugeneruoti skardos grūdeliai, korozijos duobutės, nutekėjimai, furnitūros reljefas ir kaukės.

Vienas motyvas dengia **abi varčias su stakta**. Nominalus dydis 307,2 × 230,4 cm. Abiem ašimis rinkis `Clamp`, palik `Tile = 1`. Žaidimo garažų angos mažesnės. Prieš priskirdamas medžiagą perskaičiuok senąsias UV0 į vietines `GateUV` pagal [išmatuotus modelius](GarageUV.md). Visus šešis žemėlapius transformuok vienodai.

## Varčios ir spynos

U didėja dešinėn, V žemyn. Varčios susitinka ties U ≈ 0,500. Lentelėje pateiktos apytikslės **vietinės tekstūros koordinatės**. Kiekvienas išorinis vyris yra atitinkamos U ir V poros sankirtoje. Spynos taškas žymi kabančio korpuso centrą.

| Variantas | Kaip atpažinti | Vyrių U kairėje / dešinėje | Vyrių V viršuje / apačioje | Spynos U / V |
|---|---|---|---|---|
| `Pine` | Tamsiai žali, durelės dešinėje | 0.020 / 0.980 | 0.164 / 0.829 | 0.513 / 0.656 |
| `Denim` | Mėlyni, įspausti skydai ir grotelės | 0.022 / 0.979 | 0.169 / 0.785 | 0.525 / 0.599 |
| `Clay` | Raudonas emalis, numeris 24 | 0.022 / 0.979 | 0.148 / 0.818 | 0.516 / 0.616 |
| `Sage` | Alyvuogių spalvos, vertikalios briaunos, 38 | 0.022 / 0.979 | 0.165 / 0.821 | 0.527 / 0.608 |
| `Slate` | Pilki, aukštos durelės kairėje | 0.018 / 0.982 | 0.159 / 0.820 | 0.502 / 0.623 |
| `Oxide` | Rusvai oranžiniai, kryžminės atramos, 52 | 0.022 / 0.979 | 0.172 / 0.790 | 0.537 / 0.644 |

**Mažųjų durelių ribos.** `Pine` rėmas užima U 0.689–0.904 ir V 0.314–0.883, vyrių ašis ties U ≈ 0.894. `Slate` rėmas užima U 0.121–0.366 ir V 0.093–0.959, ašis ties U ≈ 0.144. Jei durelės atsidaro, jų ašį susiek su atitinkama didžiąja varčia. Išorinę staktą pritvirtink prie sienos.

## Medžiaga

Failų vardai prasideda `T_Gates_<variantas>_`. „Unreal“ medžiaga `/Game/ZiemosKiemai/Materials/M_ZK_Gates` naudoja keturis pirmuosius žemėlapius. Pradinis variantas yra `Pine`. Egzemplioriuje keisk visus keturis kartu.

| Galūnė | Kanalai |
|---|---|
| `BC` | Nepermatoma RGB bazinė spalva, sRGB |
| `N` | „DirectX“ tangentinė normalė, tiesiniai duomenys |
| `ORM` | R – vietinė okliuzija, G – šiurkštumas, B – metališkumas |
| `FX` | R – dažai, G – rūdys, B – furnitūra ir sutvirtinimai |
| `H` | Papildomas 16 bitų aukštis nuo 0 iki 64 mm |
| `Parts_FX` | Papildoma kaukė. R – stakta ir vyriai, G – užrakto juosta ir spyna, B – trafaretinis numeris |

Tik `BC` palik sRGB. `PaintTint`, `RustTint` ir `FittingsTint` keičia atitinkamų `FX` sričių spalvas. Pradinės reikšmės yra `Relief = 0.87`, `RustValue = 0.78`, `Rain = 0.12`, `WetValue = 0.74`, `WetRoughness = 0.21`. Sausam orui nustatyk `Rain = 0`.

Spynos jau pavaizduotos ant uždarytų vartų. Animacijai po jomis atkurk [dažytą skardą](Sheet.md) su 80 cm kartojimu ir atskirai pridėk [judančią furnitūrą](Fittings.md). `Parts_FX.g` padeda rasti taisomą sritį. Patikrink piešinio pakraščius bei šešėlius ir toje pačioje vietoje pakeisk normalę bei reljefą, kad atidarius neliktų antros spynos.
