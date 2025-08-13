<html>
<body>
<H3>A dynamic campaign engine &amp; Quick mission for IL-2 
Sturmovik: Cliffs of Dover Blitz + DLC, IL-2 Sturmovik: Cliffs of Dover</H3> 
<p>
[ Current Version 0.7.5 (08/13/2025) <a href="https://github.com/silkyskyj/il2dce/releases">https://github.com/silkyskyj/il2dce/releases</a> ]
</p>

<p><a href="#LatestInfo">Latest Info</a> / <a href="#CurrentBugs">Current Bugs</a> / 
<a href="#Overview">Overview</a> / <a href="#Mainfunctions">Main functions</a> / 
<a href="#Samplemission">Sample mission</a> / <a href="#SystemRequirements">System 
Requirements </a>/ <a href="#Defaultinstalllocation">Default install location</a> / 
<a href="#CloDLog">CloDLog</a> / <a href="#ReportingBug">Reporting Bug</a> / 
<a href="#Requests">Requests</a> / 
<a href="#Upcomingfeatures">Upcoming features</a> / <a href="#Relatedlinks">
Related links</a></p>

<p><strong>[<a name="LatestInfo">Latest Info</a>]</strong></p>

Cumulative Update(CU202508)<br><br>&nbsp; Fixed:
<br>&nbsp;&nbsp;&nbsp; Some minor issues. <br> <br>&nbsp; Added:<br>&nbsp;&nbsp;&nbsp; Original 
Cliffs of Dover x86 Version (require TFS latest patch)<br>
<p>The next major version upgrade release of IL2DCE is scheduled to be after the release of a new version of CloD that includes AI specification updates. ( <a href="https://forum.il2sturmovik.com/topic/39777-single-player-campaigns-translated/page/2/#findComment-1354286">https://forum.il2sturmovik.com/topic/39777-single-player-campaigns-translated/page/2/#findComment-1354286</a> )</p>
<p>(v0.7.2) Regarding the map change feature based on date, which was added in v0.7.2, the channel map change date is based on the current weather information for the Dover area.
If you want to customize this date to weather conditions around 1940, change the date part of [Map.Period] in the CampaignInfo.ini file in each campaign folder (Program Files).  I recommend importing standard CloD campaigns as a campaign 
rather than as individual mission files. (As the number of missions and folders 
increases, the UI may become slower)</p>
<p><span class="auto-style3">*Missions without front markers that use non-Channel maps cannot be converted 
and imported.</span><br class="auto-style3"><span class="auto-style3">*Campaign mode end condition: In Progress Mode, it is after the 
last campaign mission is completed or after the end date of the period. In other 
modes, it is after the end date of the set period.</span><br class="auto-style3">
<br class="auto-style3"><span class="auto-style3">*In an existing 
campaign, the new settings will take effect from the next after next campaign 
mission. The next campaign mission will be created with the previous settings.</span><br class="auto-style3">
<span class="auto-style3">*On battle results page, the results of each battle will be merged and saved 
after you press the Next button. If you press the Back button, they will not be 
saved.</span><br class="auto-style3"><span class="auto-style3">*There are cases where files are not properly overwritten by the 
installer. I recommend uninstalling the old version → deleting the IL2DCE folder 
in Program Files → reinstalling.</span><br class="auto-style3">
<span class="auto-style3">*please re-import any mission files that you 
have previously imported.</span><br class="auto-style3">
<span class="auto-style3">*[Kill count may differ from game default] sorry, 
since the method for counting the number of kills in the game has not been made 
public, we cannot guarantee that the numbers will be the same. The calculation 
method is different.This is the current specification of IL2DCE. If you don’t 
like this number, please use CloD PlayerStat API statType 1.  (= This kill count is the same as the statistic information displayed on each player's standard CloD screen during multiplayer.) <a href="https://silkyskyjp.blogspot.com/2013/05/il-2-sturmovik-cliffs-of-dover.html">https://silkyskyjp.blogspot.com/2013/05/il-2-sturmovik-cliffs-of-dover.html</a></span> 
<br class="auto-style3"><br class="auto-style3"><span class="auto-style3">04/22/2025 
In the future, please refrain from posting any bugs or similar posts that have 
no evidence of the bugs described in this topic, as I cannot determine whether 
they are bugs, misunderstandings, or other reasons. If you post something like 
that or if you do not understand that it is AGPL, I may hide it, so we 
appreciate your understanding.</span><br class="auto-style3"><br>*If there is a release, it will be done on 
the weekend. If there is a problem, please revert to the old version and use it 
for a while.<br><br>
<strong>[<a name="CurrentBugs">Current Bugs</a>]</strong><br>
<a href="https://github.com/silkyskyj/il2dce/labels/bug">
https://github.com/silkyskyj/il2dce/labels/bug</a><br><br>
<strong>[<a name="Overview">Overview</a>]</strong><br>This is 
the silkysky version of IL2DCE.<br><br>IL2DCE was created and released by the 
original author, Stefan Rothdach, in 2011 and has been customized since.<br>I 
have forked the source code and customized it under the AGPL3.0 license terms, 
and am releasing it this time.<br><br>It is important to note that this add-in 
does not replace or attempt to compete with existing apps and add-ins such as 
Quick Mission, Single Mission, Campaign, and other apps and add-ins created by 
various developers, official development teams, and groups.<br>I hope you will 
choose it as one of the several ways to play the game.<br><br>In this release, 
we have focused on testing whether the program works properly, and have done 
little testing in abnormal cases.<br>(For example, most of the abnormality tests 
are for things like what happens if there is an unexpected format in the 
configuration file, what happens if the pilot name is 100 characters, etc.)<br>
Please be aware of this.<br><br>This is a program that is available for free 
under the terms of AGPL3.0.<br>I don’t guarantee operation, damages caused by 
use, the presence or absence of defects, bug fixes, feature additions, replies 
to inquiries, or explanations of features.<br>I’m very sorry, but please use 
this product only if you understand these points.<br><br>#sorry, I can’t speak 
English, so I translate or paraphrase everything I read and write. Please 
understand that there may be some minor mistakes in the expressions.<br><br>

<strong>[<a name="Mainfunctions">Main functions</a>]</strong></p>
<p>1. Dynamic Campaign<br>2. Quick Misson&nbsp;</p>
<p>1.&nbsp;In Dynamic Campaign, you can select and set the following items.
	<br>Career<br>- Army (Red/Blue)<br>- Air Force *<br>- Rank<br>- PilotName<br>- Campaign (mission file for IL2DCE)<br>- Campaign Mode 
(Repeat/Progress/Random/…) &lt;- v0.7.2<br>- Air Group<br>- Filter display function 
for existing career list (Filter Army/Air 
Force/Campaign/StrictMode/Playabe/Aircraft &amp; Sort Logic) &lt;- v0.6.4 Update<br>- 
Strict Mode &lt;- v0.6.0<br>- Spawn Parked &lt;- v0.6.0<br>- Initial AirGroup Skill 
(system default or custom skills) 19 in total + user-defined (can be set in 
il2dce’s conf.ini file) &lt;- v0.6.0<br>- Progress 
(AnyTime/Daily/AnyDay/AnyDayAnyTime) &lt;- v0.6.0<br>- Battle start time range &lt;- 
v0.7.2
</p>
<p>2.&nbsp;The following items can be selected and set in Quick Mission.<br>- Campaign (mission file for IL2DCE)<br>- Army (Red/Blue)<br>- Air 
Force *<br>- Rank<br>- Air Group<br>- Skill (system default or custom skills) 19 
in total + user-defined (can be set in il2dce’s conf.ini file)<br>- Mission Type<br>- Flight (count &amp; size) &lt;- v0.5.4<br>- Formation &lt;- v0.5.5<br>- Spawn type 
[idle/Parked/AirStart(Altitude)]<br>- Spawn Speed<br>- Fuel % value (5% 
increments)<br>- Date &lt;- v0.7.2<br>- Time<br>- Weather<br>- Cloud Altitude</p>
<p>Items that can be selected and set commonly in 1. 2.<br>- Ability to convert and import existing mission files &amp; campaign &lt;- v0.7.2 
(campaign)<br>- Max Additional Air Operations [1-12]<br>- Max Additional Ground 
Operations [10-300]<br>- Random Air Group Spawn Location [Player/Friendly/Enemy]<br>- Automatically add Air Groups (this adds to Random if there are few AirGroups)<br>- Automatically Ground Groups / Stationary Units &lt;- v0.6.0　<br>- Keep nums of 
Groups/Units (Dynamic Spawn) &lt;- v0.7.0<br>- Time(Spawn delay) 15-1800[sec] 
[Friendly/Enemy]<br>- Auto re-Arm (bullets only) *Blizt Edition &lt;- v0.5.6<br>- Auto re-Fuel 
*Blizt Edition &lt;- 
v0.5.6<br>- Track Recording &lt;- v0.5.6<br>- AI Air Group Skill &lt;- v0.5.10<br>- 
Add AI Ship Skill &lt;- v0.6.0<br>- Add Random Ground units &lt;- v0.6.0<br>- Ground 
Unit Setting &lt;- v0.6.0<br>- Unit Nums &lt;- v0.6.0<br>- Convert Generic type &lt;- 
v0.6.0<br>- Save/Load general settings &lt;- v0.6.0<br>- Change map season (change 
map by date) &lt;- v0.7.2 (in ini file)<br></p>
<p>*Air Force<br>Red: Royal Air Force/Armee de l’air/United States Army Air 
Forces/Soviet Air Force/Air Force of Polish government-in-exile/Air Force of 
Czechoslovak government-in-exile/Royal Netherlands Air Force/Belgian Air 
Component<br>Blue: Lufutwaffe/Regia Aeronautica/Royal Hungarian Air Force/Royal 
Romanian Air Force/Finissh Air Force/Slovak Air Force/Bulgarian Air Force/Air 
Force of the Independent State of Croatia<br>*Mission files and configuration 
files must be compatible with your own extensions. Please refer to the included 
sample missions.</p>

<strong>[<a name="Samplemission">Sample mission</a>]<br><br>&nbsp;</strong>8 mission files 
(Original Version: 4 mission files)
<ol>
	<li>Adlerangriff – Royal Air Force/Lufutwaffe</li>
	<li>Cross v Round.Tobruk – *All Air Forces</li>
	<li>Isles of Doom.Tobruk – *Royal Air Force/Armee de l’air/United States 
	Army Air Forces/Lufutwaffe/Regia Aeronautica</li>
	<li>Kanalkampf – Royal Air Force/Lufutwaffe</li>
	<li>Steppe.Tobruk – *All Air Forces</li>
	<li>Supply Wars – Royal Air Force/Lufutwaffe/Regia Aeronautica</li>
	<li>Supply Wars.Tobruk – *Royal Air Force/Armee de l’air/United States Army 
	Air Forces/Lufutwaffe/Regia Aeronautica</li>
	<li>Transfer – Royal Air Force/Lufutwaffe (Sample of Multiple mission file &amp; 
	Map Change) &lt;- v0.7.2</li>
</ol>
*Requires Blitz &amp; Tobruk DLC<br><br>
<strong>[<a name="SystemRequirements">System Requirements</a>]<br><br></strong>I have not been able to confirm whether this will work in any environment, but I will 
describe the environment in which it actually worked.<br><br>OS:<br>&nbsp;[Blizt 
Edition]<br>&nbsp; 1. Windows 10 Home 
x64 (Development) latest official MS patch / Core i7-3770 &amp; GTX 1050 Ti<br>&nbsp; 
2. Windows 
11 Home (Test &amp; Play) latest official MS patch<br>&nbsp; *Software: IL-2 Sturmovik: 
Cliffs of Dover Blitz + DLC &#8211; English Langauage<br><br>&nbsp;[Original 
Edition]<br>&nbsp; 1. Windows 10 Home 
x64 (Development) latest official MS patch / Core i7-3770 &amp; GTX 1050 Ti<br>&nbsp; 
2. Windows 
11 Home (Test &amp; Play) latest official MS patch<br>&nbsp; 3. Windows 7 Home 
Premium x64 latest official MS patch<br>&nbsp; 4. Windows 7 Home Premium x86 
latest official MS patch<br>&nbsp;*Software: IL-2 Sturmovik: Cliffs of Dover + 
TFS latest patch<br>&nbsp;<br>Display 
Resolution: 1920×1080<br><br>

<strong>[<a name="Defaultinstalllocation">Default install location</a>]<br><br></strong>
[Blizt Edition] <br>Module: C:\Program Files 
(x86)\Steam\steamapps\common\IL-2 Sturmovik Cliffs of Dover Blitz\parts\IL2DCE<br>
conf.ini (Configuration file)<br><br>Logs: C:\Users\USERNAME\Documents\1C 
SoftClub\il-2 sturmovik cliffs of dover\missions\IL2DCE<br>il2dce.log (Errors, 
etc.)<br>Convert.log (Mission import)<br><br>Progress of each campaign, career, 
etc.: C:\Users\USERNAME\Documents\1C SoftClub\il-2 sturmovik cliffs of 
dover\mission\IL2DCE<br><br>*USERNAME: your windows user account name<br>*How 
to find settings value in the folder: To search, use the Windows findstr command 
or an editor that supports Grep, such as Notepad++.<br><br>*Default folder and 
file structure (Program Files)<br>C:\Program Files 
(x86)\Steam\steamapps\common\IL-2 Sturmovik Cliffs of Dover Blitz\AddIns<br>
IL2DCE.GameSingle.xml<br>IL2DCE.QuickMission.xml<br><br>C:\Program Files 
(x86)\Steam\steamapps\common\IL-2 Sturmovik Cliffs of Dover Blitz\parts\IL2DCE<br>
[DIR]Campaigns<br>conf.ini<br>IL2DCE.dll<br>IL2DCE.Game.dll<br>
IL2DCE.Mission.dll<br>IL2DCE.Pages.dll<br>LICENSE<br><br>

<strong>[<a name="CloDLog">CloD Log</a>]</strong><br>
C:\Users\USERNAME\Documents\1C SoftClub\il-2 sturmovik cliffs of dover\log.txt<br>
<br>

<strong>[<a name="ReportingBug">Reporting Bug</a>]</strong><br>
When reporting bug, please include the following 
information:<br>- CloD version<br>- IL2DCE version<br>- CloD language<br>- OS 
language (system locale)<br>- If you have customized the regional settings in 
the OS settings, those settings (date, time, calendar, numeric display settings, 
etc.)<br>- Log files (see the default installation location above)<br>- 
Information about the campaign or mission file where the bug occurred<br><br>
*Please include any files or images as evidence<br>*Even if you post an 
issue, if this information is not provided, I will likely ignore it, as we will 
not be able to stop development and allocate the time to investigate. I 
appreciate your understanding on this point.<br><br>

<strong>[Regarding <a name="Requests">feature requests</a>]</strong><br>
sorry, but I’m not currently accepting feature requests.<br>The features to be 
added and the content to be modified are decided based on information from past 
forum posts and new features, taking into account time costs and ease of 
implementation. Thank you for your understanding.<br><br>If you want your 
favorite functions or specifications, please use your time to customize it to 
your liking according to the AGPL (free of charge) or ask a specialist.<br>For 
currently supported Windows environments, anyone can customize it using command 
line and Notepad without installing anything.(I recommend using development 
tools).<br>Sorry, but I am not currently accepting requests from overseas, 
whether paid or free. (Laws and tax systems are different)<br>If it is C# using 
WPF in a Windows environment like this time, I recommend you contact the 
Microsoft support section, which is a specialist. <br><br>

<strong>[About the term “<a name="aboutDynamiccampaign">Dynamic campaign</a>” and the system]</strong><br>The original authors’ discussions on other forums regarding the 
Dynamic campaign can be found here. I respect the authors’ contributions and use 
them as is. Please note that I will not be discussing this matter. (*the 
original source code has been open for 14 years).<br>
<a href="http://forum.fulqrumpublishing.com/showthread.php?p=405610">http://forum.fulqrumpublishing.com/showthread.php?p=405610</a><br><br>

<strong>[<a name="Upcomingfeatures">Upcoming features</a>]</strong><br>
<a href="https://github.com/silkyskyj/il2dce/labels/enhancement">https://github.com/silkyskyj/il2dce/labels/enhancement</a><br><br>

<strong>[<a name="Relatedlinks">Related links</a>]<br></strong>A dynamic campaign engine &amp; Quick mission for IL-2 
Sturmovik: Cliffs of Dover Blitz + DLC, IL-2 Sturmovik: Cliffs of Dover<br><br>Official website: 
<a href="https://github.com/silkyskyj/il2dce">https://github.com/silkyskyj/il2dce</a><br>*The latest source code and change 
history are all publicly available.<br><br>Original: 
<a href="https://github.com/il2dce/il2dce">https://github.com/il2dce/il2dce</a> (
<a href="https://code.google.com/archive/p/il2dce/">https://code.google.com/archive/p/il2dce/</a> )
<br>Install: 
<a href="https://code.google.com/archive/p/il2dce/wikis/Install_Instructions.wiki">https://code.google.com/archive/p/il2dce/wikis/Install_Instructions.wiki</a> (+ 
Blitz edition: 
<a href="https://forum.il2sturmovik.com/topic/90336-as-a-qmb-is-currently-wip-lets-discuss-what-it-needs-to-be-successful/#findComment-1340096">https://forum.il2sturmovik.com/topic/90336-as-a-qmb-is-currently-wip-lets-discuss-what-it-needs-to-be-successful/#findComment-1340096</a> 
)<br>Campaign Creation Instructions: 
<a href="https://code.google.com/archive/p/il2dce/wikis/Campaign_Creation_Instructions.wiki">https://code.google.com/archive/p/il2dce/wikis/Campaign_Creation_Instructions.wiki</a><br><br>
<hr>IL2DCE [Forked by silkysky]<br>Copyright &copy; Stefan Rothdach 2011- &amp; 
silkysky 2025-<br>silkysky <a href="https://github.com/silkyskyj/il2dce">https://github.com/silkyskyj/il2dce</a><br>Stefan 
Rothdach <a href="https://github.com/il2dce/il2dce">https://github.com/il2dce/il2dce</a> (
<a href="https://code.google.com/archive/p/il2dce/">https://code.google.com/archive/p/il2dce/</a> )
</body>
</html>