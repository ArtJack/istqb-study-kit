# Chapter 1 Quiz: Fundamentals of Testing

Answer the questions first, then review the explanations.

## Questions

### Q1. What is the main purpose of testing?

A. To prove that the software has no defects  
B. To provide information about quality and risk  
C. To replace debugging  
D. To guarantee that users will like the product

**Correct answer:** B

**Explanation:** Testing provides evidence about quality and risk. It cannot prove there are no defects, and it does not replace debugging.

**Topic:** Purpose of testing

### Q2. Which sequence is most accurate?

A. Defect -> error -> failure  
B. Failure -> defect -> error  
C. Error -> defect -> failure  
D. Failure -> error -> defect

**Correct answer:** C

**Explanation:** A person makes an error, the error may introduce a defect, and the defect may cause a failure when the software runs.

**Topic:** Error, defect, and failure

### Q3. A tester finds that a checkout page shows the wrong total price. What is this observed incorrect behavior called?

A. Error  
B. Failure  
C. Root cause  
D. Test basis

**Correct answer:** B

**Explanation:** The incorrect behavior visible during execution is a failure. The defect is the underlying flaw, and the error is the human action that introduced it.

**Topic:** Failure

### Q4. Why is exhaustive testing usually impossible?

A. Testers do not have enough technical skill  
B. Developers should test everything instead  
C. There are too many combinations of inputs, paths, and conditions  
D. Automated tests always replace manual tests

**Correct answer:** C

**Explanation:** Most systems have too many possible combinations to test everything. Testers select tests based on risk, priority, and value.

**Topic:** Testing principles

### Q5. Which testing principle says that a small number of modules often contain many defects?

A. Defects cluster together  
B. Testing is context dependent  
C. Tests wear out  
D. Absence-of-errors is a fallacy

**Correct answer:** A

**Explanation:** Defect clustering means defects are often concentrated in particular areas, such as complex or frequently changed modules.

**Topic:** Testing principles

### Q6. What is debugging?

A. Designing test cases before execution  
B. Finding, analyzing, and fixing the cause of a failure  
C. Proving that a test passed correctly  
D. Planning the testing schedule

**Correct answer:** B

**Explanation:** Debugging is the activity of locating and fixing the cause of a failure. Testing can reveal the failure, but debugging addresses the cause.

**Topic:** Testing vs debugging

### Q7. What does "early testing saves time and money" mean?

A. Testing should only happen before requirements are written  
B. Defects found earlier are usually cheaper to fix  
C. Test execution should always be skipped near release  
D. Automation should be created before every requirement

**Correct answer:** B

**Explanation:** Finding problems early, such as during requirement review, can prevent costly rework later in the lifecycle.

**Topic:** Testing principles

### Q8. Which statement best explains "testing is context dependent"?

A. The same test strategy is best for every product  
B. Testing should be based on the product, risks, domain, and goals  
C. Only regulated products need testing  
D. Context does not matter if automation is used

**Correct answer:** B

**Explanation:** A medical system, banking app, game, and internal tool have different risks and needs. Testing must fit the context.

**Topic:** Testing principles

### Q9. Which activity is part of testing besides test execution?

A. Test analysis  
B. Ignoring requirements  
C. Removing all project risk  
D. Guaranteeing zero failures

**Correct answer:** A

**Explanation:** Testing includes activities such as planning, analysis, design, implementation, execution, and completion.

**Topic:** Test activities

### Q10. What does "absence-of-errors is a fallacy" mean?

A. A product can still fail business or user needs even if few defects are found  
B. If no defects are found, testing was unnecessary  
C. All products contain the same number of defects  
D. Testers should stop testing after the first passed test

**Correct answer:** A

**Explanation:** Software with few detected defects may still be the wrong product if it does not solve the user's problem.

**Topic:** Testing principles

