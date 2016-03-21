작성: [KIM, Jung-gyum](https://github.com/aragorn), 2016년 3월

* http://forum.spring.io/forum/spring-projects/security/97144-spring-security-hibernate-error-please-help
  * https://docs.spring.io/spring/docs/3.0.5.RELEASE/javadoc-api/org/springframework/orm/hibernate3/support/OpenSessionInViewFilter.html
* http://forum.spring.io/forum/spring-projects/data/64496-hibernate-problem-with-spring-security-userdetailsservice
* http://www.mkyong.com/spring-security/spring-security-hibernate-annotation-example/

## 문제 현상

spring security plugin 을 이용해 AuthenticationUserDetailsService 의 구현체를 만들고, 이것을 이용해 인증 처리를 구현한다. 구매하기의 경우, CommercePreAuthenticatedUserDetailsService 라는 구현체 클래스를 만들었다.

이 구현체 클래스에서는 유저의 id 값을 파라미터로 넘겨받아, 유저의 상세 정보를 데이터저장소에서 가져오고, 이를 이용해 유저를 가리키는 개체를 생성한다. 유저의 상세 정보를 가져올 때, 관련 서비스 클래스에서 유저정보를 관리하는 도메인 개체를 가져온다. 이때, `@Transactional` 애노테이션을 적용하지 않으면, 다음과 같은 Exception 과 함께 에러가 발생한다.

> org.hibernate.HibernateException: No Session found for current thread

문제현상을 해결하는 방법은 크게 두 가지가 있는 것으로 보인다.

1. 도메인 개체를 가져오는 메쏘드에 `@Transactional` 을 적용한다.

  이 경우, 컴파일된 class 를 확인하여 보면, grails 에서 제공하는 transaction 처리와 관련된 template 코드가 적용되면서, hibernate session 을 열 수 있는 상태가 되는 것으로 추측된다.

2. OSIV 필터가 Security 필터보다 앞에 실행되게 설정하여, hibernate session 을 열어놓는다.

  일반적인 Spring Framework 기반인 경우, 이 방법을 쓰면 되는데, Grails 에서 어떻게 설정하는지는 확인해보지 못하였다.

## 원인

* Grails 는 controller 가 실행될 때, hibernate session 을 SessionFactory 에서 생성하여 열여준다. 그런데, spring security filter 가 실행되는 단계는 아직 controller 가 실행되기 전의 단계이며, Domain 개체에서 연결할 수 있는 hibernate session 이 없다.
* `@grails.transaction.Transactional` 애노테이션을 적용하는 경우, 트랜잭션 템플릿 코드가 삽입되면서, TransactionManager 를 통해 hibernate session 을 가져오거나 새로 생성하는 것으로 보인다. `compiled class 를 좀 더 상세히 살펴볼 필요가 있다. 대충 훑어본 것으로 짐작한 것이다.`


### org.hibernate.HibernateException: No Session found for current thread

> org.springframework.dao.DataAccessResourceFailureException: Could not obtain current Hibernate Session; nested exception is org.hibernate.HibernateException: No Session found for current thread
> at org.codehaus.groovy.grails.orm.hibernate.GrailsHibernateTemplate.getSession(GrailsHibernateTemplate.java:210)
>         at org.codehaus.groovy.grails.orm.hibernate.GrailsHibernateTemplate.doExecute(GrailsHibernateTemplate.java:166)
>         at org.codehaus.groovy.grails.orm.hibernate.GrailsHibernateTemplate.execute(GrailsHibernateTemplate.java:123)
>         at org.codehaus.groovy.grails.orm.hibernate.metaclass.AbstractFindByPersistentMethod.doInvokeInternalWithExpressions(AbstractFindByPersistentMethod.java:62)
>         at org.codehaus.groovy.grails.orm.hibernate.metaclass.AbstractClausedStaticPersistentMethod.doInvokeInternal(AbstractClausedStaticPersistentMethod.java:544)
>         at org.codehaus.groovy.grails.orm.hibernate.metaclass.AbstractClausedStaticPersistentMethod.doInvokeInternal(AbstractClausedStaticPersistentMethod.java:418)
>         at org.codehaus.groovy.grails.orm.hibernate.metaclass.AbstractStaticPersistentMethod.invoke(AbstractStaticPersistentMethod.java:79)
>         at org.codehaus.groovy.grails.orm.hibernate.metaclass.AbstractStaticPersistentMethod.invoke(AbstractStaticPersistentMethod.java:72)
>         at org.codehaus.groovy.grails.commons.metaclass.StaticMethodInvocation$invoke$0.call(Unknown Source)
>         at org.grails.datastore.gorm.GormStaticApi$_methodMissing_closure2.doCall(GormStaticApi.groovy:102)
>         at org.grails.datastore.gorm.GormStaticApi$_methodMissing_closure2.call(GormStaticApi.groovy)
>         at org.codehaus.groovy.runtime.metaclass.ClosureStaticMetaMethod.invoke(ClosureStaticMetaMethod.java:59)
>         at groovy.lang.MetaMethod.doMethodInvoke(MetaMethod.java:324)
>         at org.codehaus.groovy.runtime.callsite.StaticMetaMethodSite.invoke(StaticMetaMethodSite.java:43)
>         at org.codehaus.groovy.runtime.callsite.StaticMetaMethodSite.call(StaticMetaMethodSite.java:88)
>         at org.codehaus.groovy.runtime.callsite.AbstractCallSite.call(AbstractCallSite.java:116)
>         at com.kakao.buy.front.user.UserService.getBuyerUser(UserService.groovy:41)
>         at com.kakao.buy.front.user.UserService$getBuyerUser.call(Unknown Source)
>         at com.kakao.buy.front.auth.CommercePreAuthenticatedUserDetailsService.loadCommerceUser(CommercePreAuthenticatedUserDetailsService.groovy:56)


### AuthenticationUserDetailsService 구현체

```groovy
package com.kakao.buy.front.auth

import com.kakao.buy.checkout.account.user.AccountUser
import com.kakao.buy.checkout.account.user.CommerceUser
import com.kakao.buy.checkout.account.user.CommerceUserType
import com.kakao.buy.checkout.account.user.TalkUser
import com.kakao.buy.checkout.login.BuyerUser
import com.kakao.buy.checkout.login.RecentTermsConditions
import com.kakao.buy.front.user.UserService
import grails.util.Environment
import org.slf4j.LoggerFactory
import org.springframework.security.core.Authentication
import org.springframework.security.core.userdetails.AuthenticationUserDetailsService
import org.springframework.security.core.userdetails.UserDetails
import org.springframework.security.core.userdetails.UsernameNotFoundException
import org.springframework.security.web.authentication.preauth.PreAuthenticatedAuthenticationToken

/**
 * 1. talk server에 talkUser정보 조회
 * 2. talkUser가 아니면 anonymous
 * 3. talkUser가 accountId가 없으면 talkUser
 * 4. talkUser가 accountId가 있으면 Account조회
 * 5. AccounUser이면 commerceUser 여부 체크
 */
public class CommercePreAuthenticatedUserDetailsService implements AuthenticationUserDetailsService<Authentication> {
	private static final logger = LoggerFactory.getLogger(CommercePreAuthenticatedUserDetailsService)

	UserService userService
	UserAuthService userAuthService

	@Override
	public UserDetails loadUserDetails(Authentication authentication) throws UsernameNotFoundException {
		PreAuthenticatedAuthenticationToken token = (PreAuthenticatedAuthenticationToken) authentication

		// mock 유저인 경우
		def mockUser = token.principal
		if (mockUser instanceof CommerceUser && mockUser.isMockInfo
				&& Environment.PRODUCTION != Environment.current) {
			return mockUser
		}

		PreAuthenticationInfo preAuthenticationInfo = token.principal as PreAuthenticationInfo
		return loadCommerceUser(preAuthenticationInfo)
	}

	/**
	 * 1. 톡유저조회: 존재여부 체크하여 role 결정
	 * 2. 계정조회: 실명인증, 가입가능연령 체크하여 role 결정
	 * 3. 구매하기유저조회: 약관동의 체크하여 role 결정
	 * @param preAuthenticationInfo
	 * @return
	 */
	CommerceUser loadCommerceUser(PreAuthenticationInfo preAuthenticationInfo) {
		TalkUser talkUser = userAuthService.getTalkUser(preAuthenticationInfo.userAuthType, preAuthenticationInfo.userToken)
		AccountUser accountUser = userAuthService.getAccountUser(talkUser?.accountId)
		BuyerUser buyerUser = userService.getBuyerUser(talkUser?.accountId)
		RecentTermsConditions recentTermsConditions = userService.getRecentTermsConditions()

		CommerceUser commerceUser = createCommerceUser(preAuthenticationInfo)
		commerceUser.setUserInfo(talkUser, accountUser, buyerUser, recentTermsConditions)
		if (commerceUser.hasRole(CommerceUserType.BUYER)) {
			userService.updateIfUserInfoChanged(commerceUser)
		}
		return commerceUser
	}

	static CommerceUser createCommerceUser(PreAuthenticationInfo preAuthenticationInfo) {
		CommerceUser commerceUser = new CommerceUser(
				userToken: preAuthenticationInfo.userToken,
				userAuthType: preAuthenticationInfo.userAuthType,
		)
		return commerceUser
	}
}
```

### 도메인 개체를 가져오는 Service 클래스

UserService.groovy
```groovy
...
	@Transactional(readOnly = true)
	def getBuyerUser(Long accountId) {
		if (!accountId) {
			return null
		}
		return BuyerUser.findByAccountId(accountId)
	}
...
```