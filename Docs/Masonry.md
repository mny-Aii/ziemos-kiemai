# Kartojamas 4K garažų mūras

[Apšvietimo bandyme](../Preview/Masonry.jpg) kairėje matyti šviesus mūras, dešinėje – senesnė siena. Apačioje pateiktos 58 × 24 cm iškarpos. Vaizde šoninė šviesa apskaičiuota iš pateiktų spalvų, normalių, aukščio ir šiurkštumo žemėlapių. Bazinėje spalvoje nėra saulės šešėlių, todėl apšvietimas gali keistis kartu su paros laiku.

- **Baltic** dera prie šiltų [garažų kiemo](../Concepts/01_Kiemas.png) sienų. Šviesiai rausvo molio plytos turi smulkių porų, kalkių apnašų, šiek tiek nutrupėjusius kraštus ir įdubusias pilkai rusvo skiedinio siūles.
- **Reclaimed** tinka galinei sienai ir remontuotoms atkarpoms. Tarp tamsiau išdegtų plytų įmūrytos pusplytės. Matyti naujesnio skiedinio lopai, smulkūs įtrūkimai, išdaužos ir po atodrėkio likę nešvarumai.

## Mastelis ir išdėstymas

Abiem ašimis įjunk `Wrap`. Vienas UV kvadratas dengia **208 × 204 cm**. Jame telpa aštuoni 26 cm pločio plytų moduliai ir 24 eilės po 8,5 cm. Žingsnis toks pat kaip `T_Brick_Apricot` rinkinyje. Nauji 4096 × 4096 px failai sukurti iš atskirų molio, skiedinio ir nusidėvėjimo laukų. Vienam milimetrui tenka maždaug du taškai.

Pradėk nuo vientiso sienos paviršiaus. `U` auga išilgai sienos, `V` – žemyn. Jei `s` yra atstumas palei sieną centimetrais, o `z` – aukštis centimetrais, naudok `float2(s / 208.0, -z / 204.0)`. Visiems penkiems žemėlapiams perduok tas pačias koordinates.

Kad pirmoji gulsčia siūlė sutaptų su ankstesnio `Apricot` rinkinio pradžia, iš UV atimk `float2(139, 69) / 4096.0`. Šis poslinkis suderina nominalų plytų tinklelį. Kiekviena siena turi savų nelygumų. Rinkinius junk ties garažo kampu, vertikalia siūle ar lietvamzdžiu. Pereinant tarp skirtingų mūro raštų per visą plokštumą gali pasirodyti dvigubos siūlės.

## Failai ir kanalai

Abiejų rinkinių vardai prasideda `Textures/Masonry/T_Masonry_Baltic_` arba `Textures/Masonry/T_Masonry_Reclaimed_`.

| Galūnė | Duomenys | Naudojimas |
|---|---|---|
| `BC.png` | RGB8, sRGB | Bazinė molio, skiedinio ir apnašų spalva |
| `N.png` | RGB8, tiesinis „DirectX“ | „Unreal“ tangentinis normalės vektorius. |
| `ORM.png` | RGB8, tiesinis | R – vietinė okliuzija, G – šiurkštumas, B – metališkumas. Visas mūras yra dielektrikas. |
| `H.png` | 16 bitų pilkumo, tiesinis | Juoda atitinka 0 mm, balta 20 mm. Aukštis centimetrais yra `2.0 * H`. |
| `FX.png` | RGB8, tiesinis | R – skiedinys, G – vandens įgeriamumas, B – susikaupusios mineralinės apnašos ir nešvarumai. |

## Drėgmė ir apšvietimas

Įgeriamumą daugink iš dabartinio lietaus, atodrėkio arba nuo ratų atlekiančio vandens kiekio. Dinaminį purvą laikyk atskiroje pasaulio koordinačių kaukėje. Po atodrėkio pirmiausia drėksta siūlės ir poros. Šis pradinio derinimo fragmentas naudoja tiesinę spalvą. `Water` ir `MudCoverage` yra žaidimo tiekiamos vietinės 0–1 reikšmės.

```hlsl
float wet = saturate(Water * (0.32 + FX.g) * (1.0 + 0.14 * FX.r));
float3 base = BC * lerp(1.0, 0.70, wet);
float roughness = lerp(ORM.g, 0.36, wet);
float mud = saturate(MudCoverage * (0.84 + 0.16 * FX.b));
base = lerp(base, MudTint, mud);
roughness = lerp(roughness, MudRoughness, mud);
```

Stambų langų, medžių ir stogo krašto šešėlį skaičiuok scenoje. `ORM.r` naudok tik vietinei okliuzijai. Akcentinei šoninei šviesai ant plytų dažnai pakanka normalių. Jei prie pat kameros įjungiamas paralaksas, pradėk nuo 4–6 mm regimo poslinkio ir slopink jį toliau nuo kameros bei ties vartų kontūru. Numatytasis medžiagos aukštis tebūna susietas su plytos plokštuma, kad skiedinys grimztų į sieną.

Žemėlapyje `L_P95_KvartalasAnime` pirmiausia patikrink, ar sienos UV atskirtos nuo vartų. Medžiagose, kurios vienoje tekstūroje turi ir vartus, ir mūrą, naują rinkinį maišyk tik sienos zonoje. Pirminę vartų kaukę išsaugok prieš keisdamas spalvas. Vartų ir apdailos mastelio aprašas pateiktas [garažų vadove](Garages.md).
