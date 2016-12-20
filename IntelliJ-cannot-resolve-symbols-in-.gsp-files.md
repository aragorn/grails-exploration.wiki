## IntelliJ cannot resolve symbols in .gsp files

IntelliJ 가 .gsp view 파일 내에서 사용한 symbol 을 resolve 하지 못하는 경우가 있다. IntelliJ 가 symbol 을 찾아낼 수 있도록 설정하려면, 다음의 것들을 지켜야 한다.

```groovy
    render(view: "/theme1/show", model:[payment: dto])
```

* view 를 지정할 때, .gsp 확장자를 덧붙이지 않아야 한다. .gsp 확장자를 덧붙이면, view와 controller의 연결을 올바르게 하지 못한다.
* view 의 이름을 literal string 으로 지정한다. ${variable} 형식으로 interpolate 된 string 을 사용하지 않아야 한다.
    이것을 지키지 않으면, view 에서 연결된 controller, action 을 바로 찾지 못한다. 그러나 symbol resolve 기능은 작동한다.
* model 을 지정할 때, inline 으로 정의한 Map 을 넘겨야 한다. render() 호출 앞에서 정의한 Map 을 넘기면 symbol 을 찾지 못한다.
* model 의 value 에 해당하는 개체들의 type 을 action method 내에서 명시한다.

다음의 것은 굳이 지키지 않아도 된다.
* model Map 의 key, value 에서 value 의 데이터형을 명시적으로 선언하기

다음의 코드를 참고하면 된다.

```groovy
	def form() {
		ViewType viewType = ViewType.of(request)
		Channel channel = Channel.of(params['channel'] as Long, viewType)
		Long orderId = params['id'] as Long
		OrderClaimType claimType = OrderClaimType.of(params['type'] as String)

		ClaimForm claimForm = claimService.getInfoToRequestClaim(orderId, claimType)
		if (claimForm.status != GiveBackResult.SuccessValidation) {
			throw new GeneralException(claimForm.status)
		}

		withFormat {
			html {
				switch (channel.id) {
					case 1L:
						Map info = claimService.getInfoToRequestClaim0(orderId, claimType)
						if (info.status != GiveBackResult.SuccessValidation) {
							throw new GeneralException(info.status)
						}
						render(view: "/claim/1/form",
								model: [channel                 : channel, viewType: viewType,
								        title                   : "${claimType.label}요청",
								        claimType               : claimType,
								        selected                : info.selected,
								        orders                  : info.orders as Collection<Order>,
								        claimCodes              : info.claimCodes as List<OrderClaimCode>,

								        seller                  : info.seller,
								        returnShippingFeeAmount : info.returnShippingFeeAmount,
								        returnShippingFeeMethods: info.returnShippingFeeMethods,
								        returnSellerAddress     : info.returnSellerAddress as SellerAddress,
								        deliveryServiceCompanies: info.deliveryServiceCompanies,
								]
						)
						break
					case 3L:
						/* 카카오파머는 클레임 배송비 지불 방식을 '판매자에게 직접 송금'으로만 한정한다.
						 * http://jira.daumkakao.com/browse/BUY-1633?filter=26962
						 */
						claimForm.claimShippingFeeMethods = [ClaimShippingFeeMethod.DirectAmount]
						String layout = 'main.farmer'
						render(view: "/claim/3/form", layout: layout,
								model: [channel  : channel, viewType: viewType,
								        title    : "${claimType.label}요청",
								        claimType: claimType,
								        claimForm: claimForm,
								]
						)
						break
					default:
						String layout = (channel.id == 3L ? 'main.farmer' : 'main.v2.header')
						render(view: "/claim/form", layout: layout,
								model: [channel  : channel, viewType: viewType,
								        title    : "${claimType.label}요청",
								        claimType: claimType,
								        claimForm: claimForm,
								]
						)
				}
			}
			json {
				JSON.use('deep')
				render([channel  : channel, viewType: viewType,
				        title    : "${claimType.label}요청",
				        claimType: claimType,
				        claimForm: claimForm,
				] as JSON)
			}
			hal {
				JSON.use('deep')
				render([channel  : channel, viewType: viewType,
				        title    : "${claimType.label}요청",
				        claimType: claimType,
				        claimForm: claimForm,
				] as JSON)
			}
		}

	}
```

```groovy
	def form() {
		Long orderId = params['id'] as Long
		DeliveryOrder order = DeliveryOrder.get(orderId)
		ViewType viewType = ViewType.of(request)
		Channel channel = Channel.of(params['channel'] as Long, viewType)
		CommerceUser commerceUser = buyerSecurityService.getUser()

		GiveBackResult result = shippingService.validateOrderForReceiverToInputOrUpdate(order, commerceUser)
		String layout = {
			switch (channel?.id) {
				case 1L: return 'main.gift'
				case 3L: return 'main.farmer'
				default: return 'main.v2.header'
			}
		}.call()
		withFormat {
			html {
				if (result != GiveBackResult.SuccessValidation) {
					throw new IgnorableFrontException(result.label)
				}

				boolean isMemberOfBuy = (commerceUser.hasRole(CommerceUserType.BUYER))
				boolean hasAddressList = shippingService.hasUserAddress(commerceUser?.accountId)
				Map chainedParams = chainModel?.params ?: [:]
				switch (channel.id) {
					case 1L:
						render(view: "/shipping/1/form", model: [
								order         : order,
								isMemberOfBuy : isMemberOfBuy,
								hasAddressList: hasAddressList,
								params        : chainedParams,
								giveback      : chainModel?.giveback,
								channel       : channel
						])
						break
					default:
						render(view: "/shipping/form", layout: layout, model: [
								order         : order,
								title         : "배송지수정",
								viewType      : viewType,
								isMemberOfBuy : isMemberOfBuy,
								hasAddressList: hasAddressList,
								params        : chainedParams,
								giveback      : chainModel?.giveback,
								channel       : channel
						])
				}
			}
			json {
				String redirect = null
				Boolean suppressAlert = false
				if (result == GiveBackResult.SuccessValidation) {
					redirect = grailsLinkGenerator.link(
							url: '/shipping/' + channel.id + '/form/' + orderId
					)
					suppressAlert = true
				}

				render JsonUtil.toJson([
						"status"        : result.id,
						"message"       : result.label,
						"redirect"      : redirect,
						"suppress_alert": suppressAlert,
				])
			}
		}
	}
```
