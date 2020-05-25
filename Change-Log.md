# 5.2.4

## Bug fixes
1. [Missing LSI Indexes Projection Settings](https://github.com/boostchicken/spring-data-dynamodb/issues/19)
2. [Failed to register dynamoDBMapperRef](https://github.com/boostchicken/spring-data-dynamodb/issues/25)
3. [Limit and Consistent Reads only works on GSIs](https://github.com/boostchicken/spring-data-dynamodb/issues/23)

## New Features
1. [Ability to apply filter expressions to a Query](https://github.com/boostchicken/spring-data-dynamodb/issues/27)

```	
@Query(fields = "leaveDate", limit = 1, filterExpression = "contains(#field, :value)",
			expressionMappingNames = {@ExpressionAttribute(key = "#field", value = "name")},
			expressionMappingValues = {@ExpressionAttribute(key=":value", value = "projection")})
	List<User> findByPostCode(String postCode);
```

2. [Support for Nested Repositories](https://github.com/boostchicken/spring-data-dynamodb/pull/24)
```
@EnableDynamoDBRepositories(basePackages = "org.socialsignin.spring.data.dynamodb.domain.sample", considerNestedRepositories = true)
```