# Balkonų apdaila

[Peržiūroje](../Preview/Parapet.jpg) matyti penki skirtingi nepermatomi skydai, du kiauri turėklai, briaunos ir tvirtinimo detalės. Languotas fonas rodo skaidrumą. Šiais paviršiais galima atkurti penktame žaidimo kadre matomą skirtingų spalvų balkonų eilę ir palikti matomas už jų esančias duris, langus bei skalbinius.

## Tekstūrų duomenys

Abu atlasai yra 4096 × 4096 taškų. Visoms ašims įjunk `Clamp`. Kiekvienai sričiai priskirk atskirą vietinę 0–1 UV salą. Lentelėse nurodytos pikselių koordinatės nuo viršutinio kairiojo kampo. Dešinioji ir apatinė ribos žymi kitos srities pradžią. Imčių centrą skaičiuok taip.

```hlsl
float2 atlasUV = lerp(MinPx + 0.5, MaxPx - 0.5, saturate(localUV)) / 4096.0;
```

- `BC` yra sRGB bazinė spalva. `Painted` turi tris kanalus. `Edges` ketvirtąjį, tiesinį A kanalą, junk į `Opacity Mask` ir pradėk nuo 0,5 slenksčio.
- `N` yra tiesinė tangentų erdvės „DirectX“ normalė. `ORM` tiesiniuose R, G, B kanaluose yra vietinė okliuzija, šiurkštumas ir metališkumas.
- `H` yra tiesinis 16 bitų aukštis nuo 0 iki 96 mm. Normuotą aukštį daugink iš 9,6, kad gautum centimetrus.
- `FX` yra tiesinės kaukės. R nusako perdažomą plotą arba sveiko betono paviršių, G – koroziją, aptrupėjimus ir apnašas, B – atvirą metalą. Naują atspalvį taikyk per R, išlaikydamas šviesumą. Drėgmę maišyk atskirai pagal orą.

## Skydai

`Textures/Parapet/T_Parapet_Painted_*` sritys dengia po 300 × 81 cm. U visur apima 0–4096 taškų, V kryptimi tarp skydų yra 16 taškų apsauginės juostos. Natūraliam fasado ritmui vienoje laiptinėje kartok prigesintą žalią ir mėlyną, vieną kitą balkoną paryškink raudonu ar rusvu skydu.

| ID | Konstrukcija | Y pradžia | Y pabaiga |
|---|---|---:|---:|
| A | Du šalavijų žalumo skydai, vidurinė juosta | 16 | 816 |
| B | Keturios raudonos sekcijos su užlenktais kraštais | 832 | 1632 |
| C | Vertikaliai profiliuota žydra skarda | 1648 | 2448 |
| D | Siauros rusvos skardos su jungtimis | 2464 | 3264 |
| E | Mėlynos sekcijos su horizontaliai įspaustomis briaunomis | 3280 | 4080 |

## Atviri turėklai ir kraštai

`Textures/Parapet/T_Parapet_Edges_*` sritys turi skaidrią paraštę. Jos įtrauktos į matmenis.

| ID | Dalis | X nuo–iki | Y nuo–iki | Plotas, cm |
|---|---|---:|---:|---|
| F | Tamsūs statramsčiai ir porankis | 0–4096 | 0–1024 | 300 × 75 |
| G | Žalsvas turėklas su kryžminiu raštu | 0–4096 | 1024–2048 | 300 × 75 |
| H | Betoninės plokštės briauna ir apatinis griovelis | 0–4096 | 2048–2560 | 300 × 37,5 |
| I | Cinkuota skardos juosta | 0–4096 | 2560–3072 | 300 × 37,5 |
| J | Trikampis kronšteinas | 0–1024 | 3072–4096 | 75 × 75 |
| K | Statramsčio atrama | 1024–2048 | 3072–4096 | 75 × 75 |
| L | Vamzdžio lizdas | 2048–3072 | 3072–4096 | 75 × 75 |
| M | Trys skirtingos porankio jungtys | 3072–4096 | 3072–4096 | 75 × 75 |

Artimu planu modeliuok statramsčių ir porankių skerspjūvį. Atviriems balkonams F arba G priskirk tik turėklų plokštumai, palikdamas kiaurus tarpus. Skydai A–E tinka tik nepermatomai apatinei parapeto daliai. Pirmiausia patikrink `SM_KA_Turekl_iejimas` ir `SM_KA_Turekl_sekcija` medžiagų lizdus. Išlaikyk esamų kambarių apšvietimą ir langų UV. Jei toli nuo kameros susilieja atskiros juostos, prieš generuodamas mip lygius iškirpk kiekvieną rodomą sritį į atskirą tekstūrų masyvo sluoksnį.
