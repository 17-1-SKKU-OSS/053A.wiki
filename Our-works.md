## Chosen Issue
* Talk to people at an other Z-level


## Steps
* Find the condition when the given problem occurs.
* Test all the possible cases to find out the main point to fix.
* Discuss the way to fix the problem.


## Test
> * NPC와 대화 가능 범위
> 1) 시야 범위 내에 있어야함 (벽으로 가로막히면 대화 불가능, 하지만 창문 등으로 시야 범위에 존재할 경우 대화 가능)
> 2) 하지만 시야 범위 밖에 있어도 z레벨이 다를 경우 대화가 가능.

> * 가능성
> 1) 좌표 설정 기능 : 시야 범위 설정에 z값을 계산하지 않아 z값이 달라도 x,y에 따라 시야 범위로 인식이 될 경우.
> 2) 실제 npc의 상대 위치 계산시 x, y 값에 대한 시야 범위 계산식은 존재하지만 z는 별도의 계산이 이루어지지 않음.
> 3) 월드맵 상의 모든 필드는 x, y, z의 3개 축으로 구성이 되어있음. (서로 다른 층에 대하여 별도의 x, y 좌표 부여하는 형태가 아님)

> * 테스트 과정

![](http://i.imgur.com/f2IpyJG.png)
> 시야에 NPC가 들어왔을 때 대화 가능 여부.

![](http://i.imgur.com/byZVFU8.png)
> 시야에 NPC가 들어오지 않았을 때 대화 가능 여부.

![](http://i.imgur.com/jgWT1DG.png)
![](http://i.imgur.com/CPiJdpX.png)
> Overmap 좌표가 z축이 변경 될 때의 좌표와 동일할 때 대화 가능 여부.

![](http://i.imgur.com/skmx9wn.png)
![](http://i.imgur.com/AsT6689.png)
> Overmap 좌표가 z축이 변경 될 때의 좌표와 다를 때 대화 가능 여부.

## Test Result
> 1) 실제 z값에 관계없이(위치한 층에 관계없이) 대화가 성립이 되는지 여부.  
>    1) 월드맵 생성시 Experimental Z-level 옵션 설정시 대화 성립.
>    2) 해당 옵션 비활성화시 z 좌표값은 동일하게 인식하나, 대화는 불가능.
>    3) 해당 옵션은 현재 설정이 완료되지 않았고, 게임 성능 저하의 가능성이 있다는 경고만 나옴.
> 2) 벽 너머로 대화가 되는지 여부 (시야 범위 조건)  
>    1) 창문 등으로 object에 의해 막혀있지만 시야 범위에 들어오면 대화가 되는지 여부 - 성립!
>    2) 창문에서 한 걸음만 이동하여도 시야가 보이지 않으며, 이 때는 대화가 성립하지 않음.
>    3) 대화 성립 여부에 대한 인게임 테스트 및 코드 분석을 통해서도, 현 시점의 시야 범위를 기준으로 설정된다는 것을 파악.
> 3) 현재 NPC와 대화 성립 조건
>    1) 거리 계산 : line.cpp의 rl_dist 함수를 통해 계산. 호출 시점에 따라 z값을 0으로 무시하거나, 혹은 x, y와 동일하게 가중치 없이 유클리드 계산함.
>    2) 장애물 판단 : map.cpp의 valid_move를 통해 계산함. creature.cpp의 creature::sees 함수에서 호출되며, z레벨이 같을 때 passable을 통해 계산. z레벨이 다른 경우 옵션 zlevels의 활성화 여부에 따라 invalid로 처리하거나, up_p, down_p 로 case를 분리하여 계산.
> 4) 주인공 입장에서의 시야 범위 계산 방식


## Conclusion
> * 장기적인 관점
> 1) 현재 대화 성립 및 npc가 아닌 creature에 대한 sound 측정 방식이 모두 시야 범위에 의존하고 있음.
>    1) 별도의 변수 및 함수를 설정할 필요성이 있음.
>    2) sound_path_finding 방식에 대한 설정 및 재질 및 거리에 대한 sound 감소 효과 설정의 필요성이 있음.
> 2) 대화 시도 성립과 소리 인식 영역이 서로 다른 문제인지 판단할 필요가 있음.
>    1) NPC에 대한 대화 시도는 시야 범위 내에 NPC가 존재할 때만 가능, 이라 하여도 큰 무리가 없음.
>    2) 대화 시도는 대상에 대한 인지를 전제로 할 뿐, 소리가 닿는 영역의 존재 여부는 중요치 않음. 이 때 인지 가능성을 시야 범위 조건으로 설정하는 것은 게임 환경에서 현실적인 조건이라고 볼 수 있음.
>    3) 하지만 YELL 등의 행동을 통한 비 NPC creature, hordes의 어그로 관리와 같은 경우 소리가 닿는 영역에 대한 새로운 조건 설정이 필요.
>
> * 단기적인 관점
> 1) 시야 범위가 밖에 대한 대화 시도가 성립하지 않는 것에 기초하여, z레벨이 다를 경우 시야 범위 바깥으로 인식하도록 설정
>    1) player.cpp 의 player::sees 함수에서 if(critter.is_npc() && critter.posz()!=posz()) return false; 구문을 추가하여 z레벨이 다를 때 시야 범위 바깥으로 인식하게 만들기
>    2) 해당 함수를 추가하여 다른 z레벨에 대한 hard restriction을 적용하였음.  
>    3) Pull-request 시도.

## Pull-request 시도 결과
### Pull-request 주소
> https://github.com/CleverRaven/Cataclysm-DDA/pull/21218

### Pull-request comment
> it is a simple solution that makes player cannot see NPC when z-coordinate is different,  
considering player can talk to NPC when player can see him.  

> This may be a makeshift solution, so anytime the better solution came out, ( e.g. the sound path finding   algorithm in #20811 ) it can be replaced.

> 이 수정 사항은 플레이어가 NPC를 볼 수 있을때 대화를 걸 수 있음을 고려하여, z축이 다르면 플레이어가 NPC를 볼 수 없게 만드는 간단한 해결책 입니다.

> 이건 임시적인 해결책이 될 수 있고, 그러므로 더 나은 해결책이 나오면 언제든지 대체 될 수 있을 것 입니다. ( 예를 들어, #20811에서 설명된 소리 길 찾기 알고리즘)

### Contributor의 피드백
* 원문  
> If you want to special case it like that, special case it in the talk function.  
Making NPCs invisible while not on eye level despite monsters and terrain being visible will introduce many more oddities.

* 의미
> If you want to special case it like that, special case it in the talk function.

> Player::sees 항목이 아닌 대화 함수 내에서 수정을 가하라는 뜻으로 해석됨.

> Making NPCs invisible while not on eye level despite monsters and terrain being visible will introduce many more oddities.

> 그렇지 않고 Player::sees 항목에서 수정을 가한다면, z축이 다른 몬스터와 지형은 보이면서, z축이 다른 NPC는 보이지 않는 것이 괴상함을 불러 일으킬 수 있다.