* BuildConfig.groovy for Grails 2.4.4  
  [[https://github.com/aragorn/grails-exploration/blob/master/common/grails-app/conf/BuildConfig.groovy]]

Grails 2.4.x 의 빌드 시스템은 내부에서 gradle, maven 을 활용하고 있다. 그러나 설정파일의 이름을 BuildConfig.groovy 라고 grails 만의 설정파일로 사용하고 있고, 내부 작동을 감추고 있어서 빌드 과정을 직관적으로 파악하고 gradle 이나 maven 기본 빌드 체계와 비교하기가 좀 어렵다.

Grails 에서는 plugin 을 주요하게 사용하고 있다. Grails 의 plugin 은 다른 프로젝트에서 사용하기 좋은 형태로 패키징된 모듈이라고 볼 수 있다. 실질적으로 이 plugin 은 maven 의 POM 으로 패키징되어 있으며, gradle 기반의 의존성 설정으로 빌드한다. Grails Framework 의 많은 기능들이 plugin 형태로 배포되며, 하나의 Grails 소스 리포지토리 내에서 분리된 모듈도 plugin 이다.

* https://grails.org/plugins - Grails 1.x, 2.x 를 위한 Plugin Portal
* https://bintray.com/grails/plugins - Grails 3.x 를 위한 Plugin Portal

실제 사용을 해 보면, Grails Plugin 과 일반적인 maven project 사이에 별 차이가 없다. Grails 에서는 Grails Plugin 을 사용하는 것이 더 좋거나 우선이라는 생각을 갖고 있었으나, 경험을 해 보니, 그렇지 않다는 생각을 하게 되었다. Grails Framework 를 위한 추가적인 기능을 사용하겠다는 것이 아니라면, 일반적으로 사용되는 라이브러리를 Grails Plugin 형태로 사용하지 않는 것이 더 좋아 보인다. [Maven Central][http://search.maven.org/] 에서 배포되는 