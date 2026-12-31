# Žingsnis baloje

Kataloge `Textures/Puddles` yra trys animuoti tekstūrų rinkiniai. Kiekvieną 2048 × 2048 px atlasą sudaro 4 × 4 išdėstyti 512 × 512 px kadrai. Žingsnio centras yra langelio viduryje. Bato nosis žiūri į vaizdo viršų (−V). Užfiksuok kontakto vietą pasaulyje, tada orientuok efektą pagal judėjimą. Su koja toliau jo netempk.

| Failo pagrindas | Laukas | Trukmė | Aukštis metrais | FX kanalai R / G / B |
|---|---|---|---|---|
| `T_Puddle_Crown` | 0,80 × 0,80 m | 0,38 s | (H − 0,5) × 0,180 | putos / pakilusi briauna / įduba |
| `T_Puddle_Ripple` | 1,60 × 1,60 m | 1,15 s | (H − 0,5) × 0,040 | putos / bangos ketera / įduba |
| `T_Puddle_Silt` | 1,20 × 1,20 m | 4,50 s | (H − 0,5) × 0,004 | suspenduotas purvas / sėdančios dalelės / nuosėdos dugne |

## Atkūrimas

Kadrai eina eilėmis iš kairės į dešinę, nuo viršutinės eilės. Ciklo nėra. Kai `age` yra laikas sekundėmis nuo kontakto, o `duration` lentelės trukmė, dviem gretimiems kadrams naudok šį skaičiavimą.

```text
frame = 15 * saturate(age / duration)
i = floor(frame)
j = min(15, i + 1)
tile(k) = float2(k % 4, floor(k / 4))
atlasUV(k) = (tile(k) + (0.5 + 511 * saturate(localUV)) / 512) / 4
value = lerp(sample(atlasUV(i)), sample(atlasUV(j)), frac(frame))
```

Naudok `Clamp` abiem ašimis. Už vietinio 0–1 kvadrato efektas lygus nuliui. Tolumoje efektą užgesink, kol gretimų langelių spalvos dar nesusimaišė. Jei reikia smulkių mip lygių, pirmiausia išskaidyk atlasą į 16 tekstūrų masyvo sluoksnių.

- `_BC` yra sRGB spalva ir tiesinis dengiamumas A. Naudok jį atspalviui bei šiurkštumui maišyti. Vandens skaidrumą ir atspindžius valdo balos medžiaga.
- `_N` yra tiesinės „DirectX“ normalės. Iškoduok, interpoliuok ir normalizuok vektorių. „OpenGL“ medžiagoje vieną kartą apversk G.
- `_H` yra 16 bitų aukštis. `_ORM` kanalai žymi aplinkos okliuziją, šiurkštumą ir metališkumą. Visi šie duomenys bei `_FX` yra tiesiniai. Aukščio ir FX reikšmės jau turi erdvinį bei laikinį slopimą.

## Fizika ir liekanos

1. Kontaktui pradėjus stumti vandenį, vienu metu paleisk „Crown“ ir „Ripple“. Aukštį perduok tankiam vandens paviršiaus tinklui. Stiprumą sverk kontakto greičiu, vertikaliu impulsu ir gyliu. Lopą apribok balos forma. Neleisk įdubai kirsti dugno.
2. Nuo kylančių vainiko briaunų paleisk apšviestus, skirtingo dydžio 3D lašus. Naudok vietinę normalę ir bato greitį, gravitaciją bei susidūrimą su danga. Vandeniui grįžus į balą paleisk silpnesnę antrinę bangelę. Atlasai skirti paviršiaus deformacijai ir purvui vandenyje.
3. Kiekvieną batą apskaityk atskirai. Panirusiai pado daliai per žingsnį nuplauk `dm = mudBefore × (1 − exp(−k × submergedFraction × dt))`. Atskirai taikyk `k = 3 s⁻¹` rudam purvui ir `k = 1,7 s⁻¹` [moliui](Clay.md). Kiekvienai poatkarpei imk tik jos panirimo trukmę. Atimk `dm` iš to bato. Vienam kontaktui kaupk vieną debesį ir jo tirštumą sverk nuplauta mase. Švarus batas sukelia bangas be rudo debesies.
4. „Silt“ R ir G taikyk žemiau vandens paviršiaus. B ir aukštį perduok dugnui. Paskutinio kadro nuosėdas vieną kartą įrašyk į pasaulio koordinatėse saugomą dėmių lauką. Toliau jas keičia srovė ar nauji žingsniai. Išlipus kitam pėdsakui naudok tik likusį purvą ir atskirą pado drėgmę.
