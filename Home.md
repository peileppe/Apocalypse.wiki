# Goal

The goal of this repository is to translate **Apocalypse World** ruleset into a series of sql table
that could be queried like this 

> select id, name, classid, description from AWMoves where classid=1 ; 

id |name                    |classId |description                                                                                                                                                                                                                                                    |
---|------------------------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
6  |Battlefield grace       |1       |while you are caring for people, not fighting, you get +1armor                                                                                                                                                                                                 |
34 |Healing touch           |1       |when  you  put  your  hands  skin-to-skin  on  a wounded person and open your brain to them, roll+weird. On a  10+,  heal  1  segment.  On  a  7–9,  heal  1  segment,  but  you’re acting  under  fire  from  your  patient’s  brain.  On  a  miss:  first, y |
40 |Infirmary               |1       |you get an infirmary, a workspace with life support,  a drug lab and a crew of 2 (Shigusa & Mox, maybe). Get patients  into it and you can work on them like a savvyhead on tech                                                                               |
59 |Professional compassion |1       |you can choose to roll+sharp instead of roll+Hx when you help someone who’s rolling                                                                                                                                                                            |
69 |Sixth sense             |1       |when you open your brain to the world’s psychic maelstrom, roll+sharp instead of roll+weird.                                                                                                                                                                   |
74 |Touched by death        |1       |whenever someone in your care dies, you get +1weird (max +3)                                                                                                                                                                                                   |

or 
> SELECT * FROM viewAWClass 

id |name       |description                                                                                                                                                                                                                                                    |
---|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
1  |Angel      |When you’re lying in the dust of Apocalypse World guts aspilled, for whom do you pray? the gods? they’re long gone. Your beloved comrades? Fuckers all, or you wouldn’t be here to begin with. Your precious old mother? She’s a darling but she can’t put an  |
2  |Battlebabe |Even in a place as dangerous as Apocalypse World, battlebabes are, well. They’re the ones you should walk away from, eyes down, but you can’t. They’re the ones like the seductive blue crackling light, y’know? You mistake looking at them for falling in lo |
3  |Brainer    |Brainers are the weird psycho psychic mindfucks of Apocalypse World. They have brain control, puppet strings, creepy hearts, dead souls, and eyes like broken things. They stand in your peripheral vision and whisper into your head, staring. They clamp len |
4  |Chopper    |Apocalypse World is all scarcity, of course it is. There’s not enough wholesome food, not enough untainted water, not enough security, not enough light, not enough electricity, not enough children, not enough hope. However, the Golden Age Past did leave  |
5  |Driver     |Came the apocalypse, and the infrastructure of the Golden Age tore apart. Roads heaved and split. Lines of life and communication shattered. Cities, cut off from one another, raged like smashed anthills, then burned, then fell. A few living still remembe |
6  |Gunlugger  |Apocalypse World is a mean, ugly, violent place. Law and society have broken down completely. What’s yours is yours only while you can hold it in your hands. There’s no peace. There’s no stability but what you carve, inch by inch, out of the concrete and |
7  |Hardholder |There is no government, no society, in Apocalypse World. When hardholders ruled whole continents, when they waged war on the other side of the world instead of with the hold across the burn-flat, when their armies numbered in the hundreds of thousands an |
8  |Hocus      |Now it should be crystal fucking obvious that the gods have abandoned Apocalypse World. Maybe in the golden age, with its one nation under god and its in god we trust, maybe then the gods were real. Fucked if I know. All I know is that now they’re gone d |
9  |Operator   |In Apocalypse World, here’s what you’ve got, right? You’ve got Dremmer and Balls on one side, warlord slaver and his skinny fucking enforcer, raiding from their stronghold of concrete and iron spikes. On the other side you’ve got the barge people, living |
10 |Savvyhead  |If there’s one fucking thing you can count on in Apocalypse World, it’s: things break.                                                                                                                                                                         |
11 |Skinner    |Even in the filth of Apocalypse World, there’s food that isn’t death on a spit, music that isn’t shrieking hyenas, thoughts that aren’t afraid, bodies that aren’t used meat, sex that isn’t rutting, dancing that’s real. There are moments that are more tha |