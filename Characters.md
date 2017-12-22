`SELECT id, name, basicLook, CampaignLook, class`
`FROM viewAWCharacter;`

id |name    |basicLook |CampaignLook |class      |
---|--------|----------|-------------|-----------|
1  |Angela  |Kind Face |Compact body |Angel      |
2  |EffJay  |brutal    |rugged       |Gunlugger  |
3  |October |muscular  |rough        |Battlebabe |

`SELECT id, name, "name:1", description`
`FROM viewAWCharacterMoves;`


id |name    |name:1                |description                                                                                                                                                                                                                                                    |
---|--------|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
1  |Angela  |Infirmary             |you get an infirmary, a workspace with life support,  a drug lab and a crew of 2 (Shigusa & Mox, maybe). Get patients  into it and you can work on them like a savvyhead on tech                                                                               |
2  |Angela  |Healing touch         |when  you  put  your  hands  skin-to-skin  on  a wounded person and open your brain to them, roll+weird. On a  10+,  heal  1  segment.  On  a  7–9,  heal  1  segment,  but  you’re acting  under  fire  from  your  patient’s  brain.  On  a  miss:  first, y |
3  |EffJay  |Insano like Drano     |you get +1hard (hard+3)                                                                                                                                                                                                                                        |
4  |EffJay  |NOT TO BE FUCKED WITH |In battle, you count as a gang (3-harm gang                                                                                                                                                                                                                    |
5  |October |Dangerous & sexy      |when you enter into a charged situation, roll+hot.  On a 10+, hold 2. On a 7–9, hold 1. Spend your hold 1 for 1 to make eye  contact with an NPC present, who freezes or flinches and can’t take action until you break it off. On a miss, your enemies identi |
6  |October |Merciless             |when you inflict harm, inflict +1harm                                                                                                                                                                                                                          |