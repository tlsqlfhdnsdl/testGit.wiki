This document is for GitHub beginners.  
Let's take a look at What GitHub is, Why people use this, How we can use this.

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

이렇게 우리는 본능적으로, 자연스럽게, 정해진 체계없이 버전 컨트롤을 해온 경험이 있다. 하지만 문서 작성이나 피피티 작성과는 달리 코딩은 조금 더 체계적인 버전 컨트롤의 필요성이 대두된다. 일일이 눈으로 비교해가며 달라진 부분을 찾는 것이 매우 어려운데다, 앞서 말했듯이 어디를 고쳐야 하는지, 즉 어느 코드가 오류인지 체계적인 버전 컨트롤이 없이는 파악이 어렵다.  

또한, 대부분의 경우 협업을 통해서 프로젝트를 진행하는 만큼, 각자가 non-linear하게 코드를 develop하기 위해서는 버전 컨트롤은 거의 필수불가결한 요소이다. 



#### 1. 프로젝트의 진행상황을 파악하기 쉽다. (stream of snapshot)
#### 2. 오류가 나도 어떤 피해 없이 오류가 나기 전 상태로 복구할 수 있다.
#### 3. 협업이 쉬워진다
#### 4. 대부분의 작업 및 연산이 로컬에서 이루어진다.  
Generally, no information is needed from another computer on your network (Git-scm.com)