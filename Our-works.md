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

> * 테스트 포인트
> 1) 실제 z값에 관계없이(위치한 층에 관계없이) 대화가 성립이 되는지 여부.
> 2) 벽 너머로 대화가 되는지 여부 (시야 범위 조건)  
>    1) 창문 등으로 object에 의해 막혀있지만 시야 범위에 들어오면 대화가 되는지 여부 - 성립!
> 3) 주인공 입장에서의 시야 범위 계산 방식


## Conclusion