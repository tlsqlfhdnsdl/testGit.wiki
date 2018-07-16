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

대학에 와서 팀플을 하며, 피피티를 만들어본 사람도 역시 버전 컨트롤의 경험이 익숙할 것이다. 교수님께 제출한 최종 보고서를 만들기까지 '4조 최종 보고서.ppt', '4조 최종보고서-2.ppt', '4조 진짜 최종보고서.ppt', '4조 진짜 진짜 최종보고서.ppt', '4조 진짜 진짜 최종보고서-2.ppt', '4조 제발 마지막 보고서.ppt' 이러한 이름을 가진 피피티들을 수없이 양산해본 경험이 있다면 우리가 의식하진 못했지만 자연스럽게 version control을 하고 있었던 것이다.  

![](https://idoc.co.in/application/public/assets/6/images/version-control.png)
  

이렇게 우리는 본능적으로, 자연스럽게, 정해진 체계없이 버전 컨트롤을 해온 경험이 있다. 하지만 문서 작성이나 피피티 작성과는 달리 코딩은 조금 더 체계적인 버전 컨트롤의 필요성이 대두된다. 일일이 눈으로 비교해가며 달라진 부분을 찾는 것이 매우 어려운데다, 앞서 말했듯이 어디를 고쳐야 하는지, 즉 어느 코드가 오류인지 체계적인 버전 컨트롤이 없이는 파악이 어렵다.  

또한, 대부분의 경우 협업을 통해서 프로젝트를 진행하는 만큼, 각자가 non-linear하게 코드를 develop하기 위해서는 버전 컨트롤은 거의 필수불가결한 요소이다. 두 명이 같이 협업을 할 시, 누구의 코드를 먼저 update할 지, 각자 짠 코드가 겹치거나 conflict가 발생할 시 이를 어떻게 merge할지 등 협업시에는 생각보다 많은 요소들이 고려되어야 한다. 그런데 이런 version control의 모든 것들을 가장 체계적으로 제공하는 시스템이 바로 git이고, 이러한 git의 기능을 가장 잘 지원해주는 플랫폼이 github이다.  

지금까지 버전 컨트롤의 필요성, git을 사용하는 이유, github을 사용하는 이유에 대해서 간단하게 살펴보았다.  

아래에는 내가 생각하는 git의 장점들을 간단히 정리해놓았다.
#### 1. 프로젝트의 진행상황을 파악하기 쉽다. (stream of snapshot)
#### 2. 오류가 나도 어떤 피해 없이 오류가 나기 전 상태로 복구할 수 있다.
#### 3. 협업이 쉬워진다
#### 4. 대부분의 작업 및 연산이 로컬에서 이루어진다.  
Generally, no information is needed from another computer on your network (Git-scm.com)  

# How to use GitHub
## 기본개념
> Reference: https://nolboo.kim/blog/2013/10/06/github-for-beginner  

**커맨트 라인(Command Line)**: 깃 명령어를 입력할 때 사용하는 컴퓨터 프로그램. 맥에선 터미널이라고 한다. PC에선 기본적인 프로그램이 아니어서 처음엔 깃을 다운로드해야 한다(다음 섹션에서 다룰 것이다). 두 경우 모두 마우스를 사용하는 것이 아닌 프롬프트로 알려진 텍스트 기반 명령어를 입력한다.

**저장소(Repository)**: 프로젝트가 거주(live)할 수 있는 디렉토리나 저장 공간. 깃허브 사용자는 종종 “repo”로 줄여서 사용한다. 당신의 컴퓨터 안의 로컬 폴더가 될 수도 있고, 깃허브나 다른 온라인 호스트의 저장 공간이 될 수도 있다. 저장소 안에 코드 화일, 텍스트 화일, 이미지 화일을 저장하고, 이름붙일 수 있다.

**버전관리(Version Control)**: 기본적으로, 깃이 서비스되도록 고안된 목적. MS 워드 작업할 때, 저장하면 이전 화일 위에 겹쳐쓰거나 여러 버전으로 나누어 저장한다. 깃을 사용하면 그럴 필요가 없다. 프로젝트 히스토리의 모든 시점의 “스냅샷”을 유지하므로, 결코 잃어버리거나 겹쳐쓰지 않을 수 있다.

커밋(Commit): 깃에게 파워를 주는 명령이다. 커밋하면, 그 시점의 당신의 저장소의 “스냅샷”을 찍어, 프로젝트를 이전의 어떠한 상태로든 재평가하거나 복원할 수 있는 체크포인트를 가질 수 있다.

브랜치(Branch): 여러 명이 하나의 프로젝트에서 깃 없이 작업하는 것이 얼마나 혼란스러울 것인가? 일반적으로, 작업자들은 메인 프로젝트의 브랜치를 따와서(branch off), 자신이 변경하고 싶은 자신만의 버전을 만든다. 작업을 끝낸 후, 프로젝트의 메인 디렉토리인 “master”에 브랜치를 다시 “Merge”한다.