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
> Overmap 좌표가 z축이 변경 될 대의 좌표와 다를 때 대화 가능 여부.

> * 테스트 결과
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