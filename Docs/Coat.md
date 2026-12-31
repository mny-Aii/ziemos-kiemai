# Kėbulo ir stiklo paviršiai

Šeši rinkiniai kataloge `Textures/Coat` skirti atskiriems sluoksniams ant esamo automobilio. Visi 30 žemėlapių yra 2048 × 2048 px. [Peržiūra](../Preview/Coat.jpg) rodo iš šių failų apskaičiuotus fragmentus su pavyzdiniu laku, langų atspindžiais ir stilizuotu fonu. Prie kiekvieno fragmento nurodytas visos tekstūros plotis. Žaidime atspindžius turi suteikti pati scena.

## Rinkinių matmenys

Failai vadinami `T_Coat_<rinkinys>_<kanalai>.png`. Aukščio žemėlapyje H yra tiesinė reikšmė tarp 0 ir 1. Nulis visur reiškia automobilio paviršių.

| Rinkinys | Vieta | Visos tekstūros plotis | Aukštis mm | U ir V | FX.B |
|---|---|---:|---|---|---|
| PaintBeads | Smulkūs apvalūs lašai ant lakuotų dažų | 175 mm | H × 2,5 | Wrap | Lašo sąlyčio kraštas |
| GlassBeads | Sunkio jėgos ištęsti lašai ant stiklo | 235 mm | H × 2,4 | Wrap | Lašo sąlyčio kraštas |
| RainRills | Vingiuojančios lietaus srovelės | 360 mm | H × 2,9 | Wrap | Šlapios vagelės kraštas |
| Wiper | Vieno valytuvo lankas, ploni likutiniai ruoželiai | 1 260 mm | H × 3,8 | Clamp | Nuvalyta zona |
| Salt | Po atlydžio išdžiūvę druskos žiedai ir dryžiai | 680 mm | H × 1,6 | Wrap | Sausi kristalai |
| ArchClay | Molio briauna ir atskiri purslai ant sparno | 590 mm | H × 13 | Clamp | Mineralinė nuosėda |

## Kanalai

- **BC** yra sRGB atspalvis ir tiesinė sluoksnio dengiamumo kaukė A. Vandens sluoksniui RGB naudok labai saikingai. A nusako, kur įjungti vandens medžiagą. Skaidrumas valdomas pačioje medžiagoje.
- **N** yra tiesinės „DirectX“ tangentinės normalės. „OpenGL“ medžiagoje vieną kartą apversk žalią kanalą. Ties U atspindžiu apversk ir iškoduotą normalės X. Srovelių kritimo kryptis yra +V, nuo vaizdo viršaus žemyn.
- **ORM** turi AO, šiurkštumą ir metališkumą R, G ir B kanaluose. Viršutiniai sluoksniai dielektriniai. Vietose be lašų ar purvo palik originalaus kėbulo savybes.
- **H** yra vieno kanalo 16 bitų aukštis. N ir H sutampa. Naudodamas abu nedvigubink to paties paviršiaus nuolydžio.
- **FX** yra tiesinis RGB. R žymi skystą vandenį, G valdo šviesos lūžio stiprumą, B reikšmė nurodyta lentelėje. Šie kanalai jau nuslopinti už efekto ribų.

## Medžiagos prijungimas

1. **Dažai.** Pirmiausia maišyk druską ir molį pagal jų A bei žaidimo užterštumą. Virš jų dėk „PaintBeads“. Kėbulo spalva turi persišviesti per lašus. Pagal FX.R pakeisk išorinio lako šiurkštumą ir uždėk lašo normalę. Šviesos ruožą formuoja besikeičiantis aplinkos atspindys. FX.B tinka siauram kontaktiniam patamsėjimui.
2. **Stiklas.** Derink „GlassBeads“ ir „RainRills“ skirtingu masteliu. Pagal aukštesnį paviršių rinkis dominuojančią normalę. Lūžio poslinkiui imk normalės pokytį ekrano plokštumoje, daugink iš FX.G ir ribok poslinkį ties stiklo siluetu. Mirgėjimą mažink mip lygiais. Tolumoje palik bendrą drėgną atspindį.
3. **Valytuvas.** „Wiper“ rodo vieną užbaigtą mostą. Lanko centras UV erdvėje yra maždaug (0,488, 1,106). Tekstūrą priderink prie valytuvo ašies, o veikiantį valymą ribok tik iki pasiekto kampo. Nuvalytame plote ankstesnių lašų svorį daugink iš `1 − Wiper.FX.B`. Tada pritaikyk likutinę plėvelę pagal „Wiper“ R. Naujam lietui leisk palaipsniui kauptis ir šioje zonoje.
4. **Rato arka.** „ArchClay“ vaizdo apačioje kairėje yra rato pusė. Atspindėk pagal sparno pusę. Kaukę pririšk prie skardos ir didink pagal rato išmetamą molį. Stambiam fiziniam reljefui naudok H prie arkos krašto. Džiūstant mažink FX.R poveikį, išsaugok mineralinį sluoksnį. Lietui jį plaunant stiprink „Salt“ tik ten, kur liko druskingo vandens.
