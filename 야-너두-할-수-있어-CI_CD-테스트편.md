![cicd01](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FCQQhu%2FbtqULB0FTVt%2FXAo9C5NKzH1QxFLrEgGLN1%2Fimg.png)



# CI/CD



#### <u>CI/CD는 애플리케이션 개발 단계를 [자동화](https://www.redhat.com/ko/topics/automation/whats-it-automation)하여 애플리케이션을</u> 

#### <u>보다 짧은 주기로 고객에게 제공하는 방법입니다.</u> 

CI/CD의 기본 개념은 **지속적인 통합**, **지속적인 서비스 제공**, **지속적인 배포**입니다. **CI/CD**는 새로운 코드 통합으로 인해 개발 및 운영팀에 발생하는 문제(일명 "[인테그레이션 헬(integration hell)](https://www.solutionsiq.com/agile-glossary/integration-hell/)")을 해결하기 위한 솔루션입니다.

특히, **CI/CD**는 애플리케이션의 통합 및 테스트 단계에서부터 제공 및 배포에 이르는 애플리케이션의 라이프사이클 전체에 걸쳐 지속적인 자동화와 지속적인 모니터링을 제공합니다. 이러한 구축 사례를 일반적으로 "CI/CD 파이프라인"이라 부르며 [개발 및 운영팀의 애자일 방식 협력](https://www.redhat.com/ko/topics/devops)을 통해 지원됩니다.



### CI - Continuous Integration

**CI는 개발자를 위한 자동화 프로세스인 지속적인 통합(Continuous Integration)을 의미합니다.**

CI를 성공적으로 구현할 경우 애플리케이션에 대한 새로운 코드 변경 사항이 정기적으로 빌드 및 테스트되어 공유 리포지토리에 통합되므로 여러 명의 개발자가 동시에 애플리케이션 개발과 관련된 코드 작업을 할 경우 서로 출돌할 수 있는 문제를 해결 할 수 있습니다.



### CD - Continuous Delivery / Continuous Deployment

**CD는 지속적인 제공(Continuous Delivery) 또는 지속적인 배포(Continuous Deployment)를 의미하며 이 두 용어는 상호 교환적으로 사용됩니다.**

두 가지 의미 모두 파이프라인의 추가 단계에 대한 자동화를 뜻하지만 때로는 얼마나 많은 자동화가 이루어지고 있는지를 설명하기 위해 별도로 사용되기도 합니다.

#### 지속적인 제공(**Continuous Delivery**)의 CD

> **개발자들이 애플리케이션에 적용한 변경 사항이 버그 테스트를 거쳐 리포지토리(github, gitlab)에 자동으로 업로드되는 것**을 뜻하며, 운영팀은 이 리포지토리에서 애플리케이션을 실시간 프로덕션 환경으로 배포할 수 있습니다. 이는 개발팀과 비즈니스팀 간의 가시성과 커뮤니케이션 부족 문제를 해결해 줍니다. **지속적인 제공은 	최소한의 노력으로 새로운 코드를 배포하는 것을 목표로 합니다.**



#### 지속적인 배포(Continuous Deployment)의 CD

> **개발자의 변경 사항을 리포지토리에서 고객이 사용 가능한 프로덕션 환경까지 자동으로 릴리스하는 것**을 의미합니다. 이는 애플리케이션 제공 속도를 저해하는 수동 프로세스로 인한 운영팀의 프로세스 과부하 문제를 해결합니다. 지속적인 배포는 파이프라인의 다음 단계를 자동화함으로써 지속적인 제공이 가진 장점을 활용합니다.

![cicd02](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fbmjjtl%2FbtqUTnNgSeT%2FPpIBcsKbKYRvlejpRk3Qo1%2Fimg.png)

**만약 이해가 잘 가지 않는다면 [쉽게 설명된 CI/CD](https://itholic.github.io/qa-cicd/) 를 읽어보자!**



출처 : [RedHat CI/CD](https://www.redhat.com/ko/topics/devops/what-is-ci-cd)







# CI/CD 구축

이제 CI/CD에서 말하는 **지속적인 통합**(CI)와 지속적인 제공/배포(CD)를 아래 3가지를 이용해 구축해 보자.

* Jenkins
* GitLab
* AWS EC2





### Jenkins 설정

##### Jenkins 서버 설치가 완료된 이후부터 설명합니다.

* 목표 
  * 젠킨스와 깃랩을 연결한다.
  * 젠킨스와 슬랙을 연결한다.
  * 젠킨스와 SSH(AWS EC2)와 연결한다.

![jenkins01](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdHLcU3%2FbtqURuTE08x%2FGIHLS4DKq5iLRODoMmHk1k%2Fimg.png)

1. **jenkins 관리**의 **플러그인 관리**로 들어갑니다.



![image-20210126164712974](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FoyGgc%2FbtqULCL24Ui%2FrrBBhzhBPZyFBfX6SKpCk0%2Fimg.png)

2. **gitlab plugin**인이 설치 되어 있는지 확인합니다.





![jenkins03](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbAD3X1%2FbtqUMahrDqL%2FiGZgkX3z7XQs5IuSKr5TtK%2Fimg.png)

3. **Publish Over SSH**를 설치합니다.





![image-20210126165000567](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FMYP9n%2FbtqUTm1U9DX%2FXXn4yKgJKNWupjawooKlBk%2Fimg.png)

4. **Slack Notification Plugin**을 설치합니다.





![image-20210126165310321](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbABFUr%2FbtqULCZrPs0%2Fp20uP7zXOmqSikMNV3CVq0%2Fimg.png)

5. **Maven Intergration plugin**을 설치합니다.

   \*  만약 **gradle**을 사용하신다면 **gradle plugin**을 설치하시면 됩니다. 
       **Maven**으로 프로젝트를 구성했기 때문에 **Maven** 기준으로 설명합니다.







## Jenkins item 만들기

![image-20210126165552286](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FBKlXH%2FbtqUOBFuoTL%2Fi1gR8e0YDCCX8Tuf6daoLk%2Fimg.png)

6. **jenkins dashboard**(home)에서 **새로운 Item**을 클릭합니다.





![image-20210126165709006](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdGV4Xw%2FbtqUWs1BRSK%2Fwnh1pZNQ2LzAyZu25XphJk%2Fimg.png)

7. **새로운 Item**을 클릭하면 다음과 같이 **Freestyle project** 부터 여러가지 item을 생성할 수 있습니다.
   \* 저는 **Freestyle project**로 모든 프로젝트를 구성했습니다.



![image-20210126170016987](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbxYslS%2FbtqUUpKPRtz%2FWkQBgtFg5kAJul6zTStuiK%2Fimg.png)

8. 원하는 종류를 선택하고 이름을 입력하고 아래에 **OK**를 눌러 생성합니다.



![image-20210126170136933](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb2EaB5%2FbtqUOB6BYUF%2FwD8YmbxDHVTLqwQm7FZLp0%2Fimg.png)

9. **OK**버튼을 누르면 설정하는 화면이 나오는데 다시 **Dashboard**로 나와보면 위 사진과 같이 **test**가 생성되어 있습니다.
   그럼 이제 설정을 해보겠습니다.







## 프로젝트 구성

![image-20210126170349275](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdJE4py%2FbtqUJY9Dzra%2FfZCzNBaPJloqpuIagxTYw1%2Fimg.png)

10. **test**를 클릭하여 해당 프로젝트 화면으로 넘어옵니다.
11. 왼쪽 메뉴탭에 **구성**을 클릭합니다.



![image-20210126170627050](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fcjm0OV%2FbtqUOCErUCN%2FuF5eUwKku0XqZKL0BkSN4K%2Fimg.png)

12. **구성**을 클릭하면 위 사진과 같이 설정화면으로 넘어옵니다.
    \* 필요한 기능이 있다면 체크해서 사용하시면 됩니다.
        **저는 오래된 빌드 삭제**를 사용하도록 하겠습니다.



![image-20210126170855008](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FrPz8h%2FbtqUJYaOS39%2FPm26QKP7EIXXgatZ1RiZ41%2Fimg.png)

13. 깃헙을 연동하시면 github project를 클릭하고 연동을 하시면 됩니다.

    gitLab을 사용하시면 connection을 만들어두고 하셔야 합니다.

    \* **저는 이 부분은 사용하지 않고 아래에서 gitLab에 연결을 진행하겠습니다.**



![image-20210126171522402](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FJaeUD%2FbtqUSpdvIHr%2FiULOyYyWUyk7gBEdAza541%2Fimg.png)

14.  **general** 설정이 끝났습니다. 다음은 **소스 코드 관리**로 넘어가 봅시다.



![image-20210126171906093](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb6obJ4%2FbtqULBTRqQ6%2FWswZA1bKxbhtVKUJxJbrOK%2Fimg.png)

15. General에서 git에 연동을 하지 않았기 때문에 소스 코드 관리부분에서 **Git**을 선택합니다.



![image-20210126232139776](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdWEf2N%2FbtqURuF6kmU%2F0l6KrL0AsrXVMBF4FqkQNK%2Fimg.png)

16. **Repository URL**을 작성해 줍니다. 가려진 부분은 토큰 값 입니다. 
    * SSAFY Jenkins 기준으로 작성되었습니다. **github**를 사용하실 분은 따로 사용하는 방법을 인터넷에 검색해보시면 됩니다.

17. **Branch Specifier**에 원하는 브런치를 입력해 줍니다. 해당 브런치에 push 이벤트가 발생하면 자동으로 빌드할 것입니다.

    * 만약 여러 브런치를 설정하고 싶다면 **Add Branch**를 눌러서 설정해 주세요.

    * 저는 **master**브런치가 아닌 JenkinsTest라는 브런치로 설정하겠습니다.







## 빌드 자동화 - 기본 설정

![image-20210126232944719](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdRtuIO%2FbtqUODi0VjE%2Fn3OBp2VyIvk6TuuEJdtrs1%2Fimg.png)

18. 빌드 유발은 gitLab에서 **webhook**을 설정하고 jenkins에서 자동으로 빌드를 유발시키기 위해 설정합니다.
    * build when a change is pushed to GitLab. GitLab webhook 을 선택합니다.
    * `URL : https://jenkins.plover.co.kr/project/test`는 gitLab에서 webhook을 설정하기 위해 필요하니 복사해 둡시다.
    * 이제 **고급** 버튼을 클릭해 보겠습니다.





![jenkins17](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F3T7E9%2FbtqUM9brQq8%2FbCnzO2l3y1LFU0KjQ5kR10%2Fimg.png)

19. 이제 webhook에 사용할 Secret token을 만들어 봅시다.
    * **Generate** 버튼을 클릭하면 **Secret token**이 생성 됩니다.
    * 이 토큰 값은 **gitLab webhook** 설정에 필요하므로 **18**번에서 잘 기억하라고 했던 **url** 주소와 함께 메모장에 `ctrl+c` `ctrl+v` 해둡시다.





## GitLab Webhook 등록

![image-20210127023648533](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fcadk7g%2FbtqUWsUQoie%2Fae2PO059kMyYx2w4PF7a1K%2Fimg.png)

**gitLab**에 접속하여 Settings의  `Integrations`메뉴를 선택합니다.



![gitLab02](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FeeHluA%2FbtqUMan9KBU%2FvxBrr3n749EJjHSwoXYYk1%2Fimg.png)

1. 위에서 메모장에 복사해둔 URL과 token 값을 넣어줍니다.

2. **push events**를 선택하고 webhook에 반응할 **branch** 이름을 작성해 줍니다.

3. 마지막으로 `add webhook`를 눌러서 **webhook**를 만들어 줍니다.
4. 다시 **Jenkins**로 돌아가도록 합시다.





![image-20210126233743707](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FclOVNL%2FbtqUM8XU79X%2FE6BxhnmNeKOb5atsIw8151%2Fimg.png)

20. 빌드 환경에서 사용하는 것이 없으므로 그냥 넘어가겠습니다! 
    * 만약 사용하고 싶은 것이 있다면 찾아보세요.







## 빌드 자동화 - Frontend

![image-20210126234635192](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb4Ib81%2FbtqUUpYnr37%2FXXU3f7HVIJWz0asnsyGBGk%2Fimg.png)

22. 이제 빌드를 설정해 보겠습니다.  

    * **add build step**를 눌러서 **Execute NodeJS scrip**t를 클릭합니다.

    

![image-20210127002519061](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FesnC7z%2FbtqULBM1xUE%2F7sqrwCvdG68FoilMd50ae0%2Fimg.png)

22. **jenkins**에 node js가 설치되지 않았다면 위와 같이 NodeJS Installation에 `use system default`만 존재합니다. 따라서 **plugin**을 설치하고 이를 이용해 빌드를 할 수 있습니다.
    * 플러그인 설치를 위해 **jenkins 관리**로 가기 전 꼭 저장을 눌러주세요.



![image-20210127000803285](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FVQa20%2FbtqUJYPmBDc%2FQaUbG07kViSYsi3mZoGSK1%2Fimg.png)

23. 설치 가능에서 **nodeJS Plugin**을 검색하고 설치합니다. 위 사진을 설치 후 `설치된 플러그인 목록`에서 확인해본 사진입니다.



![image-20210127001849056](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FSzqmd%2FbtqUL9pbkhl%2FXwFnWC2PWeRZuMf7TZKiIk%2Fimg.png)

24. Jenkins 관리로 다시 돌아와서 **Global Tool Configuration**을 클릭합니다.



![image-20210127002121607](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fpy42r%2FbtqUM8jhQYz%2FhnBVtFNBEO52YJGthvLm7k%2Fimg.png)

25. **NodeJS** 부분으로 와서 **Add NodeJS**를 누릅니다.
    * 이름을 지정합니다.(원하는거 아무거나 상관 없습니다.)
    * **Version**을 선택합니다.
    * Save를 합니다.



![image-20210126235829585](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdVb3JT%2FbtqUOCj76jv%2Ffg0eOmvRY7kxW7Gpdduzh0%2Fimg.png)

26. node JS 설정이 정상적으로 완료되었다면 설정한 **node JS 이름**을 선택할 수 있습니다.



![image-20210126234855795](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcGPp88%2FbtqUJY2N4rI%2FxDvMq2OINsiKGHz7yGKcW0%2Fimg.png)

27. **add build step**을 클릭하고  **Execute shell**을 선택합니다.
    * **execute shell**은 jenkins에게 build를 위해 수행할 명령을 입력하는 공간으로 이루어져 있습니다.
    * **Command**에 react 빌드를 위한 명령어들을 작성하겠습니다.



![image-20210126235230139](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FyPaHG%2FbtqUWtMY1Bf%2Fbs0QMcRGHirfmPBnoxZXP0%2Fimg.png)

28. 다음과 같이 명령어를 작성하였습니다. 간단하게 설명을 하자면 다음과 같습니다.
    * **cd ./frontend** 
      * cd : change directory 즉, 현재 위치를 변경하기 위해 사용합니다.
      * ./ : 현재 디렉토리를 의미합니다. 추가적으로 `/`만 작성한다면 root라는 의미이고 `../`는 이전 디렉토리라는 의미를 가지고 있습니다.
      * frontend 최종 경로입니다.
    * **npm install**
      * package-json에 있는 모듈을 설치해줍니다.
    * **npm run build**
      * 프로젝트를 빌드해줍니다. 빌드가 끝나면 해당  프로젝트에 build라는 폴더가 생깁니다.







## 빌드 자동화 - Backend

![image-20210127012439742](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FkAyws%2FbtqURvrtn8s%2FFWZsyZzTP2RHAT7z3Pb2w1%2Fimg.png)

29. backend는 Maven으로 구성했기 때문에 `invoke top-level Maven targets`을 선택합니다.



![image-20210127012616369](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fdg4FTJ%2FbtqUJX3YfAT%2FzZWEQ3kT3kz3MChMKuCkwk%2Fimg.png)

30. 다음과 같이 창이 뜨면 Maven Version을 눌러봅니다. 아마도 Default만 있고 아무것도 없는 것을 확인할 수 있습니다.

    Node JS를 설정했던 것과 유사하게 **Maven**을 설정하러 갑니다.

    \* 위에서 **plugin** 설치 때 Maven을 설치 했기 떄문에 `Global Tool Configuration`에서 Maven 설정만 해주면 됩니다.



![image-20210127012915557](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbzGgN6%2FbtqULB7mrsD%2FlcPIRCbWOEay2nbpYWYLm1%2Fimg.png)

31. 기본적으로 `Maven Configuration`을 다음과 같이 설정합니다.



![image-20210127013016317](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbBhubu%2FbtqUUqQwmj2%2F1kW09kRVKVrM1r9DkUlWy0%2Fimg.png)

32. 아래쪽으로 스크롤을 내려서 `Maven`을 찾고 **Add Maven**을 클릭합니다.

    * Name을 입력하고 버전을 선택합니다.

    * 선택을 완료 했다면 Save를 누르고 다시 설정하고 있던 item의 **구성**으로 돌아갑니다.

      ![image-20210127013342637](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcrdqNV%2FbtqUTnfwSp3%2FjmKfcPYXrJKVklYk243sPK%2Fimg.png)

    * 돌아와서 **Maven Version**을 클릭하면 다음과 같이 설정한 maven이 보이는 것을 확인할 수 있습니다.



![image-20210127013508755](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcwxF0t%2FbtqUTnT1yLG%2FvtvzDxOVpM8h9ivYweQpn1%2Fimg.png)

33. 이제 **Goals**와 **POM**의 위치를 설정해 주겠습니다.
    * **Goals**는 clean package로 설정합니다. 
    * **POM**은 pom.xml의 경로로 설정합니다.







## 배포 자동화

![image-20210127013933710](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcQxhNK%2FbtqUJXJBJ1x%2FsVkKuugMFpJ2JJEZ0XcbT1%2Fimg.png)

34. `Send build artifacts over SSH`를 이용하여 운영하고 있는 웹 서버에 배포를 해보겠습니다.
    * `Send build artifacts over SSH`는 위에서 설치한 plugin인 `publish Over SSH`를 이용하는 방식입니다.



![image-20210127014224503](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fl90Oi%2FbtqURu0qGCm%2FeeGMzkpQSazuAVMv05pdJK%2Fimg.png)

35. 클릭하면 위와 같은 설정이 나옵니다. 우선 Name 부분은 SSH server를 등록하지 않았기 때문에 빈칸 일 것입니다. 
    * SSH Server를 등록하기 위해 저장 후 **Jenkins 관리**로 이동합니다.



![image-20210127014505549](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fea6NAj%2FbtqUSqXMzcT%2FFDWpPYo0L8X7GeRKK8qLGK%2Fimg.png)

36. **Jenkins 관리**에서 **시스템 설정**을 선택합니다.



![image-20210127014640807](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb3UgGK%2FbtqURuF6voe%2F3Xh6vYkCKARLzBIylJmg60%2Fimg.png)

37. 스크롤을 열심히 내려서 `Publish over SSH`를 찾고 **추가** 버튼을 클릭합니다.



![image-20210127014931480](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbhZrIG%2FbtqUL9CPMnk%2Ff0UZdwvQTObf3ewzL0gJik%2Fimg.png)

38. 넣어야할 내용들을 넣어봅시다.
    * **Name** : 원하는 이름을 입력하세요.
    * **Hostname** : 서버의 IP주소를 입력해 주세요.
    * **Username** : 서버의 사용자 이름을 입력해주세요.
    * **Remote Directory** : 접속했을 때 어떤 디렉토리로 이동할지 결정합니다. 





![jenkins36](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcdnBms%2FbtqUODi00Lu%2FGL8I8rxyXQNOVFvTNkfyJk%2Fimg.png)

39. 설정을 완료 했으면 `Test Configuration`을 눌러봅시다.

    * AWS EC2 같은 경우 private key로 접속할 수 있는데, 이 키 값이 등록되지 않았기 때문에 **에러**가 납니다.

    ![image-20210127015733649](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbdD8gD%2FbtqUM84EIG7%2F3PACgKmK4Y8DqcFNxJ7u70%2Fimg.png)

    * **Auth fail**이 정상이니 안심하고 저장을 누르고 다음으로 넘어가주세요.



![image-20210127020000785](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbRayUw%2FbtqULCyrBW0%2FXV5B5V4Cp7vuSENrEbr3Lk%2Fimg.png)

40. 위와 같이 SSH Server가 생성된 것을 확인할 수 있습니다.



![image-20210127020218174](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fo1ALw%2FbtqUWsUQvhe%2FeTCdFZoeqmRjt4U5wnDSkK%2Fimg.png)

41. 이제 아까 하지 못했던 Key를 등록하고 정상적으로 server에 접근이 가능한지 테스트 해보도록 하겠습니다.

    * **고급**버튼을 클릭하고 **Credentials**를 체크합니다.

      ![image-20210127020357715](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FuFhMd%2FbtqUWs1BWnb%2F43KZ22sPnCuzACOf1BIy5k%2Fimg.png)





![jenkins41](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FJvK4U%2FbtqULCSHPOy%2FeFpyNvyAiRP7WqfikzcDik%2Fimg.png)

42. key로 접속하시면 key를 넣어주시고 password로 접속하시면 password를 넣어주세요. 저는 private key로 접속했습니다.
    * 작성을 다 하셨다면 **Test Configuration**을 클릭해 봅니다.
    * **Success**라고 나오면 SSH서버 설정이 완료된 것 입니다.
    * 에러가 난다면 내용을 확인 후, 에러 내용에 맞게 수정해주시면 됩니다.



![image-20210127022335155](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbyGYIO%2FbtqUTnzK4Nx%2FqWK6WWRUpv5n3ZZmZd4Nn0%2Fimg.png)

43. 마지막으로 `transfers`의 내용을 넣습니다. 

    * **Source files** : 위에 설정한 SSH Server 에보낼 파일을 설정합니다.  ant 패턴으로 **/*. jar 와같이 jar파일을 전부 보내는 등의 방법이 가능합니다. (여러 개의 파일을 배포할 경우)

      

    * **Remove prefix** : 배포되는 서버에 생성해서는 안 되는 파일 경로의 prefix 부분으로 현재 작업하고 있는 위치가 test/aaa/bbb/build/index.html인데  test/aaa/bbb를 입력하게 되면 앞에 부분이 제거된다.

      

    * **Remote directory** : 파일이 업로드되는 경로인데 Jenkins System Configuration에서 설정한 Remote Directory 가 기준이 된다. /home/계정명/test였기 때문에 이 부분에 aaaa를 적게 되면 /home/계정명/test/aaaa 가 최종경로가 된다.

      

    * **Exec command** : 현재 서버에서 실행될 커맨드 라인을 실행합니다. 위의 사진에서는 ls로 테스트하였지만 실제 사용 시에는 touch 나 >>> 을 이용하여서 배포된 날짜 및 정보를 서버에 적어 놓습니다. 



#### \*\*\*\*짝짝짝 기본적인 빌드/배포 자동화 설정이 완료되었습니다. 이제 테스트를 진행해 보겠습니다.\*\***