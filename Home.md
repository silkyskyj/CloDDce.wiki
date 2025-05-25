A dynamic campaign engine & dynamic mission for IL-2 Sturmovik: Cliffs of Dover Blitz + Desert Wings Release (Current Version 0.7.3 05/24/2025) 
"https://github.com/silkyskyj/il2dce/releases":https://github.com/silkyskyj/il2dce/releases

Added:
  * Ability to continue campaigns even if the player's AirGroup is not present in the ongoing mission file of the campaign.

Changed:
  * Save and load the period set when creating a new campaign to a Career file.

Fixed:
  * "Collection has been modified; enumeration operation may not execute" error when generating a mission.
  * Other minor bug fixes.

(v0.7.2) I recommend importing standard CloD campaigns as a campaign rather than as individual mission files. (As the number of missions and folders increases, the UI may become slower)
*Missions without front markers that use non-Channel maps cannot be converted and imported.
*Campaign mode end condition: In Progress Mode, it is after the last campaign mission is completed or after the end date of the period. In other modes, it is after the end date of the set period.

*In an existing campaign, the new settings will take effect from the next after next campaign mission. The next campaign mission will be created with the previous settings.
*On battle results page, the results of each battle will be merged and saved after you press the Next button. If you press the Back button, they will not be saved.
*There are cases where files are not properly overwritten by the installer. I recommend uninstalling the old version -> deleting the IL2DCE folder in Program Files -> reinstalling.
*please re-import any mission files that you have previously imported.
*[Kill count may differ from game default] sorry, since the method for counting the number of kills in the game has not been made public, we cannot guarantee that the numbers will be the same. The calculation method is different.This is the current specification of IL2DCE. If you don't like this number, please use CloD PlayerStat API statType 1. 

04/22/2025 In the future, please refrain from posting any bugs or similar posts that have no evidence of the bugs described in this topic, as I cannot determine whether they are bugs, misunderstandings, or other reasons.  If you post something like that or if you do not understand that it is AGPL, I may hide it, so we appreciate your understanding.

*If there is a release, it will be done on the weekend. If there is a problem, please revert to the old version and use it for a while.

*[CurrentBugs]*
"https://github.com/silkyskyj/il2dce/labels/bug":https://github.com/silkyskyj/il2dce/labels/bug

*[Overview]*
This is the silkyskyj version of IL2DCE.

IL2DCE was created and released by the original author, Stefan Rothdach, in 2011 and has been customized since.
I have forked the source code and customized it under the AGPL3.0 license terms, and am releasing it this time.

It is important to note that this add-in does not replace or attempt to compete with existing apps and add-ins such as Quick Mission, Single Mission, Campaign, and other apps and add-ins created by various developers, official development teams, and groups.
I hope you will choose it as one of the several ways to play the game.

In this release, we have focused on testing whether the program works properly, and have done little testing in abnormal cases.
(For example, most of the abnormality tests are for things like what happens if there is an unexpected format in the configuration file, what happens if the pilot name is 100 characters, etc.)
Please be aware of this.

This is a program that is available for free under the terms of AGPL3.0.
I don't guarantee operation, damages caused by use, the presence or absence of defects, bug fixes, feature additions, replies to inquiries, or explanations of features.
I'm very sorry, but please use this product only if you understand these points.

#sorry, I can't speak English, so I translate or paraphrase everything I read and write. Please understand that there may be some minor mistakes in the expressions.

*[Main functions]*
1. Dynamic Campaign
2. Dynamic Quick Misson

1. In Dynamic Campaign, you can select and set the following items.
 Career
 - Army (Red/Blue)
 - Air Force *
 - Rank
 - PilotName
 - Campaign (mission file for IL2DCE)
 - Campaign Mode (Repeat/Progress/Random/...) <- v0.7.2
 - Air Group
 - Filter display function for existing career list (Filter Army/Air Force/Campaign/StrictMode/Playabe/Aircraft & Sort Logic) <- v0.6.4 Update
 - Strict Mode <- v0.6.0
 - Spawn Parked <- v0.6.0
 - Initial AirGroup Skill (system default or custom skills) 19 in total + user-defined (can be set in il2dce's conf.ini file) <- v0.6.0
 - Progress (AnyTime/Daily/AnyDay/AnyDayAnyTime) <- v0.6.0
 - Battle start time range <- v0.7.2

2. The following items can be selected and set in Dynamic Quick Mission.
 - Campaign (mission file for IL2DCE)
 - Army (Red/Blue)
 - Air Force *
 - Rank
 - Air Group
 - Skill (system default or custom skills) 19 in total + user-defined (can be set in il2dce's conf.ini file)
 - Mission Type
 - Flight (count & size) <- v0.5.4
 - Formation <- v0.5.5
 - Spawn type [idle/Parked/AirStart(Altitude)]
 - Spawn Speed
 - Fuel % value (5% increments)
 - Date <- v0.7.2
 - Time
 - Weather
 - Cloud Altitude

 *Air Force
  Red: Royal Air Force/Armee de l'air/United States Army Air Forces/Soviet Air Force/Air Force of Polish government-in-exile/Air Force of Czechoslovak government-in-exile/Royal Netherlands Air Force/Belgian Air Component
  Blue: Lufutwaffe/Regia Aeronautica/Royal Hungarian Air Force/Royal Romanian Air Force/Finissh Air Force/Slovak Air Force/Bulgarian Air Force/Air Force of the Independent State of Croatia
  *Mission files and configuration files must be compatible with your own extensions. Please refer to the included sample missions.

Items that can be selected and set commonly in 1. 2.
 - Ability to convert and import existing mission files & campaign <- v0.7.2 (campaign)
 - Max Additional Air Operations [1-12]
 - Max Additional Ground Operations [10-300]
 - Random Air Group Spawn Location [Player/Friendly/Enemy]
 - Automatically add Air Groups (this adds to Random if there are few AirGroups)
 - Automatically Ground Groups / Stationary Units <- v0.6.0　
 - Keep nums of Groups/Units (Dynamic Spawn) <- v0.7.0
 - Time(Spawn delay) 15-1800[sec] [Friendly/Enemy]
 - Auto re-Arm (bullets only) <- v0.5.6
 - Auto re-Fuel <- v0.5.6
 - Track Recording <- v0.5.6
 - AI Air Group Skill <- v0.5.10
 - Add AI Ship Skill <- v0.6.0
 - Add Random Ground units <- v0.6.0
 - Ground Unit Setting <- v0.6.0
 - Unit Nums <- v0.6.0
 - Convert Generic type <- v0.6.0
 - Save/Load general settings <- v0.6.0
 - Change map season (change map by date)  <- v0.7.2 (in ini file)

Sample mission (8 mission files)
 - Adlerangriff - Royal Air Force/Lufutwaffe
 - Cross v Round.Tobruk - *All Air Forces
 - Isles of Doom.Tobruk - *Royal Air Force/Armee de l'air/United States Army Air Forces/Lufutwaffe/Regia Aeronautica
 - Kanalkampf - Royal Air Force/Lufutwaffe
 - Steppe.Tobruk - *All Air Forces
 - Supply Wars - Royal Air Force/Lufutwaffe/Regia Aeronautica
 - Supply Wars.Tobruk - *Royal Air Force/Armee de l'air/United States Army Air Forces/Lufutwaffe/Regia Aeronautica
 - Transfer - Royal Air Force/Lufutwaffe (Sample of Multiple mission file & Map Change) <- v0.7.2
 *Requires Tobruk DLC

*[System Requirements]*
I have not been able to confirm whether this will work in any environment, but I will describe the environment in which it actually worked.
OS: Windows 10 x64 Home (Development) latest official MS patch / Core i7-3770 & GTX 1050 Ti
    Windows 11 Home (Test & Play) latest official MS patch
Software: IL-2 Sturmovik: Cliffs of Dover Blitz + Desert Wings(DLC) - English Langauage
Display Resolution: 1920x1080

*[Addin Image]*
Select Career [Dynamic Campaign] (v0.7.3)
"https://1drv.ms/i/c/538de3d97d257b91/IQTxw6-zXY18S7p-4rsHSpenAVaRrlE1iBPzBDNFWM2djfE?width=1920&height=1080":https://1drv.ms/i/c/538de3d97d257b91/IQTxw6-zXY18S7p-4rsHSpenAVaRrlE1iBPzBDNFWM2djfE?width=1920&height=1080

New Career [Dynamic Campaign] (v0.7.3)
"https://1drv.ms/i/c/538de3d97d257b91/IQQynlq-4DHDQbpchfmmIbE1AY5Krlaz6_xsAp2_4z0D96A?width=1920&height=1080":https://1drv.ms/i/c/538de3d97d257b91/IQQynlq-4DHDQbpchfmmIbE1AY5Krlaz6_xsAp2_4z0D96A?width=1920&height=1080

Battle Result (v0.6.0)
"https://1drv.ms/i/c/538de3d97d257b91/IQQxFr1IVdlkQIobdF4EGdzfARTX4ZmAR3gIx539EEjaKWM?width=960&height=540":https://1drv.ms/i/c/538de3d97d257b91/IQQxFr1IVdlkQIobdF4EGdzfARTX4ZmAR3gIx539EEjaKWM?width=960&height=540

Dynamic Quick Mission (v0.7.3)
"https://1drv.ms/i/c/538de3d97d257b91/IQTJQKwbrGVLQoGyb9gy68HnAZUGHhZ1ApHeGGhdmYezhGw?width=1920&height=1080":https://1drv.ms/i/c/538de3d97d257b91/IQTJQKwbrGVLQoGyb9gy68HnAZUGHhZ1ApHeGGhdmYezhGw?width=1920&height=1080

*[Default install location]*
Module: C:\Program Files (x86)\Steam\steamapps\common\IL-2 Sturmovik Cliffs of Dover Blitz\parts\IL2DCE
  conf.ini (Configuration file)

Logs: C:\Users\[UserName]\Documents\1C SoftClub\il-2 sturmovik cliffs of dover\missions\IL2DCE
  il2dce.log (Errors, etc.)
  Convert.log (Mission import)

Progress of each campaign, career, etc.: C:\Users\[UserName]\Documents\1C SoftClub\il-2 sturmovik cliffs of dover\mission\IL2DCE

*[UserName]: your windows user account name
*How to find settings value in the folder: To search, use the Windows findstr command or an editor that supports Grep, such as Notepad++.

*Default folder and file structure (Program Files)
C:\Program Files (x86)\Steam\steamapps\common\IL-2 Sturmovik Cliffs of Dover Blitz\AddIns
 IL2DCE.GameSingle.xml
 IL2DCE.QuickMission.xml

C:\Program Files (x86)\Steam\steamapps\common\IL-2 Sturmovik Cliffs of Dover Blitz\parts\IL2DCE
[DIR]Campaigns
 conf.ini
 IL2DCE.dll
 IL2DCE.Game.dll
 IL2DCE.Mission.dll
 IL2DCE.Pages.dll
 LICENSE

*[CloD Log]*
C:\Users\[UserName]\Documents\1C SoftClub\il-2 sturmovik cliffs of dover\log.txt

*[Reporting Bug]*
When reporting bug, please include the following information:
- CloD version
- IL2DCE version
- CloD language
- OS language (system locale)
- If you have customized the regional settings in the OS settings, those settings (date, time, calendar, numeric display settings, etc.)
- Log files (see the default installation location above)
- Information about the campaign or mission file where the bug occurred

*Please include any files or images as evidence

*Even if you post an issue, if this information is not provided, I will likely ignore it, as we will not be able to stop development and allocate the time to investigate. I appreciate your understanding on this point.

*[Regarding feature requests]*
sorry, but I'm not currently accepting feature requests.
The features to be added and the content to be modified are decided based on information from past forum posts and new features, taking into account time costs and ease of implementation. Thank you for your understanding.

If you want your favorite functions or specifications, please use your time to customize it to your liking according to the AGPL (free of charge) or ask a specialist. 
For currently supported Windows environments, anyone can customize it using command line and Notepad without installing anything.(I recommend using development tools).
Sorry, but I am not currently accepting requests from overseas, whether paid or free. (Laws and tax systems are different)
If it is C# using WPF in a Windows environment like this time, I recommend you contact the Microsoft support section, which is a specialist.

*[About the term "Dynamic campaign" and the system]*
The original authors' discussions on other forums regarding the Dynamic campaign can be found here. I respect the authors' contributions and use them as is. Please note that I will not be discussing this matter. (*the original source code has been open for 14 years).
"http://forum.fulqrumpublishing.com/showthread.php?p=405610":http://forum.fulqrumpublishing.com/showthread.php?p=405610

*[Upcoming features]*
"https://github.com/silkyskyj/il2dce/labels/enhancement":https://github.com/silkyskyj/il2dce/labels/enhancement

*[Related links]*
A dynamic campaign engine & dynamic mission for IL-2 Sturmovik: Cliffs of Dover Blitz + Desert Wings

Official website: "https://github.com/silkyskyj/il2dce":https://github.com/silkyskyj/il2dce
*The latest source code and change history are all publicly available.

Original: "https://code.google.com/archive/p/il2dce/":https://code.google.com/archive/p/il2dce/
Install: "https://code.google.com/archive/p/il2dce/wikis/Install_Instructions.wiki":https://code.google.com/archive/p/il2dce/wikis/Install_Instructions.wiki (+ Blitz edition: "https://forum.il2sturmovik.com/topic/90336-as-a-qmb-is-currently-wip-lets-discuss-what-it-needs-to-be-successful/#findComment-1340096":https://forum.il2sturmovik.com/topic/90336-as-a-qmb-is-currently-wip-lets-discuss-what-it-needs-to-be-successful/#findComment-1340096 )
Campaign Creation Instructions: "https://code.google.com/archive/p/il2dce/wikis/Campaign_Creation_Instructions.wiki":https://code.google.com/archive/p/il2dce/wikis/Campaign_Creation_Instructions.wiki

---
IL2DCE [Forked by silkyskyj]
Copyright © Stefan Rothdach 2011- & silkyskyj 2025-
silkyskyj https://github.com/silkyskyj/il2dce
Stefan Rothdach https://github.com/il2dce/il2dc ( https://code.google.com/archive/p/il2dce/ )