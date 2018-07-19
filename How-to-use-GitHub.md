This document is for GitHub beginners.  
Let's take a look at What GitHub is, Why people use this, and How to use this.

# What is GitHub?
## Git vs GitHub

> Git is a **version control system** for tracking changes in computer files and coordinating work on those files among multiple people. (wikipedia)

> GitHub Inc. is a **web-based hosting service** for version control using Git. (wikipedia)

In Short, Git is language(or system) and GitHub is platform.

# Why we use GitHub?
## Why we use Git?
### What is version control and Why we need this?
코드를 짜면서, 기능을 차례로 구현하다 보면 오류가 났을 때 새로 짠 코드를 지워버리고 전 상태로 돌아가려 할 때가 종종 있다.
하지만, 아무리 독립적으로 코드를 구현한다고 해도, 새로 짠 코드가 어디부터 어디까지인지 파악하는 일은 생각보다 쉽지 않고, 
설상가상으로 코드가 모듈화가 잘 되어 있지 않는 경우에는, 어디서 오류가 났는지 파악하는 것도 어려워진다.  


이 때 필요한 것이 바로 version control이다.  

어릴 때 부터 컴퓨터로 문서 작성을 해 왔던 우리는 아마 본능적으로 버전 컨트롤의 경험을 가지고 있을 것이다. 컴퓨터가 갑자기 죽으면서, 써놓았던 보고서를 몽땅 날려본 경험이 있는 사람은 워드를 쓸 때마다 습관적으로 save버튼을 누른다. 이 역시 버전 컨트롤의 한 경우다. 가장 update된 version의 문서를 유지시켜주는 것이다.  

대학에 와서 팀플을 하며, 피피티를 만들어본 사람도 역시 버전 컨트롤의 경험이 익숙할 것이다. 팀원들과 함께 ppt파트를 분배해서 '4조 최종 보고서 - 유경파트.ppt', '4조 최종 보고서 - 영호파트.ppt', '4조 최종 보고서 - 범준파트.ppt'를 만들고, 이를 모두 합쳐서 '4조 최종 보고서(합본).ppt'를 만들었던 경험, 교수님께 제출할 최종 보고서를 만들기까지 '4조 최종 보고서.ppt', '4조 최종보고서-2.ppt', '4조 진짜 최종보고서.ppt', '4조 진짜 진짜 최종보고서.ppt', '4조 진짜 진짜 최종보고서-2.ppt', '4조 제발 마지막 보고서.ppt' 이러한 이름을 가진 피피티들을 수없이 양산해본 경험이 있다면 우리가 의식하진 못했지만 자연스럽게 version control을 하고 있었던 것이다.  

![](https://idoc.co.in/application/public/assets/6/images/version-control.png)
  

이렇게 우리는 본능적으로, 자연스럽게, 정해진 체계없이 버전 컨트롤을 해온 경험이 있다. 하지만 문서 작성이나 피피티 작성과는 달리 코딩은 조금 더 체계적인 버전 컨트롤의 필요성이 대두된다. 일일이 눈으로 비교해가며 달라진 부분을 찾는 것이 매우 어려운데다, 앞서 말했듯이 어디를 고쳐야 하는지, 즉 어느 코드가 오류인지 체계적인 버전 컨트롤이 없이는 파악이 어렵다.  

또한, 대부분의 경우 협업을 통해서 프로젝트를 진행하는 만큼, 각자가 non-linear하게 코드를 develop하기 위해서는 버전 컨트롤은 거의 필수불가결한 요소이다. 두 명이 같이 협업을 할 시, 누구의 코드를 먼저 update할 지, 각자 짠 코드가 겹치거나 conflict가 발생할 시 이를 어떻게 merge할지 등 협업시에는 생각보다 많은 요소들이 고려되어야 한다. 그런데 이런 version control의 모든 것들을 가장 체계적으로 제공하는 시스템이 바로 git이고, 이러한 git의 기능을 가장 잘 지원해주는 플랫폼이 github이다.  

지금까지 버전 컨트롤의 필요성, git을 사용하는 이유, github을 사용하는 이유에 대해서 간단하게 살펴보았다.  

아래에는 내가 생각하는 git의 장점들을 간단히 정리해놓았다.
#### 1. 프로젝트의 진행상황을 파악하기 쉽다. (stream of snapshot)
#### 2. 오류가 나도 어떤 피해 없이 오류가 나기 전 상태로 복구할 수 있다.
#### 3. 협업이 쉬워진다
#### 4. 대부분의 작업 및 연산이 로컬에서 이루어진다. 
#### (DVCS: 중앙 서버에 있는 코드를 개발자 각자의 로컬 컴퓨터에 복사한 후, 복사된 프로젝트를 가지고 작업하고 서버에 업로드한다.)

출처: http://skyfall.tistory.com/1 [Youngjoo's Skyfall])
Generally, no information is needed from another computer on your network (Git-scm.com)  

# How to use GitHub
## 기본개념
> Reference: https://nolboo.kim/blog/2013/10/06/github-for-beginner  

**저장소(Repository)**: 프로젝트가 거주(live)할 수 있는 디렉토리나 저장 공간. 깃허브 사용자는 종종 “repo”로 줄여서 사용한다. 당신의 컴퓨터 안의 로컬 폴더가 될 수도 있고, 깃허브나 다른 온라인 호스트의 저장 공간이 될 수도 있다. 저장소 안에 코드 화일, 텍스트 화일, 이미지 화일을 저장하고, 이름붙일 수 있다.

**커밋(Commit)**: 깃에게 파워를 주는 명령이다. 커밋하면, 그 시점의 당신의 저장소의 “스냅샷”을 찍어, 프로젝트를 이전의 어떠한 상태로든 재평가하거나 복원할 수 있는 체크포인트를 가질 수 있다.

**브랜치(Branch)**: 여러 명이 하나의 프로젝트에서 깃 없이 작업하는 것이 얼마나 혼란스러울 것인가? 일반적으로, 작업자들은 메인 프로젝트의 브랜치를 따와서(branch off), 자신이 변경하고 싶은 자신만의 버전을 만든다. 작업을 끝낸 후, 프로젝트의 메인 디렉토리인 “master”에 브랜치를 다시 “Merge”한다.

## Git 사용법
> Reference: http://dogfeet.github.io/articles/2011/a-successful-git-branching-model.html  
![](http://dogfeet.github.io/articles/2011/a-successful-git-branching-model/centr-decentr.png)


이 브랜치 모델에는 중앙 저장소가 하나 필요하다. 사람들이 중앙에 두고 공유하는, 의미상으로 "진짜" 중앙 저장소 말이다. Git은 DVCS라서 본질적으로 모든 저장소가 같다. 중앙 저장소라고 해서 금칠 돼 있는 것이 아니다. 이 중앙 저장소를 origin으로 추가한다. Git을 사용하는 사람에게는 origin이라는 이름이 매우 친근하다.

개발자 모두 origin에 push/pull할 수 있지만, 중앙집중식에서는 모든 개발자가 다른 모듈 팀에서 수정한 것까지도 pull해야 한다. 예를 들어 혼자 하기 어려운 기능은 둘, 셋이서 함께 개발하고 나서 origin에 push해야 한다. 개발 중인 것을 origin에 push하지 않는다. 이 그림에서 Alice와 Bob, Alice와 David, Clair와 David은 각각 팀을 만들었다:

이것을 Git 언어로 풀어보면 Alice는 자신의 저장소에 Bob의 저장소를 bob이라는 이름으로 추가한다는 것을 말한다. 나머지 팀원과 팀도 모두 똑같이 한다.

## GitHub 기본 기능  
> Reference: https://www.zerocho.com/category/Git/post/581042fdcae2d100152ceae6   
https://github.com/tlsqlfhdnsdl/testGit/wiki/How-to-use-GitHub/_edit  
이게 새로 만든 저장소의 모습입니다. 위에 보면 [이름]/gitExample으로 저장소의 이름이 나와 있고, 오른쪽에는 Watch, Star, Fork가 있습니다. Watch는 이 저장소에 변화가 있을 때 알림이 오게 설정하는 거고, Star은 페이스북 좋아요 같은 기능이라고 보시면 됩니다. Fork는 남의 저장소를 복사하여 내 저장소에 붙여넣기하는 기능입니다.

밑에는 Code, Issues, Pull request(PR), Projects, Wiki, Pulse, Graph, Settings가 있는데 가장 많이 쓰이는 것은 앞의 세 가지입니다. Code는 현재 저장된 코드를 보여주고, Issues는 남들이 자기 저장소를 쓰는데 문제가 생길 경우 문제를 제기하는 공간입니다. 그리고 PR은 남들이 코드를 직접 수정해서 올려주는 곳입니다. PR을 통해서 남의 코드에 기여할 수도 있고 기여받을 수도 있습니다.


## Git 명령어
> Reference: https://nolboo.kim/blog/2013/10/06/github-for-beginner  
  
**git init**: 깃 저장소를 초기화한다. 저장소나 디렉토리 안에서 이 명령을 실행하기 전까지는 그냥 일반 폴더이다. 이것을 입력한 후에야 추가적인 깃 명령어들을 줄 수 있다.

**git config**: “configure”의 준말, 처음에 깃을 설정할 때 가장 유용하다.

**git help**: 명령어를 잊어버렸다? 커맨드 라인에 이걸 타이핑하면 21개의 가장 많이 사용하는 깃 명령어들이 나타난다. 좀 더 자세하게 “git help init”이나 다른 용어를 타이핑하여 특정 깃 명령어를 사용하고 설정하는 법을 이해할 수도 있다.

**git status**: 저장소 상태를 체크. 어떤 화일이 저장소 안에 있는지, 커밋이 필요한 변경사항이 있는지, 현재 저장소의 어떤 브랜치에서 작업하고 있는지 등을 볼 수 있다.

**git add**: 이 명령이 저장소에 새 파일들을 추가하진 않는다. 대신, 깃이 새 파일들을 지켜보게 한다. 파일을 추가하면, 깃의 저장소 “스냅샷”에 포함된다.

**git commit**: 깃의 가장 중요한 명령어. 어떤 변경사항이라도 만든 후, 저장소의 “스냅샷”을 찍기 위해 이것을 입력한다. 보통 “git commit -m “Message hear.” 형식으로 사용한다. -m은 명령어의 그 다음 부분을 메시지로 읽어야 한다는 것을 말한다. 

**git branch**: 여러 협업자와 작업하고 자신만의 변경을 원한다? 이 명령어는 새로운 브랜치를 만들고, 자신만의 변경사항과 화일 추가 등의 커밋 타임라인을 만든다. 당신의 제목이 명령어 다음에 온다. 새 브랜치를 “cats”로 부르고 싶으면, git branch cats를 타이핑한다.

**git checkout**: 글자 그대로, 현재 위치하고 있지 않은 저장소를 “체크아웃”할 수 있다. 이것은 체크하길 원하는 저장소로 옮겨가게 해주는 탐색 명령이다. master 브랜치를 들여다 보고 싶으면, git checkout master를 사용할 수 있고, git checkout cats로 또 다른 브랜치를 들여다 볼 수 있다.

**git merge**: 브랜치에서 작업을 끝내고, 모든 협업자가 볼 수 있는 master 브랜치로 병합할 수 있다. git merge cats는 “cats” 브랜치에서 만든 모든 변경사항을 master로 추가한다.

**git push**: 로컬 컴퓨터에서 작업하고 당신의 커밋을 깃허브에서 원격저장소(온라인)로도 볼 수 있기를 원한다면, 이 명령어로 깃허브에 변경사항을 “push”한다. 

**git pull**: 로컬 컴퓨터에서 작업할 때, 작업하고 있는 저장소의 최신 버전을 원하면, 이 명령어로 깃허브로부터 변경사항을 다운로드한다(“pull”). git pull은 다른 사람이 PR을 통해서 코드를 업데이트했거나, 아니면 Github를 통해서 commit했을 때(Github를 통해서도 간단한 commit을 할 수 있습니다) 그 내용을 클라이언트로 내려받는 명령어입니다.  


### Git Command를 활용한 실습
1. local에서 디렉토리를 만든다.  
`mkdir <~>`  

2. 원하는 디렉토리에서 git을 시작한다.  
`git init`  

3. git을 설정한다.  
`git config <~>  
git config --list
vi ~/.gitconfig`  

4. local과 remote repository(origin)를 연결한다.  
local과 remote repo의 연결만 함  
`git remote add (<option>) <name> <url>`  
local과 remote repo의 연결과 함께 remote repo의 내용도 가져옴  
`git clone <url>`  
_remote의 name과 default branch name은 관습적으로 각각 origin과 master다._  

5. branch를 확인한다.
`git branch`  
branch를 만든다.  
`git branch <~>`  
branch를 삭제한다.  
`git branch -d <~>`  

6. branch간 이동한다.  
`git checkout <~>`  
remote repo의 branch를 local repo branch에 넣는다.  
`git checkout -b <local repo name> <remote repo name>`  
remote repo의 이름 그대로 local branch를 생성한다.  
`git checkout -t <remote repo name>`  

7. 현재 상태를 확인한다.  
`git status`  
`git log`  

8. 변화된 파일을 local에 올린다.  
`git add ~.c` `git add ~.txt`  
모든 txt파일을 올린다.  
`git add "*.txt"`  
모든 변화를 반영한다.  
`git add .`  

9. 로컬에 올린 파일에 대한 comment를 작성한다.  
`git commit -m "~"`  
_m은 message를 의미_  

10. 변경사항을 remote repo.에 올린다.  
`git push`  
변경사항을 강제로 올려 덮어쓴다.   
`git push -f`   
remote repo. 내 특정 branch로 이동하게 설정한다.   
`git push --set-upstream <~>`  

11. remote repo.의 내용을 가져온다.   
`git pull origin master`   
_git clone은 repository 전체를 가져오고, git pull은 내용만 가져온다_  

12. 변화된 점을 확인한다.  
`git diff HEAD`  
_HEAD는 most recent commit을 의미한다_  

13. merge한다.  
A branch에서 B branch로 merge하려고 할 때  
`git merge B`  

## Git branching 전략
> Reference: http://dogfeet.github.io/articles/2011/a-successful-git-branching-model.html  
![](http://dogfeet.github.io/articles/2011/a-successful-git-branching-model/git-branching-model.png)     
**master**: 먼저 배포했거나 곧 배포할(production-ready) 코드는 origin/master에 두고 관리한다. 공식적 release.  
**develop**: 그리고 다음에 배포할 것을 개발하는 코드는 origin/develop에 두고 관리한다.  
develop branch의 코드가 안정되고 배포할 준비가 되면 곧 master로 merge하고 배포 버전으로 태그를 단다.
**feature**: feature 브랜치(토픽 브랜치라고도 부른다)는 다음, 아니면 다다음, 어쨌든 조만간에 배포할 기능을 개발하는 브랜치다. 기능을 개발하기 시작할 때에는 사실 언제 배포할 수 있는지 알 수 없다. feature 브랜치는 그 기능을 다 완성할 때까지 유지하고 다 완성되면 develop 브랜치로 merge한다. 다음 배포에 확실히 넣을 거라고 판단될 때 merge하고 결과가 실망스러우면 아예 버린다.  
feature 브랜치는 보통 개발자 저장소에만 있는 브랜치고 origin에는 push하지 않는다.

갈라져 나온 브랜치: develop
다시 merge할 브랜치: develop

**release**: release 브랜치는 제품 배포를 준비하는 브랜치이다. 이 브랜치가 화룡이 승천할 수 있도록 점정하는 곳이다. 배포하는 데 필요한 버전 넘버, 빌드 일정 등의 메타데이터를 준비하고 사소한 버그도 잡는다. 이런 일을 release 브랜치에서 함으로써 develop 브랜치는 다음에 배포할 때 추가할 기능에 집중할 수 있다.  
develop 브랜치가 배포할 수 있는 상태에 다다랐을 때 release 브랜치를 만드는 것이 중요하다. 이때, 배포해야 하는 기능이 모두 develop 브랜치에 merge돼 있어야 하고 이번에 배포하지 않을 기능은 release 브랜치를 만들 때까지 기다려야 한다.  
release 브랜치를 만든다는 것은 이제 배포 버전을 부여하겠다는 것을 의미한다. 그때까지 develop 브랜치가 다음 배포가 어떤 모습일지 보여주지만, 아직 깨끗하게 정리된 상태가 아니다. 최종적으로 release 브랜치를 만들어 '0.1', '0.3' 같은 버전 넘버 붙을 때까지는 "진짜" 배포라고 할 수 없다. 그러니까 release 브랜치를 만들기로 하는 것이 버전 넘버를 새로 부여하기로 하는 것을 의미한다. 이것은 규칙이다.  

갈라져 나온 브랜치: develop
다시 merge할 브랜치: develop, master  

**hotfix**: 미리 계획을 세워두지 않는다는 점만 빼면 hotfix 브랜치도 새로운 배포를 준비하는 것이기 때문에 release 브랜치와 비슷하다. 이것은 이미 배포한 운영 버전에 생긴 문제를 해결하기 위해 만든다. 운영 버전에 생긴 치명적인 버그는 즉시 해결해야 하기 때문에 문제가 생기면 master 브랜치에 만들어 둔 tag로부터 hotfix 브랜치를 만든다. 그리고 버그를 잡는 사람이 일하는 동안에도 다른 사람들은 develop 브랜치에서 하던 일을 계속 할 수 있다.

갈라져 나온 브랜치: master
다시 merge할 브랜치: develop, master

