BaseEntity.groovy
```groovy
package com.kakao.buy.experimental

/*
 * Non-concrete domain classes should be located in src/groovy
 * by Grails convention.
 */
abstract class BaseEntity implements Serializable {
	private static final long serialVersionUID = 201601041030L;

	def springSecurityService

	Long id
	Date createdAt
	String createdBy
	Date modifiedAt
	String modifiedBy

	static transients = [
	        'springSecurityService',
	]

	static constraints = {
		createdBy size: 0..64
		modifiedBy size: 0..64
	}

	static mapping = {
		/* These are invalid values:
		 *   version(true)
		 *   tablePerHierarchy(false)
		 */
		version true
		tablePerHierarchy false
	}

	def beforeInsert = {
		// Replaced by beforeValidate
		true
	}

	def beforeUpdate = {
		modifiedAt = modifiedAt ?: new Date()
		modifiedBy = modifiedBy ?: getLoggedInUsername()
	}

	def beforeValidate = {
		createdAt = createdAt ?: new Date()
		createdBy = createdBy ?: getLoggedInUsername()

		modifiedAt = modifiedAt ?: createdAt
		modifiedBy = modifiedBy ?: createdBy
	}

	private String getLoggedInUsername() {
		return (springSecurityService && springSecurityService.isLoggedIn()) ?
				springSecurityService.principal.username : 'unknown'
	}

}
```