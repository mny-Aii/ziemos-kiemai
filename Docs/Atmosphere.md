# Žiemos dangus, apšvietimas ir šešėliai

Visi vaizdai generuoti procedūriškai ir yra kataloge `Textures/Atmosphere`.

## Sky

„Radiance RGBE“ 4096 × 2048, tiesinis RGB, 360° × 180°. Horizontalus pasukimas prasideda ties panoramos centru, teigiama kryptis eina į dešinę. Horizontas sutampa su V = 0,5. Saulės kryptį derink pagal matomą diską po panoramos pasukimo. Skaistis santykinis, ekspozicija derinama scenoje.

| Failo pagrindas | Oras | Azimutas | Aukštis | Disko UV |
|---|---|---:|---:|---|
| T_WinterDay | Giedra su kamuoliniais debesimis | 22° | 22° | 0,5611 / 0,3778 |
| T_WinterThaw | Apniukęs atlydys | −48° | 14° | 0,3667 / 0,4222 |
| T_WinterPeach | Šilta žiemos žara | 49° | 6° | 0,6361 / 0,4667 |

- Pagrindinė `.hdr` panorama turi ryškų saulės diską. Naudok ją matomam dangui ir veidrodiniam ežero atspindžiui. Apatinis pusrutulis pereina į neutralų sniego atspalvį. Reljefą, pastatus ir mišką atspindyje turi rodyti pati scena.
- Pora su `_Fill.hdr` išsaugo tą patį dangų ir išsklaidytą šviesą be saulės disko. Ji tinka aplinkos apšvietimui, kai kryptinis šaltinis atskirai apšviečia sceną. Jei variklis dangų ir apšvietimą ima iš vienos panoramos, rinkis vieną variantą ir patikrink, ar sniegas neperšviestas.
- „Unreal“ aplinkoje panoramą importuok kaip HDR `TextureCube`, išjunk sRGB. `Sky Light` su `SLS Specified Cubemap` gali naudoti `_Fill`, fonui naudok pagrindinę panoramą. Nedubliuok jau rodomo disko antru saulės piešiniu.

## Shadows

Visos PNG kaukės yra tiesinės, vieno kanalo. Balta reiškia didžiausią užtemdymą. Išjunk sRGB, naudok „Clamp“ ir mip lygius. Nukreipk šešėlius nuo saulės, projektavimo pradžią pririšk prie kamienų. Atskiras sluoksnis skirtas tolimesniems medžiams arba paprastesniam grafikos režimui. Arti kameros pirmenybę teik tikriems 3D šakų šešėliams.

| Failas | Plotis × ilgis | Atramos taškas UV |
|---|---|---|
| T_Birch_Shadow | 16 × 40 m | 0,5 / 0,95 |
| T_Forest_Shadow | 32 × 40 m | 0,5 / 0,95 |
| T_Birch_AO | 14 × 14 m | 0,5 / 0,5 |
| T_Forest_AO | 32 × 16 m | 0,5 / 0,625 |

Šešėliai apskaičiuoti 22° aukščio saulei. Ilgio daugiklį `tan(22°) / tan(aukštis)` taikyk aplink atramos tašką. Auštant ir temstant ribok iki maždaug 2,5 bei mažink intensyvumą. AO kaukė lieka prie kamieno, jos nesuk kartu su saule. Septynių medžių grupėje kamienų poslinkiai metrais pagal vietines ašis į dešinę bei į viršų yra (−10, 0,2), (−4, −0,23), (1,2, 0,9), (9, 0,5), (−7, 4,2), (−0,8, 3,5) ir (5, 3,7). AO įėjimui pradėk nuo `1 − 0.26 × mask.r`. Išjunk šį daugiklį ten, kur užtemdymą jau skaičiuoja kitas efektas.

## Grade

Kiekvienam dangui pridedama 256 × 16 PNG spalvų lentelė, taip pat neutrali `T_Neutral_LUT` patikrai. Tai 16 × 16 × 16 kubas juostoje. R didėja iš kairės į dešinę, G iš viršaus žemyn, B keičiasi kas 16 stulpelių. Spalvų kreivė skirta SDR vaizdui po tonų atkūrimo. Importuodamas išjunk automatinę sRGB dekodavimo funkciją, glaudinimą su nuostoliais bei mip lygius. „Unreal“ pasirink `ColorLookupTable` grupę. Pradėk nuo 0,35–0,55 stiprumo ir palygink su neutralia lentele.

Tikram HDR ekranui šios SDR lentelės gali apriboti ryškias vietas. HDR režime spalvas koreguok variklio tiesinėje erdvėje prieš tonų atkūrimą, išlaikyk saikingai melsvus šešėlius, šiltesnę saulę ir šviesių sniego vietų gradacijas.
