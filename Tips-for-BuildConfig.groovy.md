작성: [KIM, Jung-gyum](https://github.com/aragorn), 2016년 3월

[Grails 3.1 의 build.gradle](https://github.com/aragorn/grails-exploration/blob/master/common3/build.gradle) 을 구성하기 위해 여러 실험과 시도를 한 후, 다시 [Grails 2.4 의 BuildConfig.groovy](https://github.com/aragorn/grails-exploration/blob/master/common/grails-app/conf/BuildConfig.groovy) 을 재구성을 한 경험으로 몇가지 팁을 적어 본다.

Grails 2.4.x 의 빌드 시스템은 내부에서 gradle, maven 을 활용하고 있다. 그러나 설정파일의 이름을 BuildConfig.groovy 라고 grails 만의 설정파일로 사용하고 있고, 내부 작동을 감추고 있어서 빌드 과정을 직관적으로 파악하고 gradle 이나 maven 기본 빌드 체계와 비교하기가 좀 어렵다.

Grails 에서는 plugin 을 주요하게 사용하고 있다. Grails 의 plugin 은 다른 프로젝트에서 사용하기 좋은 형태로 패키징된 모듈이라고 볼 수 있다. 실질적으로 이 plugin 은 maven 의 POM 으로 패키징되어 있으며, gradle 기반의 의존성 설정으로 빌드한다. Grails Framework 의 많은 기능들이 plugin 형태로 배포되며, 하나의 Grails 소스 리포지토리 내에서 분리된 모듈도 plugin 이다.

* https://grails.org/plugins - Grails 1.x, 2.x 를 위한 Plugin Portal
* https://bintray.com/grails/plugins - Grails 3.x 를 위한 Plugin Portal

실제 사용을 해 보면, Grails Plugin 과 일반적인 maven project 사이에 별 차이가 없다. Grails 에서는 Grails Plugin 을 사용하는 것이 더 좋거나 우선이라는 생각을 갖고 있었으나, 경험을 해 보니, 그렇지 않다는 생각을 하게 되었다. Grails Framework 를 위한 추가적인 기능을 사용하겠다는 것이 아니라면, 일반적으로 사용되는 라이브러리를 Grails Plugin 형태로 사용하지 않는 것이 더 좋아 보인다. [Maven Central](http://search.maven.org/) 에서 배포되는 일반적인 POM 패키지를 사용하는 것이 편리하다.

Grails Plugin 은 다음의 repository url 을 통해 배포되는 것으로 보인다.

* https://repo.grails.org/grails/plugins/
* https://repo.grails.org/grails/core/

Grails 2.4 에서는 /grails/plugins/ url 을 사용하며, repositories 설정 가운데 `grailsCentral()` 이 이 사이트를 가리킨다.

Grails 3.x 에서는 /grails/core url 을 사용하며, repositories 설정에서 이 url 을 명시적으로 드러낸다. Grails 3.x 를 위한 plugin 들은 이 url 을 통해 배포된다고 보면 될 것이다.

일반적인 maven repository 와 마찬가지로, group, artefact, version 의 순서에 따라 하위 디렉토리가 구성되어 있으므로, 어떤 플러그인의 버전을 정확히 확인하려면, 이 url 을 직접 탐색할 수 있다. 예를 들어, rest-client-builder 플러그인의 경우, 다음과 같은 경로에서 플러그인의 버전을 확인할 수 있다.

* https://repo.grails.org/grails/plugins/org/grails/plugins/rest-client-builder/ for Grails 2
* https://repo.grails.org/grails/core/org/grails/plugins/rest-client-builder/ for Grails 3
  * 이 경로에는 실제 플러그인이 없다. [the core Grails Data Library 에 포함되어](https://grails.org/plugins/rest-client-builder/) 아래 경로에서 찾을 수 있다.
  * https://repo.grails.org/grails/core/org/grails/grails-datastore-rest-client/

Grails 3.x 에서는 artefact 의 version 을 명시해야 한다.

어떤 maven project, grails plugin 의 출처를 쉽게 파악할 수 있도록, grails dependency 설정에서 group id, artefact id, version 을 모두 명시하는 것이 좋을 것으로 생각된다.

maven group id 를 명시하지 않고 의존성을 설정한 경우, 이 artefact 의 출처가 어디인지 직관적으로 파악되지 않는다. 평소에 익숙하게 다루던 artefact 가 아닌 경우, 출처를 파악하지 못하고 헤매기 십상이다. org.grails.plugins, org.grails 의 group id 를 갖는 프로젝트는 Grails Framework, Grails User Community 에서 제공하는 것이지만, 그 외의 group id 는 모두 maven central 을 통해 배포되는 것으로 보면 될 것 같다.

BuildConfig.groovy 에서는 gradle 의존성 설정을 `dependencies { .. }`, `plugins { .. }` 어느 쪽이든 지정할 수 있는 것으로 보인다. 그러나, 미묘한 차이가 있어서, dependencies 의 설정에는 `group:artefact:extension:version` 방식으로 extension 을 지정할 수 있지만, plugins 에서는 extension 을 지정하는 경우, 에러가 발생한다. Grails 2.4 의 plugin 들은 모두 extension 이 zip 이다. 만일 확장자가 jar 인 maven project 를 plugins 에서 의존설정하는 경우, 해당 project 를 제대로 찾지 못해 pom.xml 은 가져왔지만 .zip 파일을 가져오지 못하겠다는 에러가 발생한다. maven project 는 `dependencies { .. }` 에 의존성 설정을 넣는 것이 올바른 사용법인 것으로 보인다.

----
### 참고자료

* [Grails.org](http://www.grails.org/)의 웹사이트를 구현한 grails application 의 BuildConfig  
  https://github.com/grails-samples/grails-website/blob/master/grails-app/conf/BuildConfig.groovy
