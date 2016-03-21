Hibernate 또는 GORM 기반의 프로그래밍을 할 때, [[DTO]](http://martinfowler.com/eaaCatalog/dataTransferObject.html)를 사용하는 디자인 패턴은 장점이 별로 없다.

도메인 개체를 View Model로 사용하거나, JSON 이나 XML 로 변환하거나, 또다른 개체에 메쏘드 호출을 하며 파라미터로 사용하게 되는데, 이때 도메인 개체를 DTO 로 전환하여 사용하는 디자인 패턴을 사용하는 것은 잘못된 디자인이라고 본다. 조금 더 구체적으로 한정한다면, 공용 DTO 를 만들어 여러 경우에 사용하는 것은 잘못된 디자인이다.

DTO를 사용하는 것은 MyBatis 와 같은 SQL Mapper 기반의 프로그래밍을 할 때, 사용하였던 디자인 패턴을 ORM 에 적용한 것인데, 장점은 없고 심각한 결함들을 가져온다. 심각한 결함을 간단히 나열하면 다음과 같다.

* Hibernate, GORM 에서 아름답게 구현하여 제공하는 Lazy Loading, Joined Fetch 를 실질적으로 사용할 수 없게 만들어 버린다.
* Lazy loading 이 적용된 도메인 모델에 공용 DTO를 사용하는 것은 [N+1 Selects Problem](http://stackoverflow.com/questions/97197/what-is-the-n1-selects-issue) 을 만들어내는 주원인이다.
* 도메인 모델의 비즈니스 로직을 DTO에 한번 더 구현하게 만들고, 이러한 과정이 반복되면 비즈니스 로직을 담은 Service 클래스도 한번 더 중복으로 구현하게 된다.

Hibernate 또는 GORM 기반의 프로그래밍을 할 때에는, View Model 을 비롯해 대부분의 경우, Domain 모델 개체를 직접 사용하는 것이 적절하다. 이러한 사례들에 대해 더 구체적으로 살펴본다.

### 데이터를 조회하는 경우


###

### Open Session In View 패턴에서 방어적 프로그래밍

OSIV 패턴을 사용할 때, View 내부에서 도메인 모델을 변경하여 의도하지 않은 데이터수정이 발생하는 것을 방지하는 것을 고려할 수 있다. View Template 내부의 코드를 개발자가 직접 코딩하여 문제가 발생하지 않도록 코드를 관리하는 것이 일차적인 해결책이 될 것이다. 그러나 더 방어적인 안전장치를 두겠다면, DTO 를 사용하지 않고, 도메인 개체를 View Model 를 사용하면서, 다음과 같이 접근할 수 있다.

