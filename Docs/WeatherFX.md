# Sniegas ir purslai

[Šešių sekų peržiūroje](../Preview/WeatherFX.jpg) matyti iš kaukių nuspalvinti kadrai. Kiekvienas failas `Textures/WeatherFX/T_Weather_<vardas>_FX.png` yra vienkartinio gūsio duomenys. Spalvas parink medžiagoje pagal dangą ir paros metą.

**Artimam planui palik erdvinius purslus.** Didžiausi sniego ir žemių gabalai turi būti besisukantys 3D tinkleliai, kuriuos veikia gravitacija ir susidūrimai. Šių sekų paskirtis – papildyti juos smulkiais trupiniais, ledo kristalais, lašų gijomis ir išsisklaidančia migla. Suspaustą sniegą, provėžas ir purvo pernešimą saugok atskirai pasaulio koordinatėse.

| Seka | Trukmė | Pradinis plotis | Atrama UV | Kaip naudoti |
|---|---|---|---|---|
| `SnowShear` | 0,48 s | 55–85 cm | 0,23 / 0,84 | Smulkūs ledėjančio sniego gabaliukai trūkinėja už protektoriaus. |
| `MudFan` | 0,46 s | 65–105 cm | 0,18 / 0,84 | Slidus molis išlekia į šoną, gijos nutrūksta ir lašeliai krenta. |
| `Powder` | 0,74 s | 65–105 cm | 0,33 / 0,80 | Lengvos dulkės nešamos vėjo. Artėjant atlydžiui mažink jų tankį. |
| `DropSpin` | 0,36 s | 45–75 cm | 0,32 / 0,72 | Smulkūs lašai kyla nuo padangos krašto ir užsiriečia lanku. |
| `WetMist` | 0,68 s | 90–140 cm | 0,16 / 0,75 | Silpna šoninė migla važiuojant šlapiu asfaltu ar per pliurzę. |
| `BootSnow` | 0,38 s | 60–70 cm | 0,50 / 0,50 | Žiūrint iš viršaus sniegas išstumiamas nuo kulno pirštų link. Pirštai nukreipti į −V. |

## Tekstūros kanalai

2048 × 2048 px, RGB8, tiesiniai duomenys. „Unreal“ išjunk sRGB, naudok `Masks` glaudinimą ir `Clamp` abiem kryptimis. Kiekvienas iš 16 kadrų yra 512 × 512 px, įskaitant bent 16 px tuščią kraštą iš visų pusių. Jei mip lygiai generuojami visam atlasui, neleisk filtruoti smulkiau nei iki ketvirto mip lygio. Tolumoje efektą užgesink. Taip į vieną kadrą neįsilies kitas.

- **R** – dengiamumas.
- **G** – santykinis reljefas arba debesies tankis, jau padaugintas iš R.
- **B** – briaunų blyksniai, jau padauginti iš R.

Pirmiausia maišyk gretimų kadrų RGB. Tik po to išskirk spalvą. Skaidriai medžiagai su įprastu alfa maišymu tinka šis fragmentas.

```hlsl
float a = masks.r;
float2 shape = saturate(masks.gb / max(a, 1.0 / 255.0));
float3 color = lerp(ShadowTint, LightTint, shape.x) + GlintTint * shape.y;
float opacity = saturate(a * Intensity * DepthFade);
```

Jei naudoji `AlphaComposite`, galutinę spalvą dar padaugink iš `opacity`. Kad liktų pieštas kontūras, reljefo reikšmę lengvai skaidyk į tris tonus. Purvo briaunoms tinka pilkai rusvas blizgesys. Sniego šešėliams rinkis melsvą, o viršūnėms pieno baltumo atspalvį.

## Laikas ir padėtis

1. „Niagara“ nustatyk `Sub Image Size = (4, 4)`, įjunk gretimų kadrų interpoliaciją. Indeksas yra `saturate(NormalizedAge) * 15`. Eilės skaitomos nuo viršutinio kairiojo kampo į dešinę. Kadrai 0 ir 15 tušti, todėl gūsis atsiranda ir užgęsta be trūkio.
2. Jei UV skaičiuoji pats, sveikam indeksui `i` naudok `(float2(i % 4, floor(i / 4.0)) + localUV) / 4.0`. Gretimą indeksą ribok iki 15. Visas 0–1 plotas jau apima apsauginį kraštą. Pasirink vieną UV skaičiavimo būdą.
3. Pirmų penkių sekų +U yra išmetimo pusė, −V yra viršus. Horizontaliai apvertęs kadrą, apversk ir jo atramą `pivot.x = 1 - pivot.x`. Atramos pateiktos 0–1 erdvėje, matuojant nuo viršutinio kairiojo kampo. Jei atskaitos pradžia yra centras, atimk 0,5 iš abiejų koordinačių.
4. Transporto priemonės gūsius orientuok pagal konkretaus rato slydimo vektorių ir paviršiaus normalę. Posūkyje atskirai įvertink kiekvieno rato šoninį greitį. Išmetimo momentu išsaugok kryptį pasaulio erdvėje. Smulkų rūką galima rodyti ant siauros išlenktos juostos su gyliu, o `BootSnow` kaukę priglausti prie sniego išilgai pado. Venk vieno didelio į kamerą pasukto kvadrato.
5. Animacijoje jau užkoduota dalis judėjimo. Papildomą poslinkį suteik pagal vėją ir automobilio judėjimą, kad nepadvigubintum skrydžio nuotolio. Gūsius kurk pagal rato kontaktą, nuvažiuotą atstumą ir praslydimą. Sustojus be praslydimo naujų gūsių nekurk.
