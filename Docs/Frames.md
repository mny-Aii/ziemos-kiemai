# Medinių langų išorės rėmai

Rinkinys `Textures/Frames/T_Frames_Timber` yra vienas 4096 × 4096 px atlasas su keturiais atskirais 2048 × 2048 px motyvais. [Peržiūroje](../Preview/Frames.jpg) langeliai žymi skaidrų foną. Už rėmų kontūrų ir visose 15 stiklo angų BC alfa kanalas lygus nuliui. Pačių stiklų ir interjero atlase nėra.

| Vieta | Motyvas | Langelis (X, Y) | Viso langelio plotis × aukštis scenoje |
|---|---|---|---|
| A | Dramblio kaulo spalvos dvivėris | (0, 0) | 1,52 × 1,54 m |
| B | Kreminis trivėris su kaire orlaide | (1, 0) | 2,10 × 1,58 m |
| C | Žalsvas rėmas su plačiu viršlangiu | (0, 1) | 1,46 × 1,79 m |
| D | Šešių stiklų laiptinės rėmas | (1, 1) | 1,22 × 2,22 m |

Dydžiai įskaito skaidrias paraštes. Pagal esamą pastatą pirmiausia sulygiuok lango angą. Vietiniai staktos kraštai eina nuo (107, 89) iki (1941, 1871) px. Lankstyta išorinė palangė išsikiša iki X = 56 ir X = 1992 bei žemyn iki Y = 1948.

## UV ir kanalai

Abiem ašimis įjunk `Clamp`. Skaičiuok nuo viršutinio kairiojo kampo. Jei `cell` yra lentelėje nurodyta pora, o `uv` yra vietinės 0–1 koordinatės, visiems žemėlapiams naudok tą patį adresą.

```text
atlasUV = (cell * 2048 + 0.5 + saturate(uv) * 2047) / 4096
```

- **BC** yra sRGB spalva su tiesine alfa. Išsaugok A ir naudok ją kaip rėmo iškirpimo kaukę. Pradinis slenkstis 0,5. Skaidrių pikselių RGB reikšmės nesvarbios.
- **N** yra tiesinės „DirectX“ tangentinės normalės. „OpenGL“ medžiagoje vieną kartą apversk G.
- **ORM** žymi aplinkos okliuziją, šiurkštumą ir metališkumą. **H** yra vieno kanalo 16 bitų aukštis. H × 48 duoda milimetrus. Visus kanalus apribok pagal BC.A.
- **FX** atskiria dažytą medieną R, langų glaistą G ir metalinius apkaustus bei palanges B. Jei keiti dažų atspalvį, naudok tik R. Nusilupusių dažų vietose liks matomos medžio skaidulos.

## Stiklo angos

Koordinatės pateiktos 2048 px langelio viduje. Ketvertas žymi kairį, viršutinį, dešinį bei apatinį kraštą. Dešinys ir apatinis kraštai į plotą neįtraukti.

| Rėmas | Angos pikseliais |
|---|---|
| A | (250, 232, 771, 1728) · (959, 232, 1798, 1728) |
| B | (250, 232, 617, 534) · (250, 703, 617, 1728) · (791, 232, 1257, 1728) · (1431, 232, 1798, 1728) |
| C | (250, 232, 1798, 562) · (250, 764, 923, 1728) · (1125, 764, 1798, 1728) |
| D | Abu X intervalus (250, 927) bei (1121, 1798) derink su visais trimis Y intervalais (232, 606), (791, 1161) ir (1346, 1728). |

Rėmą dėk į jau esančią pastato angą. Originalų stiklą palik giliau už glaisto briaunos. Artimam planui palangės profilį ir staktos gylį formuok geometrija, o H naudok smulkiam reljefui. Jeigu esamame modelyje varčios juda, jų medžiagoms priskirk atitinkamas atlaso dalis ir išsaugok pradines sukimosi ašis.
