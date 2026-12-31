# Tamsiai mėlynas sedanas iš arti

[Medžiagų apšvietimo bandymas](../Preview/Auto.jpg) rodo, kaip žemėlapiai atrodo po šaltais šviesos ruožais ir šiltu kraštiniu apšvietimu. Spalva, normalės, šiurkštumas bei kaukės nuskaityti iš pateiktų PNG. Tai sintetinis apšvietimo bandymas. Galutinis vaizdas „Unreal“ aplinkoje priklausys nuo automobilio geometrijos, atspindžių ir ekspozicijos.

Kataloge `Textures/Auto` yra aštuoni rinkiniai po penkis 2048 × 2048 px PNG. Pavyzdžiui, `T_Auto_TailLens_FX.png` valdo tris atskiras galinio žibinto šviesas. [Artimo plano etalone](../Concepts/07_Protektorius.png) matyti svarbiausi akcentai – siaura balta briauna ant tamsaus lako, gilūs raudono žibinto grioveliai, purvino vandens lašai ir šviesus ratlankio kraštas.

## UV ir spalvų erdvė

- `_BC` yra sRGB bazinė spalva. Kryptinius šviesos ruožus kurk iš aplinkos atspindžių.
- `_N` yra tiesinis „DirectX“ tangentinių normalių žemėlapis. „Unreal“ naudok `Normalmap` glaudinimą. Apvertęs UV rankiniu būdu atitinkamai apversk ir iškoduotą normalės X arba Y, jei to neatlieka tangentų bazė.
- `_ORM` tiesiniuose R, G, B kanaluose saugo vietinę okliuziją, šiurkštumą ir metališkumą. `_FX` yra papildomos tiesinės kaukės. Abiem failams išjunk sRGB.
- `_H` yra 16 bitų pilkumo aukštis nuo nulio. Normalizuotą imtį daugink iš lentelėje nurodyto balto taško. Smulkiems paviršiams naudok normalę. Jei jau turi reljefinį tinklelį, antrą kartą viso aukščio nepridėk.

| Rinkinys | Vieno UV ploto matmenys, mm | Balta H, mm | Kartojimas | FX · R | FX · G | FX · B |
|---|---:|---:|---|---|---|---|
| `Midnight` | 240 × 240 | 0,10 | U ir V | Lako sluoksnio stiprumas | Lako šiurkštumas | Metalinių dalelių blyksniai |
| `Windshield` | 1420 × 744 | 1,8 | Riboti | Šviesos pralaidumas | Valytuvų nuvalyta zona | Lašai, smulkus rasojimas ir nuotėkis |
| `HeatedGlass` | 1400 × 705 | 1,8 | Riboti | Šviesos pralaidumas | Šildymo gijos ir kontaktinės juostos | Likęs rasojimas ir lašai |
| `TailLens` | 390 × 175 | 10 | Riboti | Raudonas gabaritas ir stabdymas | Atbulinė eiga | Posūkis |
| `HeadLens` | 475 × 196 | 10 | Riboti | Artimoji šviesa | Tolimoji šviesa | Posūkis |
| `Alloy` | 420 × 420 | 22 | Riboti | Ratlankio siluetas | Kryptinio blizgesio kaukė | Penkių varžtų galvutės |
| `Grille` | 275 × 134 | 16 | U ir V | Tinklelio ir juostų siluetas | Poliruoti kraštai | Įbrėžimai |
| `Trim` | 420 × 113 | 8 | U ir V | Metalinis intarpas | Gumos poros | Druska ir įbrėžimai |

Ribojamiems paviršiams naudok `Clamp`, vieną motyvą per visą UV salą. Viršus yra V = 0. Išlaikyk lentelės proporcijas ant geometrijos. Abiejų žibintų gintarinė dalis yra dešinėje tekstūros pusėje. Kitoje automobilio pusėje ji taip pat turi būti išorėje.

## Medžiagų prijungimas

**Kėbulas.** Pirmiausia patikrink `/Game/Project1995/Art/Anime/SM_KA_Masina_Kebulas` medžiagų lizdus ir esamą `M_KA_Masina`. Dirbk su atskira medžiagos kopija. Išsaugok pirminį dažų plotų atskyrimą, langus, žibintus ir pieštas briaunas. Mažą lako raštą kartok pagal tikrą centimetro mastelį antrame UV kanale arba automobilio vietinėje erdvėje. Pasaulio koordinatėse raštas slinks važiuojant.

„Clear Coat“ modelyje `FX.r` prijunk prie lako stiprumo, `FX.g` prie jo šiurkštumo. Pagrindui naudok `ORM.g` ir `ORM.b`. Lako paviršiaus normalę sumaišyk su plokščia normale maždaug 25–45 % stiprumu. `FX.b` moduliuok tik smulkią atspindžio dalį, geriausiai arti kameros. Tolstant slopink blyksnius per mip lygius. Įprastas dielektriko `Specular` pradžios taškas yra 0,5. Metalo atspindžio atspalvį lemia bazinė spalva. Lipnų purvą ir druską maišyk virš lako, mažindamas jo stiprumą bei pagrindo metališkumą.

**Stiklai.** Pradėk nuo `Opacity = 1 - FX.r`. Juoda keraminė kraštų juosta ir šildymo gijos išliks tankios. Drėgnam stiklui `FX.b` valdys optinį iškraipymą. Priekinio stiklo `FX.g` žymi visą nuvalomą plotą. Judantiems valytuvams papildomai reikės esamos svirties kampo ir trumpalaikės valymo kaukės. Galiniame stikle `FX.g` žymi tik metalines šildymo gijas. Įjungus šildymą rasą slopink nuo gijų į tarpus palaipsniui. Salono kamerai sumažink lašų normalės stiprumą, kad kelias išliktų aiškus.

**Žibintai.** Atskirais žaidimo signalais valdyk tris `FX` kanalus. Galinei daliai tinka tokia spinduliavimo išraiška, kai spalvos pateiktos tiesinėje erdvėje.

```hlsl
float red = max(RunningLevel, BrakeLevel);
float3 emission = FX.r * RedTint * red
                + FX.g * ReverseTint * ReverseLevel
                + FX.b * AmberTint * TurnLevel;
```

Priekyje tuos pačius kanalus priskirk artimajai, tolimajai ir posūkio šviesai. Išjungtas žibintas tebeturi turėti matomą prizmių reljefą. Artimame plane priekinį apsauginį stiklą dėk virš reljefinio vidinio reflektoriaus. Kelio apšvietimui naudok automobilio šviestuvus.

**Ratlankis ir grotelės.** `Alloy` yra priekinė projekcija su dešimčia angų ir penkiais varžtais. Ten, kur kontūras atitinka modelį, `FX.r` tinka kaukei su 0,5 slenksčiu. Ties angomis matomas gylis turi ateiti iš ratlankio vidaus. Jei modelis kitoks, palik jo stipinus ir naudok tik atitinkamas metalo zonas. Tekinimo kryptį nustatyk pagal apskritimo liestinę `normalize(float2(-p.y,p.x))`, kur `p = UV - 0.5`. Pačiame centre kryptinį blizgesį nuslopink. Grotelėms už iškirptų tarpų pridėk tamsų radiatoriaus paviršių. `Trim` U kryptis eina išilgai buferio arba šoninės juostos.
