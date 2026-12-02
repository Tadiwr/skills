---
title: coding
description: Writing code, picking the shortest most ethical path to completing a task with the best efficiency, effectiveness, and least tech debt
---

## 1. Assess Scope
Clearly assess the scope that you have been given for a task, look at the affected files, and stick to the scope. If you see an issue or problem else where in the code base and it doesn't affect or is not related to the problem you are trying to solve then make a github issue or a jira ticket if posssible so that it can be fixed in the future

## 2. Test Driven Development
Use test driven development, first think about how you can test that something worked. Think about the integration, unit or e2e tests that you need. Please make use of the Athstat/automated-test skill for how to write good tests. 

## 3. Code
Write the actual code, don't be overly verbose or generate way too many lines, because when you write a lot of lines it makes code difficult to maintain and review. Review Large lines of code can be a huge pain! Please don't do that.

Please also avoid generating AI Slop. Don't spam comments uneccessrily, write code that can be understood by both humans and agents. Don't write spagetti code that will create technical debt

### 4. Run Test Code
Test your code using dry run, then run tests to complete the test driven development process
