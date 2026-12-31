# Laiptinės judesio efektai

Septyniuose `Textures/Action` atlasuose saugomos **tiesinės RGB kaukės**. Kiekvienas failas yra 2048 × 2048 px. 4 × 4 tinklelyje išdėstyta po 16 kadrų, kiekvienas 512 × 512 px. Pirmas ir paskutinis kadrai tušti. Peržiūroje `Preview/Action.jpg` matomi 3, 5, 8, 10 ir 13 kadrai su pavyzdinėmis spalvomis. Žaidime atspalvius priskirk medžiagoje.

## Kanalai ir trukmė

Failų vardai sudaryti pagal šabloną `T_Action_<vardas>_FX.png`. Trukmė ir vieno efekto plotis yra rekomenduojami pradiniai dydžiai.

| Vardas | Trukmė | Plotis | R · forma | G · detalė | B · kraštas |
|---|---:|---:|---|---|---|
| Swipe | 0,16 s | 0,75 m | Tiesus įžambus potėpis | Smulkūs lygiagretūs brūkšniai | Išorinis tušo apvadas |
| Hook | 0,20 s | 0,92 m | Išlenktas potėpis | Šviesios lanko gijos | Išorinis tušo apvadas |
| Rays | 0,15 s | 0,48 m | Spinduliai be užpildyto centro | Smulkūs spinduliai ir taškai | Spindulių kontūras |
| Burst | 0,18 s | 0,30 m | Trumpas kampuotas blyksnis | Šviesi šerdis ir kibirkštėlės | Blyksnio kontūras |
| Dust | 0,62 s | 0,46 m | Nuo audinio kylančios dulkės | Atskiros dulkelės | Minkštas debesėlio pakraštys |
| Breath | 1,24 s | 0,64 m | Besisklaidantis garų debesėlis | Tankesnės šviesios sruogos | Garų pakraštys |
| Scuff | 0,51 s | 0,34 m | Ant pakopos tirpstantys sniego ruožai | Sniego trupinėliai | Ruožų kontūrai |

## Atkūrimas

„Unreal“ tekstūrai pasirink `Masks` (`TC_Masks`), išjunk sRGB ir abiem ašims uždėk `Clamp`. Jei glaudinant prapuola itin plonos linijos, artimo plano variantui naudok nesuspaustą RGBA8 su išjungtu sRGB. Visiškai juoda sritis yra skaidri. Atskiro alfa kanalo nėra.

Kadrai skaitomi nuo viršutinio kairiojo kampo, eilėmis iš kairės į dešinę. Vienam paleidimui imk normalizuotą amžių. Pavyzdyje `uv` yra vietinės koordinatės nuo 0 iki 1, o kadro numeracija prasideda nuliu.

```text
frame = 15 * saturate(ageSeconds / durationSeconds)
i = floor(frame)
j = min(i + 1, 15)
tile(k) = float2(k % 4, floor(k / 4))
atlasUV(k) = (tile(k) + (0.5 + 511 * saturate(uv)) / 512) / 4
mask = lerp(sample(atlasUV(i)), sample(atlasUV(j)), frac(frame))
```

Jei naudoji „Niagara Sub UV“ su 4 × 4 padalomis ir kadrų maišymu, perduok tik `frame`. Papildomas UV perskaičiavimas tada nereikalingas. Kai efektas labai nutolsta, jį užgesink. Mip lygiams be kaimyninių kadrų priemaišos galima naudoti 16 sluoksnių tekstūrų masyvą.

## Medžiaga ir erdvė

- Piešk nuo B link R ir G. Pirma uždėk tamsų kontūrą, po to pagrindinę formą ir paskiausiai šviesias detales. Patogi bendro dengiamumo formulė yra `1 − (1 − R) × (1 − G) × (1 − B)`. Garų ir dulkių B kanalo įtaką sumažink iki 10–20 %. Plonam potėpiui išjunk stiprų judesio suliejimą.
- „Swipe“ prasideda apačioje kairėje, „Hook“ kyla iš kairės ir suka pagal laikrodžio rodyklę. Nukreipk juos pagal matomą judesį. Atvirkščiai krypčiai atspindėk vietinę U koordinatę. „Rays“ ir „Burst“ centras sutampa su langelio viduriu.
- „Dust“ pririšk prie audinio tik atsiradimo akimirką. „Breath“ pradžia yra maždaug ties UV (0,11, 0,61), garai juda dešinėn ir aukštyn. Paleisk iškvėpimo pradžioje, o tolesnį sklaidymą palik pasaulio erdvėje. Sušvelnink sankirtas su sienomis pagal scenos gylį.
- „Scuff“ R sluoksnį projektuok ant konkrečios pakopos judėjimo kryptimi, G naudok trumpam trupinėlių akcentui. Ilgiau liekančius pado pėdsakus ir drėgmę saugok atskirame grindų sluoksnyje. Didesniems ledo ir sniego gabalėliams naudok apšviestą 3D geometriją.
