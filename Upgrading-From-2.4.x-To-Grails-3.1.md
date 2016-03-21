작성: [KIM, Jung-gyum](https://github.com/aragorn), 2016년 3월

## 참고자료
* http://grails.github.io/grails-doc/3.1.x/
* http://grails.github.io/grails-doc/3.1.x/guide/upgrading.html

## 개요

기존 Grails 2.4.x 프로젝트에서 Grails 3.1 버전으로 업그레이드하기 위해 크게 다음과 같은 방식으로 진행한다.

* 비어 있는 plugin, app 모듈을 추가한다.
* Gradle 기반의 Grails 3.1 빌드에 맞추어 [settings.gradle](https://github.com/aragorn/grails-exploration/blob/master/common3/build.gradle) 을 추가한다.
  * IntelliJ 에서 프로젝트를 import 할 때, settings.gradle 을 가리키는 것으로 Grails 3 프로젝트를 구성할 수 있다.
* 기존 모듈의 소스코드를 새 모듈의 적절한 위치에 복사하는 bash script 를 작성한다.
  * 기존 소스코드에서 grails package import 를 일괄 수정한다.
* 새 모듈이 정상적으로 작동하도록 config 를 구성한다.
  * IntelliJ 의 Gradle 탭에서 Tasks - application - bootRun 을 실행하며, 문제를 해결한다.

## 새 모듈 추가

* `grails create-plugin common3`
  * `~/java/grails-3.1.1/bin/grails create-plugin common3 --profile=web-plugin` 로 실제로 실행
* `grails create-app front3`

## settings.gradle 추가

* settings.gradle
```gradle
/* grails3 로 전환된 grails-app, grails-plugin 을 include 한다. */
include 'front3',
        'common3'
```

## common3 - upgrade script

* [[https://github.com/aragorn/grails-exploration/blob/master/upgrade/common3]]
```
...
#copy_files 'common/grails-app/assets' 'common3/grails-app/assets'
#copy_files 'common/grails-app/conf' 'common3/grails-app/conf'
copy_files 'common/grails-app/controllers' 'common3/grails-app/controllers'
copy_files 'common/grails-app/domain' 'common3/grails-app/domain'
#copy_files 'common/grails-app/i18n' 'common3/grails-app/i18n'
copy_files 'common/grails-app/services' 'common3/grails-app/services'
copy_files 'common/grails-app/taglib' 'common3/grails-app/taglib'
copy_files 'common/grails-app/utils' 'common3/grails-app/utils'
copy_files 'common/grails-app/views' 'common3/grails-app/views'
copy_files 'common/src/groovy' 'common3/src/main/groovy'
copy_files 'common/test/integration' 'common3/src/integration-test/groovy'
...
```

## common3 - modify package imports

`sed -i '' -f 'upgrade/grails_package.sed' "${TO}/${PACKAGE}/${BASENAME}"`
[[https://github.com/aragorn/grails-exploration/blob/master/upgrade/grails_package.sed]]
```
s/import org\.codehaus\.groovy\.grails\.commons\./import grails.core./1
s/import org\.codehaus\.groovy\.grails\./import grails./1
```

## common3 - config

* 

## common3 - 문제해결

### 외부 오픈소스 plugin 구성

spring-security  
```
startup failed:
/Users/aragorn/src/KakaoBuy/buy/common3/src/main/groovy/com/kakao/buy/auth/CustomTimeoutSessionListener.groovy: 5: unable to resolve class org.springframework.security.core.context.SecurityContextHolder
 @ line 5, column 1.
   import org.springframework.security.core.context.SecurityContextHolder
```

참고 - http://grails-plugins.github.io/grails-spring-security-core/v3/index.html#installation

https://github.com/aragorn/grails-exploration/blob/master/common3/build.gradle 에서 아래와 같이 플러그인 설정을 추가한다. build.gradle 에서는 플러그인 이름 뿐만 아니라 버전까지도 명시해야 한다.
```
dependencies {
   ...
    /* grails plugin repository - https://repo.grails.org/grails/core */

    compile "org.grails.plugins:spring-security-core:3.0.3" // https://repo.grails.org/grails/core


    // http://grails.github.io/grails-data-mapping/latest/hibernate/manual/index.html
    compile "org.grails.plugins:hibernate5:5.0.2" // Current latest version
    compile "org.hibernate:hibernate-core:5.1.0.Final" // 5.0.3.Final -> 5.1.0.Final
    compile "org.hibernate:hibernate-ehcache:5.1.0.Final" // 5.0.3.Final -> 5.1.0.Final

    // compile "org.grails.plugins:redis:1.6.6" // replaced by redis:2.0.4
    compile "org.grails.plugins:redis:2.0.4" // https://repo.grails.org/grails/core

    // compile "org.grails.plugins:rest-client-builder" // replaced by grails-datastore-rest-client
    compile "org.grails:grails-datastore-rest-client:5.0.2.RELEASE" // https://repo.grails.org/grails/core


    // FIXME unable to resolve class grails.plugins.rest.client.ErrorResponse
//    compile "org.grails.plugins:rest-client-builder:1.0.3@zip"

    // Core MyBatis library
    compile 'org.mybatis:mybatis:3.3.1' // https://repo.grails.org/grails/core
    // Support for Spring IoC</code>
    compile 'org.mybatis:mybatis-spring:1.2.4' // https://repo.grails.org/grails/core

    // MySQLSyntaxErrorException
    compile "mysql:mysql-connector-java:5.1.38" // https://repo.grails.org/grails/core

    compile "commons-fileupload:commons-fileupload:1.3.1" // https://repo.grails.org/grails/core
    compile "org.grails.plugins:browser-detection:3.1.0" // https://repo.grails.org/grails/core

    // com.kakao.buy.util.export.ExporterUtil.groovy
    compile "commons-beanutils:commons-beanutils:1.9.2" // https://repo.grails.org/grails/core

    /* http://artifactory.iwilab.com:8088/artifactory/libs-release-local/ */

    compile "com.kakao.iceland:iceland-papi-client:1.33.1" // 1.21.0 -> 1.33.1
    compile "com.kakao.account:kakao-account-client:1.0.5" // 0.3.26 -> 1.0.5

    // com.kakao.talk.thrift.service.TNotFoundException
    compile "com.kakao.talk:maldive_app_commons:1.3.47" // 1.3.9 -> 1.3.47

    /* http://artifactory.iwilab.com:8088/artifactory/libs-snapshot-local/ */

    compile "com.kakao.buy:voucher-core:0.4-SNAPSHOT"
    compile "com.kakao.kage:kage-client:1.0-SNAPSHOT"
   ...
```

### grails package import 경로 변경

```
startup failed:
/Users/aragorn/src/KakaoBuy/buy/common3/grails-app/controllers/com/kakao/buy/BuyRestfulController.groovy: 6: unable to resolve class org.codehaus.groovy.grails.web.servlet.HttpHeaders
 @ line 6, column 1.
   import org.codehaus.groovy.grails.web.servlet.HttpHeaders
   ^
```

`class org.codehaus.groovy.grails.web.servlet.HttpHeaders` -> `grails.web.http.HttpHeaders`

https://github.com/aragorn/grails-exploration/blob/master/upgrade/grails_package.sed

빌드를 반복 시도하며 패키지 이름을 모두 맞추어 보니, 패키지 경로의 위치가 바뀐 유형이 꽤 복잡하다. grails_package.sed 파일을 잘 참고하거나, 그대로 사용하여 패키지 이름을 바꾸는 것이 필요할 것으로 보인다.

### grails.plugins.rest.client.ErrorResponse

```
startup failed:
/Users/aragorn/src/KakaoBuy/buy/common3/grails-app/domain/com/kakao/buy/checkout/b2b/B2bVoucherOrders.groovy: 7: unable to resolve class grails.plugins.rest.client.ErrorResponse
 @ line 7, column 1.
   import grails.plugins.rest.client.ErrorResponse
   ^
```