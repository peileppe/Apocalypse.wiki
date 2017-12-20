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