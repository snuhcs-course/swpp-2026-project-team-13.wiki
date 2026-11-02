# Daily Standup Meeting Log

### 2026-10-26

👤 **조정현**
- ✅ Yesterday: iteration 2 완료, 시험 모드까지 구현
- 🔧 Today: iteration 3 구현 범위 회의
- ⚠️ Blockers: X

👤 **홍승재**
- ✅ Yesterday: iteration 2 마무리
- 🔧 Today: iteration 3 kickoff meeting
- ⚠️ Blockers: none

### 2026-10-27

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday: Iteration 3 kickoff meeting
- 🔧 Today: too busy...
- ⚠️ Blockers: none

### 2026-10-28

👤 **조정현**
- ✅ Yesterday: 
- 🔧 Today: 실제 연습문제 대량 채보(The Trained Ear, 고난도 청음), 악보 feature 추출
- ⚠️ Blockers: 실제 시험과 구분하기 어려울 정도로 생성하기 위해서 어떻게 해야 할까

👤 **홍승재**
- ✅ Yesterday: none
- 🔧 Today: login feature 구현 시작
- ⚠️ Blockers: none

### 2026-10-29

👤 **조정현**
- ✅ Yesterday: 연습문제 채보, 
- 🔧 Today: 고난도 청음 mp3파일 xml로 변환(gpt) 후 검증 및 수정, 미니게임 '멜로디 런' 초안 구현, 악보 feature 추출 아이디어 모으기
- ⚠️ Blockers: 마음에 안든다 ㅠㅠ 청음 악보만 보고 난이도를 판단할 수 있는 방법이 뭐가 있을까? 내일 다시 알아보도록 하자, 다음엔 feature부터 이어서 작업 
                / 미니게임 난이도가 너무 들쑥날쑥인데 배치를 어떻게할까? 태그 문제를 먼저 해결해야 한다
                / 미니게임 조금 수정하고 나니까 생각보다 나쁘지않긴함. 문제 배치 문제는 남아있음. 메모리는 기억력 향상 훈련, 그루브는 한마디 듣고 바로 쓰는 리듬감을 키우기 좋은거같다 
                / 수정할 사항: 메모리 모드에서도 마지막 예비박 직후 정박에는 음 제대로 입력되도록 수정, 미니게임에 적용된 피아노 소리 좋은데 시험모드에서도 적용, 
                               시험모드에 문제 추가하기

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-10-30

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-10-31

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today: 문제은행 보충(고난도 청음, 중난도 문제 추가, 쉬운 외국 자료들, 클래식 멜로디), 문제 음색 개선
- ⚠️ Blockers: todo: 지우개 사용성 개선, 정답 악보 문제긴 한데 줄 바뀔때 전마디 임시표는 안해줘도됨(AI 피드백이 잘못됨), 20초 대기시간 스킵 가능하도록 수정

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-01

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today: 악보 feature(태그) 항목 확정, 메인화면 만들고 exam/practice 구분, 대기시간 스킵 구현, 브람스 악보 추가
- ⚠️ Blockers: 미니게임 아이디어: 도저히 아무리 들어도 안들리는 어려운 마디가 있다. 이런거는 근데 속도를 늦춰서 천천히 들으면 들리는 경우가 많다.
                               사용자가 이전에 틀렸던 마디라던지, 새로운 어려운 마디라던지 하나를 가지고 그 마디를 0.5배속처럼 느리게 재생하고, 
                                또 마디를 박 단위로 분해하던가 하기도 해서, 아예 못 듣는 마디를 divide and conquer하는 느낌으로 자연스럽게 연습시킬 수 있다면
                                 좋을 것 같다. 자연스럽게 잘 만들어야 할 것 같다.
                클래식 문제는 말러&프로코피예프 업데이트 예정! 브람스 문제는 템포 xml악보대로 수정 필요

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-02

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-03

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today: 리듬 청음 연습 미니게임
게임 이름은 미정
리듬 청음 게임이다. 실제 청음 문제 중 2마디를 듣고, 해당하는 리듬을 보기에서 박 단위로 골라 완성해야 한다. 
화면의 상단에 2마디의 빈 리듬 악보가 표시된다.
박자표에 맞는 예비박이 한 마디 나온 후, 2마디 음원이 나온다. 음원은 리듬만 나오는 것이 아니라 실제 청음 문제 데이터베이스에서 가져온다.
화면의 하단에는 리듬 조각이 6개(미정) 제시된다. 리듬의 단위는 한 박 길이다.(4/4박자와 3/4박자는 4분음표, 6/8박자는 점사분음표. 다른 박자들은 적절히 선택해야함)
음원이 나오는 중이든 후든 언제든지 악보에 박을 채울 수 있고 그 방법은 2가지다. 
1. 리듬 조각을 탭해서 악보에 순서대로 넣을 수 있다. 비어 있는 가장 이른 박에 들어간다.
2. 리듬 조각을 드래그 앤 드랍해서 원하는 박에 채울 수 있다. 리듬 조각을 들었을 때 퍼즐 조각처럼 약간 두께감이 있으면 좋겠다.
박 사이에 타이를 넣는 방법은
1. 타이 버튼을 누르고 리듬 조각을 탭하면, 새로 들어갈 리듬의 첫 음이 이전 칸의 마지막 음과 타이로 연결된다.
2. 이미 들어간 리듬끼리 타이로 연결하고 싶은 경우 두 박 사이를 살짝 슬라이드하거나 타이를 그리듯이 곡선으로 이으면 만들어진다.
악보에 들어간 리듬 조각을 삭제하는 방법은, 그 조각을 터치하면 된다. 만약 그 리듬과 연결된 타이가 양옆 중에 있으면 함께 삭제되어야 한다.
악보에 들어간 타이를 삭제하는 방법은 그 타이를 터치하면 된다.
리듬과 타이 중 어떤 것을 삭제하고 싶으냐를 구분하기 위해, 터치 영역이 적절해야 한다.

다시 듣기 버튼을 누르면 예비박과 함께 2마디가 다시 재생된다.
2마디를 모두 채운 후 제출 버튼을 누른다. 리듬이 정확하다면 다음 문제로 넘어간다. 문제는 5개(미정)정도 있고, 진행 상황은 최상단에 위치한 바를 1문제를 풀 때마다 오른쪽으로 채우는 식으로 알 수 있다.
리듬이 틀린 부분이 있다면 틀렸다는 사실을 사용자에게 알린다. 정답은 초록색, 오답은 빨간색을 사용하되 너무 불쾌하지 않으면서 직관적으로 알아서 디자인하라.

문제 구성은, 문제 데이터베이스에서 가져온다. feature을 이용하거나 해서 리듬의 어려운 정도를 수치화한다. 맞춤형 문제를 제공하는 것은 추후에 개선해야 한다.
이번 초안에서는 일단 리듬 문제 풀을 다양한 난이도로, 균형있게, 많이 구성하고, 문제가 나올 때 난이도를 수치로 표시한다(데모버전)


- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-04

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-05

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-06

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-07

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-08

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-09

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-10

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-11

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-12

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-13

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-14

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-15

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-16

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-17

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-18

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-19

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-20

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-21

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-22

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-23

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-24

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-25

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-26

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-27

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-28

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-29

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-11-30

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-01

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-02

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-03

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-04

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-05

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-06

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-07

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-08

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-09

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-10

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-11

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-12

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-13

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-14

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

### 2026-12-15

👤 **조정현**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:

👤 **홍승재**
- ✅ Yesterday:
- 🔧 Today:
- ⚠️ Blockers:
