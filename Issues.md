# Projects on Cataclysm-DDA

## Our goal
> * There are plenty of projects and sub-issues on Cataclysm-DDA  
> * Our goal is to find out at least one issue that we can work on, and try to figure out the solution

## Projects
> * CDDA UI Revamp  
> A project with the following goals:  
> 1) Consolidate all UI related code in one area to help improve consistency  
> 2) Make an "Active Context" system  

> * Translation Issues  
Updated on Mar 27  
Issues that prevent translators from being able to translate aspects of the game, or prevent the game from displaying translated text properly.  

> * NPC overmap activity  
Updated on Mar 22  
For NPCs to seem alive, they must be able to act outside the bubble.  

> * Bionic slot system  
Updated 8 days ago  
In order to have something resembling balance, bionics need to be limited by some sort of slot system. An initial bionic slot system is implemented, but it is not ready to be enabled for the mainline.  

> * Practice makes Perfect  
Updated on Mar 6  
This is a set of features that would overhaul how non-crafting skill gain is handled, by replacing training against live targets with scripted training activities.  
Details outlined in http://smf.cataclysmdda.com/index.php?topic=3728  

> * Hordes  
Updated 21 days ago  
Overhaul for zombies moving around at overmap scale. The goal is for zombies moving around on the overmap to be the same as zombies moving around in the reality bubble, just faster since there are a lot more of them.  

> * 0.D Release  
Updated 9 days ago  
Burn down blocker bugs and release 0.D Issues roughly bucketed by difficulty, I plan on tackling the more difficult ones first, so other people will have a chance to tackle the others.  

## 0.D Release

### Easy issues
> https://github.com/CleverRaven/Cataclysm-DDA/projects/2  
0.D Release를 위한 bug fix 중 easy issues에 대한 정리 내용 

> * CleverRaven/Cataclysm-DDA#20811  
Talk to people at an other Z-level  
현재 플레이어와 다른 z축 좌표에 위치한 (= 다른 층에 있는) NPC와 대화할 수 있는 것이 현실적이지 않음을 지적한 이슈.  

> * CleverRaven/Cataclysm-DDA#14123  
Add noise reduction between experimental z-level floors  
Z축 좌표가 다른 곳에서 들리는 소음이 작아져야함을 지적한 이슈.  

> * CleverRaven/Cataclysm-DDA#20400  
boarding up half-smashed window results in fixed window instead of boarded up  
반 깨진 창문을 보강하였을 때 생기는 문제.  

> * CleverRaven/Cataclysm-DDA#17761  
Cancelling shot with Bow stores arrow in inventory instead of Quiver  
활을 장전했다가 풀었을 때 화살집에 화살이 들어가는게 아닌 일반 인벤토리로 들어가는 버그.  

> * CleverRaven/Cataclysm-DDA#19977  
Hostile NPCs can see (and shoot) you at all times in the dark  
적대적인 NPC가 어두운 곳에서 플레이어를 인식 하는 문제.  
(다른 나이트 비전이나 높은 인지 능력이 없음에도 불구하고.)  

> * CleverRaven/Cataclysm-DDA#20718  
Excessive waste when chopping trees or logs to planks.  
통나무를 해체했을때 너무 많은 목재가 나오는 문제.  
목재 수량은 건축 스킬이나 사용하는 도구에 의하여 달라져야 한다.  
현재 나오는 분량은 70개 정도이나, 추후 최대 30개로 수정.  