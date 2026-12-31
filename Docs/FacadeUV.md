# Daugiabučio UV0 ir langų apsauga

„Project1995“ anime kvartalo namui rinkis vieną [Front](../Textures/Front) komplektą. `T_Front_Courtyard` ir `T_Front_Weathered` yra tos pačios UV0 schemos išorės variantai. Pradėk nuo vienos sekcijos kopijos. Langų stiklus, užuolaidas, atspindžius ir kambarių apšvietimą visą parą turi piešti esama žaidimo medžiaga.

## Patikrinti projekto ištekliai

Tikrinimo pagrindas yra [Project1995 versija 6993b473](https://github.com/kiprasmorkyte-debug/Project1995/tree/6993b473dde449ba8fff96eaad0380cb054f8e1c). Koordinatės išmatuotos pagal UE 5.9 eksportuoto LOD0 trikampius ir tekstūrų išdėstymą. Medžiagų ryšiai tikrinti pagal žemėlapio nuorodas ir išsaugotus medžiagų grafus. Galutinį kiekvieno komponento priskyrimą ir vaizdą žaidime patikrink pačiame projekte.

- Žemėlapis `/Game/Project1995/Maps/L_P95_KvartalasAnime` tiesiogiai nurodo `M_KA_Namas` ir `M_KA_NamasVienpusis` aplanke `/Game/Project1995/Art/Anime`. Išlaikyk abiejų variantų pusių atvaizdavimą. Panašiai pavadintas `MI_KA_Namas` turi kitą pirminę medžiagą `M_KA_Piestas`.
- Modeliai yra aplanke `/Game/Project1995/Art/Kvartalas/Meshes`. `SM_Namas_sekcija15` ir `SM_KV_Namas_iejimas` turi po vieną lizdą `M_Namas`, o `SM_KV_Namas_galas` turi lizdą `m`. Visų indeksas 0. Pačių modelių numatytoji medžiaga yra `WorldGridMaterial`. Patikrink scenoje priskirtą `Override Materials[0]`.
- Išsaugok originalų `Art/Anime/T_Namas` (4096 × 4096, BC7). Tolesnėms išorės modifikacijoms naudok atskiras medžiagų kopijas su bendra funkcija. Modelių, UV, interjerų, dienos ciklo ir originalių išteklių keisti nereikia.

## Kur patenka UV0

Kairysis viršutinis 4096 × 4096 atlaso kampas yra (0, 0). U auga dešinėn, V žemyn. Skaičiai lentelėje apytiksliai, pikseliais. Vietinės modelio koordinatės nurodytos centimetrais prieš scenos mastelio keitimą. Abi fasado sekcijos apima X nuo −750 iki 750, Y nuo −1200 iki 160 ir Z nuo 0 iki 1521,6.

| Paviršius | Vietinė padėtis | Atlaso X / Y |
|---|---|---|
| Priekis | Y = 0 | 442–3670 / 459–3672 |
| Įleisti langų paviršiai | Y = −13 | 639–3482 / 819–3284 |
| Įėjimo durys | Y = −10 | 1813–2260 / 3146–3672 |
| Balkonų skydai, abiejų pusių plokštumos | Y = 100 ir 105 | 1092–3012 / 1049–2864 ties skydais |
| Balkonų priekinės briaunos | Y = 110 | 1081–3028 / 683–2932 |
| Stogas | Z ≈ 1521,6 | 464–3632 / 415–437 |
| Galinė plokštuma | Y = −1200 | 1106→442 / 464–3672 |
| Atskiros galinės sienos plokštės | X = 753, Z = 62–1462 | 1758–2304 / 475–735,5 |
| Tos sienos cokolis | X = 753, Z = 0–62 | 458–1102 / 3502–3650 |
| Tos sienos viršutinė briauna | X = 760, Z = 1462–1506 | 492–1092 / 401–460 |

Tai bendros atskirų UV salų ribos. **Nenaudok šių stačiakampių kaip dažymo kaukių.** Priekyje daugumai langų ir parapetų galioja artinys `x ≈ 2056 + 2,152 × X`, `y ≈ 3673 − 2,152 × Z`. Tačiau už balkonų kai kurie durų paviršiai pakartotinai naudoja tik dalį stiklo piešinio. Visus penkis žemėlapius imk per tą patį `TextureCoordinate[0]`. Palik UV1 nepakeistą.

**Galinę plokštumą tikrink iš kiemo pusės ir apėjęs pastatą.** Jei ji matoma, pirmosios langų kolonos plotas bus ištemptas per visus 15 m ir apverstas horizontaliai. Patikrink, ar šio paviršiaus neuždengia kita sekcija. Pradiniame variante šioje plokštumoje išjunk naują sluoksnį. Ją atskirk pagal lokalią Y padėtį ir paviršiaus kryptį. Jei reikės taisyti atskirai, suderink visus tos plokštumos mėginius, įskaitant stiklą, kambarius ir normales. Vien naujų tekstūrų perstūmimas nesutaps su originalu.

**Aklina šoninė siena** `SM_KV_Namas_galas` turi tris stulpelius ir penkias eiles. Kiekvienas 400 × 280 cm laukas naudoja tą pačią nedidelę tinko sritį virš laiptinės langų. Gretimų laukų U kryptis skiriasi. Čia venk stambių pasikartojančių įtrūkių ir langų. Skirtingų dydžių dėmes galima paskirstyti per esamą pasaulinių koordinačių sluoksnį. Jei naudojamos [atskiros sienų tekstūros](Exterior.md), suderink siūles su šiais matmenimis.

## Kaip veikia langai

Esamas medžiagos mazgas `P95_Winter` kambarius išdėsto pagal originalią spalvą `T` ir UV0. Žemiau pateiktos ribos aprašo jo veikimą. Skaičius 859 yra grafo koordinačių mastelis. Importuojamų 4096 px tekstūrų dydžio dėl jo keisti nereikia.

| Skaičiavimas | Patikrinta reikšmė |
|---|---|
| Grafo koordinatės | `q = UV0 × 859` |
| Stulpelių ribos q.x | 102, 236, 366, 487, 628, 761 |
| Tos pačios ribos X pikseliais | 486,4 · 1125,3 · 1745,2 · 2322,2 · 2994,5 · 3628,7 |
| Eilė ir dalis nuo viršaus | `d = (q.y − 157) / 113.8`, `r = floor(d)`, `f = frac(d)` |
| Eilių ribos Y pikseliais | 748,6 · 1291,3 · 1833,9 · 2376,5 · 2919,2 · 3461,8 |
| Balkonai | Stulpeliai 1 ir 3, eilės 0–3. Numeruojama nuo nulio |
| Galimas apšviestas stiklas | Eilės 0–4, balkone f nuo 0,08 iki 0,46, kitur nuo 0,08 iki 0,72. Dar būtina sąlyga `T.b − T.r ≥ 0.05` tiesinėje spalvų erdvėje |

Išsaugok originalų stiklo signalą prieš šviesos įjungimo atranką. Net jei kambarys tamsus arba užtrauktos užuolaidos, apsauga turi galioti. Pats skirtumas tarp mėlyno ir raudono kanalų neapima viso stiklo. Todėl išorės kaukės suderintos su 110 atskirų matomų stiklo fragmentų, įskaitant orlaides, užuolaidas ir siauras juostas tarp turėklų. Kai kuriuose languose stiklas padalytas į kelis fragmentus. Abiejuose 4096 × 4096 PNG rinkiniuose patikrinti visi 1 154 591 šių sričių pikseliai. Visur `BC.A = 0` ir `FX.B = 255`. Po importo patikrink glaudinimo ir mažesnių raiškų poveikį kraštams.

Kambarių šaltinis yra `Art/Anime/WinterDetail/T_KA_ApartmentInteriors_2x2_C`. Pradinio failo dydis 1254 × 1254, tekstūros nustatymuose parinkta 1024 × 1024 raiška. Esama 2 × 2 schema naudoja šiltą virtuvę, vėsų televizoriaus apšvietimą, užuolaidas ir šiltą kambarį su lempa. Kiekvieno lango mėginys apsiriboja savo langeliu pagal `cell × 0.5 + 0.036 + pane × 0.428`. Palik esamas išvestines ir atranką pagal sekcijos pradžią, stulpelį ir eilę. Jie lemia stabilų kambario variantą ir šviesos įjungimą kintant paros laikui. Nenaudok naujo atlaso spalvų ar atsitiktinio skaičiaus kiekviename kadre kaip įvesties šiai šakai.

## Sluoksnio prijungimas

1. Vienam variantui importuok `T_Front_{Courtyard,Weathered}_{BC,N,ORM,H,FX}.png`. Visiems nustatyk `Clamp` abiem ašimis ir vienodas UV0 koordinates. `BC` spalvai įjunk sRGB, išsaugok tiesinį alfa kanalą. `N` yra „DirectX“ tangentinė normalė, žalio kanalo neapversk. `ORM`, 16 bitų `H` ir `FX` skaityk tiesiškai. R, G ir B žemėlapyje `ORM` atitinkamai reiškia aplinkos okliuziją, šiurkštumą ir metališkumą.
2. `BC.A` nurodo keičiamą išorę. Nulis palieka originalą, vienetas dengia nauju paviršiumi. `FX.R` išskiria nepermatomus langų rėmus ir palanges, `FX.G` žymi balkonų skydus, turėklus bei atramas, `FX.B` saugo stiklus. Sujunk apsaugą su esamu stiklo signalu `gl` prieš šviesos įjungimą. `ExteriorGain` yra siūlomas naujas parametro pavadinimas. Pradėk nuo 0, palyginimui kelk iki 1.

```text
Protect = saturate(max(gl, FX.b))
Weight  = saturate(ExteriorGain * BC.a) * (1 - Protect) * AllowedFaces
Frames  = Weight * FX.r
Balcony = Weight * FX.g
Plaster = Weight * (1 - saturate(max(FX.r, FX.g)))
```

3. `AllowedFaces` atskiria pasirinktą fasadą nuo stogo, nematomų ar netinkančių šoninių paviršių ir ištemptos nugaros. Svorį taikyk išorės spalvai, šiurkštumui, metališkumui, vietinei okliuzijai ir normalėms. Spalvą maišyk tiesinėje erdvėje. Esant nuliniam svoriui grąžink visus senus kanalus. `BC.A` nejunk prie visos medžiagos `Opacity Mask`. Langų geometrija turi išlikti vientisa. `H` iš pradžių palik išjungtą. Jei vėliau naudosi reljefą, prie stiklo ir UV salų kraštuose jo svoris turi būti nulis.
4. Prieš galutinį apšvietimą išorę maišyk su esama sienos spalva. Palik atskirą pradinės `T_Namas` spalvos atšaką stiklui bei ankstesnei tinko atrankai. Patikrink `P95_Atmosfera` sluoksnį ir jo `Br` šešėlį. `Art/Anime/WinterAtmosphere/T_KA_WA_Tinkas` veikia maždaug 3,1 m ir pasuktu 9,7 m masteliu, `T_KA_WA_Demes` deda nutekėjimus ir pažeidimus. Jei jie dvigubinasi, tik naujame tinke mažink jų stiprumą pagal `Plaster`. `T_KA_WA_Planas` ir `T_KA_WA_Sakos` valdo dienos šakų šešėlį maždaug 1,5–15 m aukščio ruože. Jį taikyk vieną kartą.
5. Palik esamus `MPC_Anime` ryšius su `Laikas`, `Atmosfera`, `Saule`, `Seselis` bei `SeselioJega`. Naujo paviršiaus okliuzija neturi tamsinti šviečiančių kambarių. `M_KA_Skalbiniai` ir `M_KA_V_Skalbiniai` yra atskiri ištekliai. Palik jų skaidrumo kaukę ir judėjimą nuo vėjo.

## Patikra prieš perkeliant į visą kvartalą

- Vienoje sekcijoje užfiksuok kamerą, laiką, orą ir ekspoziciją. Perjunk sluoksnį 0 → 1 dieną, prieblandoje ir naktį. Tame pačiame kadre turi išlikti tie patys apšviesti langai, užuolaidos, interjerai ir atspindžiai.
- Atskirame derinimo vaizde parodyk `Weight`. Kiekvieno lango vidus, užuolaidos, stiklas už turėklų ir ploni tarpai ties balkonų apačia turi būti juodi. Patikrink tiek priėjęs, tiek važiuodamas pro šalį. Jei mažesnėse tekstūros raiškose į stiklą patenka rėmų spalva, plečiama tik apsaugos kaukė.
- Apžiūrėk laiptinės stogelį, cokolį, skirtingai atsuktas sekcijas, galinę sieną ir stogą. Patikrink abu medžiagos variantus. Palik galimybę grąžinti pirminius medžiagų priskyrimus be jokio modelio ar žaidimo logikos pakeitimo.
