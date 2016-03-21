작성: [KIM, Jung-gyum](https://github.com/aragorn), 2016년 3월

처음 Grails 를 다루는 분들을 위한 작지만 중요한 팁이다.

Grails 를 처음 쓰게 되면, Spring MVC 기반 프로젝트와 달리 몇가지 특징들이 있다.

* IntelliJ 에서 애플리케이션을 실행하는데 너무 시간이 오래 걸린다. 30초 이상 걸리는 경우가 많다.
* 애플리케이션을 재시작하지 않고 수정한 코드가 곧바로 동적으로 반영된다.

일반적인 Java Spring 환경에서 [DCEVM](https://github.com/aragorn/home/wiki/DCEVM) 설정을 적용하거나, [JRebel](https://zeroturnaround.com/software/jrebel/) 을 사용하는 것보다 훨씬 쾌적한 반응을 보여주는 Grails 의 [Auto Reloading](https://grails.org/wiki/Auto%20Reloading) 기능에 깜짝 놀라게 된다.

동시에, 재시작에 너무 오랜 시간이 걸려서, Auto Reloading 기능이 작동하지 않으면 개발하기 너무 힘들기도 하다.

Grails 의 Auto Reloading 기능을 사용하는데 있어 몇가지 주의할 점이 있다.

### 잘 작동하는 경우

* Controller, Service 코드의 function prototype 이 바뀌지 않는 수정은 잘 작동한다.  
  function prototype, 다시 말해 함수의 name, parameter 나 return value 가 바뀌지 않는 수정을 하는 경우에는 잘 작동한다.
* GSP 코드를 수정하는 경우에는 잘 작동한다.
* Domain class 의 method prototype 이 바뀌지 않는 수정은 대체로 잘 작동한다.

### 대부분 작동하는 경우

* Controller, Service 코드의 function prototype 을 바꾸는 경우에도 대체로 잘 작동한다. 그러나 아닌 것으로 보이는 때도 있다.
* `def exampleService` 와 같은 식으로 개체 주입을 추가하는 경우 대체로 잘 작동한다.
* Domain 모델을 수정하는 경우  
  대체적으로 작동하는 것으로 보이는데, 어떤 경우는 잘 작동하지 않는다. 어떤 경우인지 정확히 구분하기 어렵다. static mapping, static transients 등 static 으로 지정하는 설정들을 변경하는 경우, 특히 주의해야 한다.

### 작동하지 않는 경우

* Domain 디렉토리 내에 위치한 non-domain class 를 수정하는 경우  
  Domain 모델이 아닌 class 를 Domain 디렉토리 내에 두는 경우가 있다. code 값을 가진 database table 의 column 을 다루기 위해 enum class 를 사용하는 경우가 있는데, 이 enum class 를 Domain 디렉토리 내에 두는 경우, grails 가 auto-reloading 을 시도하는 도중 Domain 모델이 아니어서 못 하겠다며 경고한다.
* Spring Security Filter 와 같이 Grails Artefact 가 아닌 class 를 수정하는 경우  
  Controller, Service, Domain, taglib 과 같은 것이 grails artefact 이다. 쉽게 말해, grails-app 아래에 있는 것들이다.
* grails-app/conf/ 아래 설정파일을 수정하는 경우

다행인 것은 이렇게 '작동하지 않는 경우'에는 보통 재시작 후 정상 작동한다는 점이다. 문제는 '늪에 빠지는 경우'이다. '늪에 빠지는 경우'는 늪에 빠졌다는 사실도 잘 모르는 상태에서 정체 불명의 오류에 시달리며, 자신이 기본 문법이나 사용법을 잘 모르는 것 같다는 자괴감에 빠지곤 한다.

### 늪에 빠지는 경우

* Domain 모델을 수정하는 경우  
  도메인 모델 수정에서 문제가 발생하는 골치아픈 경우는 relation 설정이 오작동하는 것으로 보이는 경우이다. .save() 가 정상 작동해야 할 것 같은데 에러가 발생하거나, 작동하지 않아야 할 .save() 가 성공하는 것처럼 보이곤 한다.
* git branch 를 이동하는 경우  
  이 경우가 보통 흔하게 발생하는 문제이다. Grails 애플리케이션이 실행 도중인 상태에서 git branch 를 이동하는 경우, 존재하던 클래스가 사라지거나 추가, 변경되는 일이 많다. 이 경우 auto reloading 이 작동되는 것처럼 보이지만 대부분 오작동한다.  
  현재 작업 중인 git branch 를 변경하지 않고, 수정사항을 commit, push, pull 만 하는 것이 좋다. 다른 branch 로 병합하는 것은 별도의 위치에 git clone 하여 merge 작업을 관리하는 것이 좋다. 대신 branch merge 과정에서 conflict 가 발생하는 경우, 어쩔 수 없이 애플리케이션을 종료하고, merge conflict 를 해결해야 할 것이다.
* BuildConfig.groovy 를 변경하는 경우  
  plugin, maven artefact 를 추가하거나 변경하는 경우, 골치아픈 문제가 발생하곤 한다. 분명히 사라진 클래스를 찾는다거나, 사용하지 않도록 설정한 플러그인을 찾는 경우가 발생한다. 이 경우는 애플리케이션을 종료한 상태에서 수정하여도, 문제가 발생하곤 한다.

이러한 늪에 빠지지 않으려면, 애플리케이션을 종료한 상태에서, 위에 해당하는 수정을 진행하고 저장하여야 한다. 애플리케이션이 종료된 상태에서 수정하는 경우, 애플리케이션을 실행할 때 정상 작동하게 된다.

이러한 늪에 이미 빠진 경우에는, 애플리케이션을 종료하고, IntelliJ 의 Terminal 이나 다른 터미널에서, `grails clean` 을 실행한 후, 애플리케이션을 실행하면 된다. `grails clean`을 하면 기존에 빌드된 클래스를 모두 삭제하기 때문에 30초, 1분 이상 시간을 더 기다려야 할 수 있다.

애플리케이션이 실행 중인 상태에서 도메인 모델을 수정하거나 git branch 를 변경하는 경우, 애플리케이션을 재시작하여도 계속하여 미묘하게 오작동하는 문제가 발생하곤 한다. 뭔가 개발 도중 의도하지 않게 오작동한다는 느낌이 들면, `grails clean`을 해 주면 된다.

가능하면 `grails clean`을 덜 하면서 코딩을 진행한 후, 한번에 clean 후 재시작하는 요령이 필요하다.

그러나 BuildConfig.groovy 를 수정하는 경우는 최악이다. 애플리케이션을 종료한 후 수정을 해도 오작동하는 경우가 발생한다. 한 줄 수정할 때마다 `grails clean`을 반복하며 확인하는 수밖에 없다. jenkins 에서 빌드를 한다면, jenkins 의 작업 공간을 완전히 삭제한 후 빌드를 해야 한다.

