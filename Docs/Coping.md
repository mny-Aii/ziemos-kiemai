# Garažo stogo briaunos ir sąramos

[Peržiūroje](../Preview/Coping.jpg) kiekvienos juostos kairėje matomas visas kartojamas ruožas, dešinėje – iškarpa iš arti. Apšvietimas apskaičiuotas pagal pateiktus medžiagos žemėlapius.

Atlasas `Textures/Coping/T_Coping_Zinc_*` yra 4096 × 4096 taškų. Kiekviena juosta užima 4096 × 1024 taškus ir atitinka **2048 × 512 mm**. U kryptimi įjunk `Wrap`, V kryptimi – `Clamp`. U auga išilgai briaunos, V – nuo viršutinio krašto žemyn.

| Indeksas | Juosta | V nuo–iki | Paviršius |
|---|---|---|---|
| 0 | A | 0–0,25 | Cinkuota parapeto skarda, dvi užlaidos, užlenktos briaunos, šešiabriauniai tvirtinimai su poveržlėmis |
| 1 | B | 0,25–0,50 | Senesnė priekinė nuolaja, trys siūlės, oksido ruožai po varžtais ir surūdijęs apatinis užlankas |
| 2 | C | 0,50–0,75 | Šlapia ruloninė bituminė danga, mineralinis pabarstas, tamsi prilydyta sandūra |
| 3 | D | 0,75–1 | Liejamosios formos žymės ant betono sąramos, smulkūs įtrūkimai, šerkšnas ir apatinis nuvarvėjimo griovelis |

## UV

Pirmi ir paskutiniai 12 kiekvienos juostos taškų saugo pakartotą krašto spalvą bei reljefą. Jei `LengthCm` yra atstumas nuo sienos kampo centimetrais, `Strip` – indeksas nuo 0 iki 3, o `LocalV` – vietinis aukštis nuo 0 iki 1, naudok šią išraišką.

```hlsl
float2 UV = float2(LengthCm / 204.8,
    (1024.0 * Strip + lerp(12.5, 1011.5, saturate(LocalV))) / 4096.0);
```

Vieną U fazę išlaikyk per kelis gretimus garažus. Trumpesniam profiliui atsirink tik reikiamą juostos aukštį. Išlaikyk apvalias varžtų galvutes ir vienodą užlaidų plotį. Tolimam vaizdui kiekvieną juostą galima iškirpti į atskirą tekstūrų masyvo sluoksnį prieš kuriant mip lygius. Taip tarpusavyje nesusilies betonas, skarda ir bitumas.

## Kanalai ir apšvietimas

- `BC` yra sRGB bazinė spalva. Likę keturi PNG yra tiesiniai.
- `N` yra „DirectX“ tangentinė normalė. „Unreal“ rinkis `Normalmap` glaudinimą.
- `ORM` R saugo vietinę okliuziją, G – šiurkštumą, B – metališkumą. Ant rūdžių metališkumas sumažėja. Bitumas ir betonas yra dielektrikai.
- `H` yra 16 bitų aukštis nuo 0 iki 32 mm. Normuotą reikšmę daugink iš 3,2, kad gautum centimetrus.
- `FX` R nurodo drėgmės kaupimosi vietas, G – koroziją, aptrupėjimus ar atidengtą mineralinį pabarstą, B – šerkšną.

Nuolajos užlanką modeliuok taip, kad jis mestų šešėlį ant mūro. Artimam planui palik užlaidas ir varžtų reljefą. Šlapios bituminės juostos `ORM.g` jau turi drėgnesnių plotų. Kai danga džiūsta, šiose vietose šiurkštumą kelk link 0,70 pagal `FX.r`. Sąramos `BC` turi šerkšno atspalvį. Atšilus per `FX.b` grąžink sauso betono atspalvį ir sumažink smulkių kristalų normalės stiprumą.
