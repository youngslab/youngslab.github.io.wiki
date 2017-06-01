

# Unit Test Naming


# [7 Popular Unit Test Naming Conventions](https://dzone.com/articles/7-popular-unit-test-naming)

1. MethodName_StateUnderTest_ExpectedBehavior
  - isAdult_AgeLessThan18_False

2. MethodName_ExpectedBehavior_StateUnderTest
  - isAdult_False_AgeLessThan18

3. test[Feature being tested]: 
  - testIsNotAnAdultIfAgeLessThan18

4. Feature to be tested: IsNotAnAdultIfAgeLessThan18
  - FailToWithdrawMoneyIfAccountIsInvalid

5. Should_ExpectedBehavior_When_StateUnderTest: 
  - Should_ThrowException_When_AgeLessThan18

6. When_StateUnderTest_Expect_ExpectedBehavior: 
  - When_AgeLessThan18_Expect_isAdultAsFalse

7. Given_Preconditions_When_StateUnderTest_Then_ExpectedBehavior: (BDD)
  - Given_UserIsAuthenticated_When_InvalidAccountNumberIsUsedToWithdrawMoney_Then_TransactionsWillFail 

