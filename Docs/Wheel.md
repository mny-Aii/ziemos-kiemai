# Kas išlekia iš po rato

![Molis, sniegas ir vanduo po galiniu ratu](../Concepts/07_Protektorius.png)

Šis kadras yra kompozicijos pavyzdys. Žaidime rato vietą, greitį ir paviršiaus aukštį lemia kontaktas. Tamsi briauna ant molio, permatomas vandens vidurys ir ryškus kelių ledo grūdelių blyksnis turi išlikti matomi ir apsukus kamerą.

## Vieno rato sluoksniai

| Vieta | Naudotinas elementas | Judesys |
|---|---|---|
| Guma | [Rubber](Rubber.md) | Sukasi su ratu. Blokai, į kuriuos įsispraudęs molis, turi sutapti su pėdsako faze |
| Kontaktas | [Clay](Clay.md) ir [Tracks](Tracks.md) | Žymę pradėk esamame sąlyčio taške. Už rato likusios dalies nebepasuk |
| Žemas vandens vėduoklės kraštas | [Jet_Fan, Jet_Arc](Jets.md) ir T_Jet_Water_FX | Plonėja iki atskirų gijų. Greitis ir vandens gylis lemia plotį |
| Prilipusi gija | Jet_Thread su T_Jet_Mud_FX arba Jet_Rope su T_Jet_Clay_FX | Iš pradžių tempiasi. Nutrūkusi atsiskiria nuo padangos |
| Atskiri lašai, molis ir trupiniai | Drop, Mud, Snow ir Ice, po keturis 3D variantus [Meshes](../Meshes) | Orientuok pagal greitį. Rupesniems atsitiktinai parink sukimosi ašį. Moliui naudok Clay_Clod |
| Smulki migla | [WeatherFX](WeatherFX.md) | Trumpa, mažo kontrasto, tūrio neuždengianti |
| Kas nusėdo | [Wheel ir Spray](../Preview/Wheel.jpg) | Sukurk tik ten, kur dalelė pasiekė paviršių |
| Slenkstis ir arka | [Coat](Coat.md) | Paviršiaus žymė išsaugoma automobilio vietinėmis koordinatėmis. Ant pliko grunto saugok pasaulio koordinatėmis |

## Pirmi centimetrai

1. Gavus pirmą apkrautą kontaktą, pradėk 22 × 12 cm kontakto lopą. 56 cm juostoje lieka vietos gruntui kraštuose. Užpakalinė lopo dalis išlenda iš po judančios padangos tą patį vaizdo atnaujinimą. Šie matmenys yra pradinės reikšmės.
2. Kol dar trūksta atstumo iki eilinio 5–8 cm mėginio, laikina juostos dalis baigiasi ties naujausiu kontaktu. Vėliau tą patį galą pakeisk užfiksuota atkarpa. Palikus slenkstį tik ilgalaikio įrašo dažniui, lėtai pajudėjus neliks tarpo.
3. Ilgą atkarpą per vieną kadrą suskaidyk pagal faktinę trajektoriją ir dangos ribas. Atskirai tikrink, ar kelias tarp abiejų sąlyčio taškų tebėra ant grunto. Nesujunk dviejų aukštų, šuolio ar persikėlimo.
4. Atskirai išsaugok sniego suspaudimą, purvą, molį ir drėgmę. Pravažiavus per balą gali baigtis pernešamas molis, o šlapias raštas dar turi tęstis. Žymės išlieka už automobilio. Ant asfalto jautriai keisk šiurkštumą, įdubos nedaryk.

## Slydimas į kairę ir į dešinę

Rato rėmą sudaro lokali atramos normalė, į jos plokštumą projektuota riedėjimo kryptis ir skersinė ašis. Naudok stebulės greitį atramos atžvilgiu. Jei prieinamas kampinis greitis, slydimui įvertink ir padangos taško greitį nuo sukimosi. Pasitikrink ženklą tiesiai riedėdamas be slydimo. Tokiu atveju išilginis kontaktinis slydimas artimas nuliui, o pats rato centras juda.

- Važiuojant per balą dalis vandens pakyla abiejose pusėse dėl padangos išstumto vandens. Šoninio slydimo ženklas perkelia didesnę dalį į stumiamo grunto pusę. Kiekį sverk gyliu, apkrova ir realiu greičiu. Atbuline eiga išmetimo pusę išilgai apversk.
- Molis duoda kelias storas gijas ir sunkius grumstus. Šlapias purvas skyla smulkiau. Purus sniegas byra, milteliai ore lėtėja greičiau už stambius gumulėlius. Švariai balai išjunk rudą sluoksnį, jei ant rato nelikę purvo ar molio.
- Pirmąjį ploną vandens kraštą formuok iš kelių persuktų erdvinių paviršių. Lašus atskirk nuo jų kraštų vieną kartą. Toliau judink pasaulio erdvėje pagal gravitaciją ir pasipriešinimą. Kraštų kontūrą formuok pagal žiūrėjimo kampą. Retas ryškus atspindys turi judėti kartu su kamerą pasiekiančia šviesa.
- Tikrindamas sustabdyk laiko tėkmę. Apsuk kamerą aplink ratą, žiūrėk iš žemo kampo ir iš viršaus. Turi matytis čiurkšlių skerspjūvis, skirtinguose gyliuose sušalę lašai ir išstumtos žemės kraštai. Patikrink, ar išmetimas neina kiaurai per ratą ar kėbulą.

## Ant paviršiaus liekančios žymės

![Vietinių žymių medžiagos ir lašų variantai](../Preview/Wheel.jpg)

`Textures/Wheel/T_Wheel_<vardas>_*` yra aštuoni 1024² paviršiaus rinkiniai. Nominalus plotas 45 × 45 cm, U ir V ribojami. BC alfa valdo visų sluoksnių dengiamumą. N yra „DirectX“, ORM yra AO, šiurkštumas ir metališkumas. 16 bitų H juoda yra 0. FX kanalai yra R briauna, G vietinis šlapio sluoksnio storis ir B atsiradimo eilė. Judėjimą atkurk palaipsniui atverdamas mažas B reikšmes, paskui didesnes. Tą pačią kaukę daugink iš BC alfa.

| Elementas | Aukštis, kai H = 1 | Vieta |
|---|---:|---|
| RibbonClay | 5,8 mm | Lipnus molis arkoje ir ant slenksčio |
| RibbonMud | 4,2 mm | Kryptingas tamsaus purvo purslas |
| RibbonSnow | 7,6 mm | Prilipusi šlapia sniego košė |
| RibbonWater | 1,6 mm | Šlapia plėvelė ant dažų, trumpam sumažėjęs šiurkštumas |
| ClayImpact | 5,8 mm | Ant kelio nukritęs grumstas |
| MistImpact | 1,6 mm | Nedidelė šlapia dėmė |
| SaltMist | 4,2 mm | Išdžiūvusi smulki kelio priemaiša. Plonam apnašų sluoksniui mažink stiprumą |
| SaltSnow | 7,6 mm | Druska ir sniegas ant arkos krašto |

`Textures/Spray/T_Spray_{Drop,Clay,Mud,Crust}_FX.png` yra keturi 2048² atlasai. Kiekviename po 16 savarankiškų variantų. Pasirink langelį iš 4 × 4 pagal dalelės pastovią atsitiktinę reikšmę. Nekeisk langelio per visą dalelės gyvenimą. R yra dengiamumas, G santykinis storis kart R, B siauro akcento kaukė kart R. Naudok tiesines kaukes, „Clamp“, langelius numeruok nuo kairiojo viršutinio eilėmis. Artimame plane šie raštai tinka ant įvykusio kontakto paviršiaus. Skrendantiems lašams išlaikyk tikrą formą.
