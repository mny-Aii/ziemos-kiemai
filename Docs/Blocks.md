# Daugiabučio fasadas ir šaligatvis

[Nauji 4K fasadai ir langų apsauga](FacadeUV.md) · [Langų rėmai](Frames.md) · [Balkonai](Parapet.md)

Penktojo kadro daugiabučiui parinktos šiltai pilkos surenkamojo betono plokštės, balkšvi rėmai, melsvi stiklai ir dviejų spalvų balkonai. Pirmajame kadre matomą foną galima surinkti iš tų pačių modulių. [Peržiūra](../Preview/Blocks.jpg) rodo pagrindines spalvas, be scenos apšvietimo.

| Rinkinys | Paviršius | UV 0–1 plotis × aukštis | Baltos vertės aukštis |
|---|---|---|---|
| `T_Block_Panel` | Fasado plokštė su siūle ir tinko pažeidimais | 3,20 × 2,82 m | 16 mm |
| `T_Block_Loggia` | Rusvas dviejų skydų balkono parapetas | 3,00 × 0,89 m | 30 mm |
| `T_Block_Seafoam` | Melsvai žalias trijų profiliuotų skydų parapetas | 3,00 × 0,89 m | 30 mm |
| `T_Block_Window` | Trijų dalių langas su orlaide, užuolaida ir šerkšnu | 1,98 × 1,485 m | 42 mm |
| `T_Block_Entry` | Tamsiai žalios laiptinės durys su telefonspyne | 1,57 × 2,24 m | 46 mm |
| `T_Block_Walk` | 4 × 4 betoninių šaligatvio plytelių | 2,00 × 2,00 m | 16 mm |

Visų failų raiška 2048 × 2048. `_BC` naudoja sRGB, kiti žemėlapiai yra tiesiniai. `_ORM` kanalai atitinka aplinkos okliuziją, šiurkštumą ir metališkumą. `_N` naudoja „DirectX“ kryptį, todėl „Unreal“ aplinkoje žalio kanalo neapversk. `_H` yra 16 bitų aukštis. Juoda atitinka nulį.

Kartok tik `Panel` ir `Walk` abiem UV kryptimis. Kitiems paviršiams priskirk visą motyvą ir apribok tekstūros koordinates. Plokštės siūlę lygiuok su aukštų riba. Virš parapeto palik tarpą ir pridėk atskirą metalinį porankį. Langą įgilink į sieną maždaug 10 cm, kad dienos šviesa mestų šešėlį. Stiklo atspalvis ir užuolaida nupiešti spalvos sluoksnyje, todėl artimuose planuose su matomu interjeru stiklą pakeisk atskira medžiaga. Šaligatviui šlapias vietas maišyk pagal balų kaukę ir aukštį.
