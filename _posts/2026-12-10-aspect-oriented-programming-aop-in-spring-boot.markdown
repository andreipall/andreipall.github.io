---
layout: post
title:  "Aspect-Oriented Programming (AOP) in Spring Boot"
date:   2026-12-10 06:46:56
categories: Java
description: Aspect-Oriented Programming (AOP) in Spring Boot
keywords: [Andrei Pall, blog, mvc, maven, java, spring, framework]
excerpt: Aspect-Oriented Programming (AOP) is a programming paradigm that complements Object-Oriented Programming (OOP) by allowing developers to separate cross-cutting concerns from the core business logic of an application.
---
## **1. Introduction**

Aspect-Oriented Programming (AOP) is a programming paradigm that complements Object-Oriented Programming (OOP) by allowing developers to separate cross-cutting concerns from the core business logic of an application.

In traditional object-oriented programming, functionality such as logging, security, transaction management, and performance monitoring is often repeated across multiple classes and methods. This increases code duplication, reduces readability, and makes applications more difficult to maintain.

Spring Boot provides support for AOP through the Spring Framework, allowing developers to implement these functionalities independently without modifying the existing business logic.

Common use cases for AOP include:

- Logging and auditing
- Performance monitoring
- Authentication and authorization
- Transaction management
- Exception handling
- Caching
- Method execution monitoring
- Custom annotation processing
- REST API request monitoring

## **2. Understanding cross-cutting concerns**

A cross-cutting concern is a functionality that affects multiple components of an application but is not directly related to their primary business responsibilities.

Consider an application containing three services:

- `UserService`
- `ProductService`
- `OrderService`

Each service requires logging, security checks, and performance monitoring.

### **Traditional object-oriented approach**

Cross-cutting functionality is duplicated in each service.

### **Aspect-oriented approach**

Cross-cutting functionality is centralized in reusable aspects.

By using AOP, each service can focus exclusively on its business responsibilities, while aspects handle the shared functionality.

This follows the **Separation of Concerns (SoC)** and **Single Responsibility Principle (SRP)** design principles.

## **3. Core AOP concepts**

Before implementing AOP in Spring Boot, it is important to understand its fundamental terminology.

| Concept       | Description                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------------------- |
| Aspect        | A class containing cross-cutting functionality.                                                          |
| Join Point    | A point during program execution where advice can be applied. In Spring AOP, this is a method execution. |
| Advice        | The action executed at a join point.                                                                     |
| Pointcut      | An expression that determines which methods should be intercepted.                                       |
| Target Object | The original object whose methods are intercepted.                                                       |
| Proxy         | An object created by Spring to intercept method calls and apply advice.                                  |
| Weaving       | The process of linking aspects with target objects.                                                      |
| Introduction  | Adding additional interfaces and behavior to an advised object.                                          |

### **3.1. Aspect**

An aspect is a class that encapsulates functionality shared across multiple parts of an application.

An aspect is defined using the `@Aspect` annotation.

```
@Aspect
@Component
public class LoggingAspect {

}
```

The `@Aspect` annotation identifies the class as an aspect, while `@Component` registers it as a Spring-managed bean.

### **3.2. Join Point**

A join point represents a specific point during application execution.

Spring AOP supports method execution join points, such as:

```
userService.getUserById(10L);
```

The execution of this method can be intercepted by an aspect.

Unlike full AspectJ, Spring AOP does not directly support field access or constructor execution join points.

### **3.3. Pointcut**

A pointcut defines which methods should be intercepted.

For example:

```
execution(* com.example.demo.service..*.*(..))
```

This expression matches method executions in classes located inside the `service` package and its subpackages.

### **3.4. Advice**

Advice represents the code executed before, after, or around an intercepted method.

```
@Before("execution(* com.example.demo.service..*.*(..))")
public void beforeMethod() {
    System.out.println("Executing service method");
}
```

In this example, the advice executes before every matching service method.

## **4. How Spring AOP works internally**

Spring AOP uses a proxy-based architecture. Instead of always interacting directly with the original object, callers interact with a proxy created by the Spring container when the bean requires AOP interception.

The proxy intercepts method calls, executes the appropriate advice, and delegates execution to the original object.

Simplified execution flow of a method intercepted by Spring AOP.

### **4.1. JDK dynamic proxies**

JDK dynamic proxies are based on Java interfaces.

When interface-based proxying is used, Spring creates a proxy that implements the interfaces exposed by the target class.

```
public interface UserService {

    String getUser();
}
```

```
@Service
public class UserServiceImpl implements UserService {

    @Override
    public String getUser() {
        return "John";
    }
}
```

The proxy intercepts calls made through the exposed interfaces.

### **4.2. CGLIB proxies**

CGLIB proxies work by generating a subclass of the target class at runtime.

They do not require the target class to implement an interface.

```
@Service
public class UserService {

    public String getUser() {
        return "John";
    }
}
```

Spring Boot uses class-based CGLIB proxies by default for its AOP auto-configuration.

The proxy mechanism can be configured in `application.properties`:

```
spring.aop.proxy-target-class=true
```

To prefer JDK dynamic proxies when suitable interfaces exist:

```
spring.aop.proxy-target-class=false
```

| Feature                                    | JDK dynamic proxy        | CGLIB proxy       |
| ------------------------------------------ | ------------------------ | ----------------- |
| Mechanism                                  | Interface implementation | Class inheritance |
| Requires interface                         | Yes                      | No                |
| Can proxy final classes                    | Through interfaces       | No                |
| Can intercept final implementation methods | Through interfaces       | No                |
| Spring Boot AOP default                    | No                       | Yes               |

## **5. Configuring AOP in Spring Boot**

### **5.1. Maven dependency**

For a Spring Boot 3.x application, add the following dependency to `pom.xml`:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

For Spring Boot 4.x, the corresponding starter is:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aspectj</artifactId>
</dependency>
```

The starter provides the dependencies necessary for Spring AOP and AspectJ annotation support.

Spring Boot automatically configures AOP when the necessary dependencies are available.

In a standard auto-configured Spring Boot application, it is not necessary to explicitly use `@EnableAspectJAutoProxy`.

### **5.2. Recommended project structure**

Aspects should generally be organized in a dedicated package.

```
src/main/java/com/example/demo/
│
├── DemoApplication.java
│
├── aspect/
│   ├── LoggingAspect.java
│   ├── PerformanceAspect.java
│   └── AuditAspect.java
│
├── annotation/
│   ├── LogExecutionTime.java
│   └── Auditable.java
│
├── controller/
│   └── UserController.java
│
├── service/
│   └── UserService.java
│
├── repository/
│   └── UserRepository.java
│
├── entity/
│   └── User.java
│
├── exception/
│   └── GlobalExceptionHandler.java
│
└── config/
    └── SecurityConfig.java
```

This structure separates aspects and custom annotations from the business logic.

## **6. Types of advice in Spring AOP**

Spring AOP provides five main types of advice.

| Annotation        | Execution moment                                     |
| ----------------- | ---------------------------------------------------- |
| `@Before`         | Before the target method executes                    |
| `@After`          | After the method finishes, regardless of its outcome |
| `@AfterReturning` | After the method completes successfully              |
| `@AfterThrowing`  | After the method throws an exception                 |
| `@Around`         | Wraps and controls the method execution              |

### **Advice execution lifecycle**

Illustrative lifecycle for advice declared in a single aspect. Ordering across multiple aspects depends on their precedence.

### **6.1. Before advice —&#x20;**`@Before`

Before advice executes before the target method is invoked.

It is useful for logging, validation, authorization checks, and auditing.

```
package com.example.demo.aspect;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class LoggingAspect {

    private static final Logger logger =
            LoggerFactory.getLogger(LoggingAspect.class);

    @Before("execution(* com.example.demo.service..*.*(..))")
    public void logBefore(JoinPoint joinPoint) {

        logger.info("Executing method: {}",
                joinPoint.getSignature().toShortString());
    }
}
```

Consider the following service:

```
@Service
public class UserService {

    public String getUser() {
        return "John";
    }
}
```

When `getUser()` is invoked through the Spring proxy, the aspect produces:

```
Executing method: UserService.getUser()
```

The business logic executes after the advice completes.

Before advice cannot directly replace the returned result, but it can prevent method execution by throwing an exception.

### **6.2. After advice —&#x20;**`@After`

After advice executes regardless of whether the target method completes successfully or throws an exception.

```
@After("execution(* com.example.demo.service..*.*(..))")
public void logAfter(JoinPoint joinPoint) {

    logger.info("Method execution finished: {}",
            joinPoint.getSignature().toShortString());
}
```

Its behavior is similar to a `finally` block in Java.

```
try {
    // Execute business logic
} finally {
    // Execute after advice
}
```

It is useful for resource cleanup and execution tracking.

### **6.3. After returning advice —&#x20;**`@AfterReturning`

This advice executes only when the target method completes successfully.

It can also access the returned value.

```
@AfterReturning(
    pointcut = "execution(* com.example.demo.service..*.*(..))",
    returning = "result"
)
public void logAfterReturning(
        JoinPoint joinPoint,
        Object result) {

    logger.info("Method completed successfully: {}",
            joinPoint.getSignature().toShortString());
}
```

The `result` parameter contains the value returned by the intercepted method.

This advice is useful for successful operation auditing and result inspection.

Although it can inspect the returned object, it cannot replace the returned reference with a different object. For that purpose, `@Around` advice should be used.

### **6.4. After throwing advice —&#x20;**`@AfterThrowing`

This advice executes when an intercepted method terminates by throwing an exception.

```
@AfterThrowing(
    pointcut = "execution(* com.example.demo.service..*.*(..))",
    throwing = "exception"
)
public void logException(
        JoinPoint joinPoint,
        Throwable exception) {

    logger.error(
            "Exception in method: {}",
            joinPoint.getSignature().toShortString(),
            exception
    );
}
```

This approach centralizes exception logging without requiring repetitive `try-catch` blocks in every service.

The original exception continues to propagate to the caller unless other advice changes that behavior.

For REST API error responses, Spring's `@RestControllerAdvice` and `@ExceptionHandler` are generally more appropriate.

### **6.5. Around advice —&#x20;**`@Around`

Around advice is the most powerful and flexible type of advice.

It allows developers to:

- Execute code before and after a method.
- Control whether the target method executes.
- Modify method arguments.
- Modify the returned result.
- Measure execution time.
- Handle exceptions.

Unlike the other advice types, it uses `ProceedingJoinPoint`.

```
@Around("execution(* com.example.demo.service..*.*(..))")
public Object aroundMethod(
        ProceedingJoinPoint joinPoint) throws Throwable {

    logger.info("Before method execution");

    try {
        return joinPoint.proceed();
    } finally {
        logger.info("After method execution");
    }
}
```

The following statement invokes the next element in the advice chain, ultimately reaching the target method:

```
joinPoint.proceed();
```

If `proceed()` is not called, the target method will not execute.

This behavior is particularly useful when implementing caching or conditional execution.

## **7. Understanding pointcut expressions**

Spring AOP uses AspectJ pointcut expressions to determine which methods should be intercepted.

The general syntax of an `execution` expression is:

```
execution(
    modifiers-pattern?
    return-type-pattern
    declaring-type-pattern?
    method-name-pattern
    (parameter-pattern)
    throws-pattern?
)
```

The question marks indicate optional elements.

### **7.1. Understanding the expression syntax**

execution(\* com.example.demo.service..\*.\*(..))

**execution**

Matches method execution

**\***

Any return type

**com.example.demo.service..\***

Any class in the package or its subpackages

**\***

Any method name

**..**

Any number and type of arguments

### **7.2. Common pointcut expressions**

**Match all methods in a service package:**

```
execution(* com.example.demo.service.*.*(..))
```

**Include all subpackages:**

```
execution(* com.example.demo.service..*.*(..))
```

**Match only public methods:**

```
execution(public * com.example.demo.service..*.*(..))
```

**Match methods starting with&#x20;**`get`**:**

```
execution(* com.example.demo.service..*.get*(..))
```

**Match methods returning a String:**

```
execution(String com.example.demo.service..*.*(..))
```

**Match methods with no parameters:**

```
execution(* com.example.demo.service..*.*())
```

**Match methods with exactly one Long parameter:**

```
execution(* com.example.demo.service..*.*(Long))
```

**Match all methods inside a specific class:**

```
execution(* com.example.demo.service.UserService.*(..))
```

### **7.3. Pointcut designators**

Spring AOP supports several pointcut designators.

| Designator      | Description                                           |
| --------------- | ----------------------------------------------------- |
| `execution()`   | Matches method execution signatures.                  |
| `within()`      | Matches methods declared within specified types.      |
| `args()`        | Matches runtime argument types.                       |
| `this()`        | Matches the type of the proxy object.                 |
| `target()`      | Matches the type of the target object.                |
| `@annotation()` | Matches methods with a specific annotation.           |
| `@within()`     | Matches methods declared within annotated types.      |
| `@target()`     | Matches target objects whose class has an annotation. |
| `@args()`       | Matches annotations on runtime argument types.        |
| `bean()`        | Matches Spring beans by name.                         |

For example, to intercept Spring beans whose names end with `Service`:

```
@Before("bean(*Service)")
public void logService() {
    logger.info("Service method executed");
}
```

### **7.4. Combining pointcut expressions**

Pointcut expressions can be combined using logical operators.

| Operator | Meaning     |
| -------- | ----------- |
| `&&`     | Logical AND |
| `\\|\\|` | Logical OR  |
| `!`      | Logical NOT |

For example, intercept public service methods while excluding methods starting with `get`:

```
@Before(
    "execution(public * com.example.demo.service..*.*(..))" +
    " && !execution(* com.example.demo.service..*.get*(..))"
)
public void logModificationMethods() {
    logger.info("Executing non-getter service method");
}
```

## **8. Reusable pointcuts using&#x20;**`@Pointcut`

When multiple advice methods use the same pointcut expression, the expression can be extracted into a reusable pointcut.

```
@Aspect
@Component
public class LoggingAspect {

    private static final Logger logger =
            LoggerFactory.getLogger(LoggingAspect.class);

    @Pointcut("execution(* com.example.demo.service..*.*(..))")
    public void serviceMethods() {
    }

    @Before("serviceMethods()")
    public void logBefore(JoinPoint joinPoint) {

        logger.info("Starting: {}",
                joinPoint.getSignature().toShortString());
    }

    @After("serviceMethods()")
    public void logAfter(JoinPoint joinPoint) {

        logger.info("Finished: {}",
                joinPoint.getSignature().toShortString());
    }

    @AfterThrowing(
        pointcut = "serviceMethods()",
        throwing = "exception"
    )
    public void logException(
            JoinPoint joinPoint,
            Throwable exception) {

        logger.error("Service method failed: {}",
                joinPoint.getSignature().toShortString(),
                exception);
    }
}
```

The method annotated with `@Pointcut` serves as a named reference to the pointcut expression. Its body remains empty.

For larger applications, shared pointcuts can be defined in a dedicated class:

```
@Aspect
public class ApplicationPointcuts {

    @Pointcut("execution(* com.example.demo.service..*.*(..))")
    public void serviceLayer() {
    }

    @Pointcut("execution(* com.example.demo.repository..*.*(..))")
    public void repositoryLayer() {
    }

    @Pointcut("execution(* com.example.demo.controller..*.*(..))")
    public void controllerLayer() {
    }
}
```

Other aspects can reference these pointcuts:

```
@Before(
    "com.example.demo.aspect.ApplicationPointcuts.serviceLayer()"
)
public void logService() {
    logger.info("Executing service");
}
```

This approach reduces duplication and improves maintainability.

## **9. Accessing method information using JoinPoint**

The `JoinPoint` interface provides information about the intercepted method and its execution context.

| Method                     | Description                         |
| -------------------------- | ----------------------------------- |
| `getSignature()`           | Returns the method signature.       |
| `getSignature().getName()` | Returns the method name.            |
| `getArgs()`                | Returns the method arguments.       |
| `getTarget()`              | Returns the original target object. |
| `getThis()`                | Returns the proxy object.           |
| `getKind()`                | Returns the join point type.        |

Example:

```
@Before("execution(* com.example.demo.service..*.*(..))")
public void inspectMethod(JoinPoint joinPoint) {

    String methodName =
            joinPoint.getSignature().getName();

    String className =
            joinPoint.getTarget().getClass().getName();

    int argumentCount =
            joinPoint.getArgs().length;

    logger.info("Class: {}", className);
    logger.info("Method: {}", methodName);
    logger.info("Number of arguments: {}", argumentCount);
}
```

For a method such as:

```
public String getUserById(Long id) {
    return "John";
}
```

The output could be:

```
Class: com.example.demo.service.UserService
Method: getUserById
Number of arguments: 1
```

Avoid automatically logging all method arguments and return values in production environments, as they may contain passwords, authentication tokens, personal information, or other sensitive data.

## **10. Practical example: Measuring method execution time**

Performance monitoring is one of the most common use cases for AOP.

Instead of manually measuring execution time inside every service method, a dedicated aspect can perform this operation automatically.

### **10.1. Create the performance aspect**

```
package com.example.demo.aspect;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;

@Aspect
@Component
public class PerformanceAspect {

    private static final Logger logger =
            LoggerFactory.getLogger(PerformanceAspect.class);

    @Around("execution(* com.example.demo.service..*.*(..))")
    public Object measureExecutionTime(
            ProceedingJoinPoint joinPoint) throws Throwable {

        long startTime = System.nanoTime();

        try {

            return joinPoint.proceed();

        } finally {

            long duration = TimeUnit.NANOSECONDS.toMillis(
                    System.nanoTime() - startTime
            );

            logger.info(
                    "{} executed in {} ms",
                    joinPoint.getSignature().toShortString(),
                    duration
            );
        }
    }
}
```

### **10.2. Create the service**

```
package com.example.demo.service;

import org.springframework.stereotype.Service;

@Service
public class UserService {

    public String getUser() throws InterruptedException {

        Thread.sleep(500);

        return "John";
    }
}
```

### **10.3. Create the REST controller**

```
package com.example.demo.controller;

import com.example.demo.service.UserService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/api/user")
    public String getUser() throws InterruptedException {
        return userService.getUser();
    }
}
```

When accessing:

```
GET http://localhost:8080/api/user
```

The response is:

```
John
```

The application logs contain a message similar to:

```
UserService.getUser() executed in 502 ms
```

### **Performance aspect execution**

Illustrative timing. The actual duration depends on runtime conditions.

Using a `finally` block ensures that execution time is recorded even if the method throws an exception.

`System.nanoTime()` is preferred over `System.currentTimeMillis()` when measuring elapsed execution time because it uses a monotonic time source.

## **11. Creating custom annotations for AOP**

Intercepting every method in a package is not always desirable.

A more flexible approach is to create custom annotations that explicitly identify which methods should be intercepted.

### **11.1. Create a custom annotation**

```
package com.example.demo.annotation;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogExecutionTime {
}
```

The annotations have the following purposes:

| Annotation                            | Purpose                                    |
| ------------------------------------- | ------------------------------------------ |
| `@Target(ElementType.METHOD)`         | Restricts the annotation to methods.       |
| `@Retention(RetentionPolicy.RUNTIME)` | Makes the annotation available at runtime. |

### **11.2. Create the aspect**

```
package com.example.demo.aspect;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;

@Aspect
@Component
public class PerformanceAspect {

    private static final Logger logger =
            LoggerFactory.getLogger(PerformanceAspect.class);

    @Around(
        "@annotation(com.example.demo.annotation.LogExecutionTime)"
    )
    public Object logExecutionTime(
            ProceedingJoinPoint joinPoint) throws Throwable {

        long start = System.nanoTime();

        try {

            return joinPoint.proceed();

        } finally {

            long duration = TimeUnit.NANOSECONDS.toMillis(
                    System.nanoTime() - start
            );

            logger.info("{} executed in {} ms",
                    joinPoint.getSignature().toShortString(),
                    duration);
        }
    }
}
```

### **11.3. Apply the annotation**

```
@Service
public class UserService {

    @LogExecutionTime
    public String getUser() {

        return "John";
    }

    public String getEmail() {

        return "john@example.com";
    }
}
```

Only `getUser()` is intercepted by the custom performance aspect.

The `getEmail()` method executes normally.

This approach provides explicit control over which methods are monitored and avoids unnecessarily intercepting unrelated methods.

## **12. Practical example: Auditing with custom annotations**

AOP can also be used to record important business operations, such as creating, modifying, or deleting records.

### **12.1. Define an auditing annotation**

```
package com.example.demo.annotation;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Auditable {

    String action();
}
```

Unlike the previous annotation, this annotation accepts a parameter describing the operation.

### **12.2. Create the auditing aspect**

```
package com.example.demo.aspect;

import com.example.demo.annotation.Auditable;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class AuditAspect {

    private static final Logger logger =
            LoggerFactory.getLogger(AuditAspect.class);

    @AfterReturning("@annotation(auditable)")
    public void audit(
            JoinPoint joinPoint,
            Auditable auditable) {

        logger.info(
                "Audit action: {}, method: {}",
                auditable.action(),
                joinPoint.getSignature().toShortString()
        );
    }
}
```

The annotation is automatically bound to the `auditable` parameter, allowing the aspect to access its properties.

### **12.3. Apply the annotation to business methods**

```
@Service
public class UserService {

    @Auditable(action = "CREATE_USER")
    public void createUser() {
        // Create user
    }

    @Auditable(action = "UPDATE_USER")
    public void updateUser() {
        // Update user
    }

    @Auditable(action = "DELETE_USER")
    public void deleteUser() {
        // Delete user
    }
}
```

Example output:

```
Audit action: CREATE_USER, method: UserService.createUser()
Audit action: UPDATE_USER, method: UserService.updateUser()
Audit action: DELETE_USER, method: UserService.deleteUser()
```

In a production application, audit records could additionally contain the authenticated user's identity, operation timestamp, affected resource identifier, and operation outcome.

For compliance-sensitive auditing, use a persistent audit mechanism and account for transaction commits and rollbacks. A method returning successfully does not necessarily mean its database transaction has committed.

## **13. Controlling the execution order of aspects**

An application may contain multiple aspects that intercept the same method.

For example, a method could be intercepted by security, logging, performance monitoring, and auditing aspects.

Spring allows the execution order to be controlled using the `@Order` annotation.

```
@Aspect
@Component
@Order(1)
public class SecurityAspect {
    // Security advice
}
```

```
@Aspect
@Component
@Order(2)
public class LoggingAspect {
    // Logging advice
}
```

```
@Aspect
@Component
@Order(3)
public class PerformanceAspect {
    // Performance advice
}
```

Lower values represent higher precedence.

Higher-precedence around advice executes first on entry and last on exit.

The aspects behave like nested wrappers around the target method.

If the execution order is important, it should be explicitly configured rather than relying on the default ordering.

## **14. AOP functionality already provided by Spring**

Spring uses AOP internally to implement several widely used framework features.

| Annotation       | Functionality                                           |
| ---------------- | ------------------------------------------------------- |
| `@Transactional` | Database transaction management                         |
| `@Cacheable`     | Caching method results                                  |
| `@CacheEvict`    | Removing cached values                                  |
| `@Async`         | Asynchronous method execution                           |
| `@PreAuthorize`  | Method-level authorization                              |
| `@PostAuthorize` | Authorization based on method results                   |
| `@Retryable`     | Retrying failed operations with Spring Retry configured |

These features generally use proxy-based method interception in their default configurations.

### **14.1. Transaction management**

```
@Service
public class OrderService {

    @Transactional
    public void createOrder() {

        // Save order
        // Update inventory
        // Save payment information
    }
}
```

Spring automatically manages the transaction around the method.

Begin transaction

**Execute createOrder()**

Success

Commit transaction

Rollback condition

Roll back transaction

By default, Spring rolls back transactions for unchecked exceptions and errors, but not for all checked exceptions.

To also roll back for checked exceptions:

```
@Transactional(rollbackFor = Exception.class)
public void createOrder() throws Exception {
    // Business logic
}
```

### **14.2. Caching**

```
@Cacheable(value = "users", key = "#id")
public User getUserById(Long id) {

    return userRepository.findById(id)
            .orElseThrow();
}
```

When caching is enabled, Spring checks whether the result already exists in the cache.

If it exists, the method execution can be skipped.

If it does not exist, the method executes and the result is cached according to the cache configuration.

### **14.3. Method-level security**

```
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) {

    userRepository.deleteById(id);
}
```

When Spring Security method security is enabled, the authorization interceptor checks whether the authenticated user has the required role before executing the method.

For standard security requirements, Spring Security should be preferred over implementing custom authorization aspects.

## **15. Limitations of Spring AOP**

Although Spring AOP is powerful, its proxy-based architecture introduces several limitations.

### **15.1. Self-invocation problem**

One of the most important limitations is self-invocation.

Consider the following example:

```
@Service
public class UserService {

    public void processUser() {

        saveUser();
    }

    @LogExecutionTime
    public void saveUser() {

        // Save user
    }
}
```

When another Spring bean calls `processUser()`, the internal call to `saveUser()` does not pass through the Spring proxy.

Therefore, the performance aspect is not executed for `saveUser()`.

### **External method invocation**

### **Internal method invocation**

The same problem can occur with `@Transactional`, `@Async`, and `@Cacheable`.

**Recommended solution:**

Move the intercepted method into a separate Spring-managed service.

```
@Service
public class UserPersistenceService {

    @LogExecutionTime
    public void saveUser() {

        // Save user
    }
}
```

```
@Service
public class UserService {

    private final UserPersistenceService persistenceService;

    public UserService(
            UserPersistenceService persistenceService) {

        this.persistenceService = persistenceService;
    }

    public void processUser() {

        persistenceService.saveUser();
    }
}
```

The method call now passes through the proxy of `UserPersistenceService`, allowing the aspect to execute.

### **15.2. Private methods**

Private methods cannot be intercepted by Spring's proxy-based AOP.

```
@LogExecutionTime
private void saveUser() {
    // Business logic
}
```

CGLIB cannot override private methods, and JDK proxies only expose interface methods.

### **15.3. Final methods and classes**

CGLIB cannot intercept final methods because they cannot be overridden.

```
public final void saveUser() {
    // Business logic
}
```

Similarly, CGLIB cannot create subclasses of final classes.

JDK interface-based proxies can still intercept calls through an interface implemented by a final class.

### **15.4. Objects not managed by Spring**

AOP does not automatically apply to objects created manually using `new`.

```
UserService userService = new UserService();
```

The object is not automatically wrapped in a Spring AOP proxy.

Instead, obtain the service through dependency injection:

```
private final UserService userService;

public UserController(UserService userService) {
    this.userService = userService;
}
```

### **15.5. Constructors and static methods**

Spring AOP cannot directly intercept constructor executions or static method executions.

Full AspectJ weaving can be considered when these interception capabilities are required.

## **16. Spring AOP vs. AspectJ**

Although Spring AOP uses AspectJ annotations and pointcut expressions, the two technologies are not identical.

| Feature                         | Spring AOP      | AspectJ                    |
| ------------------------------- | --------------- | -------------------------- |
| Implementation                  | Runtime proxies | Bytecode weaving           |
| Method execution                | Supported       | Supported                  |
| Constructor interception        | No              | Yes                        |
| Field access interception       | No              | Yes                        |
| Private method interception     | No              | Yes                        |
| Static method interception      | No              | Yes                        |
| Self-invocation interception    | No              | Yes, with suitable weaving |
| Requires Spring-managed objects | Normally yes    | No                         |
| Configuration complexity        | Low             | Higher                     |
| Compile-time weaving            | No              | Yes                        |
| Load-time weaving               | No              | Yes                        |

Spring AOP is sufficient for most Spring Boot applications.

AspectJ is more appropriate when interception is required beyond the capabilities of Spring's proxy-based architecture.

Using `@Aspect` in Spring Boot does not automatically enable full AspectJ bytecode weaving.

## **17. Testing Spring AOP**

Aspects should be tested using Spring-managed beans because creating service objects manually bypasses the proxy mechanism.

For example, consider the following service:

```
@Service
public class UserService {

    @LogExecutionTime
    public String getUser() {
        return "John";
    }
}
```

A Spring Boot integration test can verify that the bean is proxied and that the performance advice produces the expected log message.

```
package com.example.demo;

import com.example.demo.service.UserService;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.aop.support.AopUtils;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.system.CapturedOutput;
import org.springframework.boot.test.system.OutputCaptureExtension;

import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest
@ExtendWith(OutputCaptureExtension.class)
class UserServiceTest {

    @Autowired
    private UserService userService;

    @Test
    void shouldExecutePerformanceAspect(
            CapturedOutput output) {

        assertTrue(AopUtils.isAopProxy(userService));

        String result = userService.getUser();

        assertEquals("John", result);

        assertTrue(
                output.getAll().contains(
                        "UserService.getUser() executed in"
                )
        );
    }
}
```

The following utility methods are useful when debugging AOP:

```
AopUtils.isAopProxy(userService);

AopUtils.isCglibProxy(userService);

AopUtils.isJdkDynamicProxy(userService);
```

Checking that an object is proxied is useful, but it does not by itself prove that a particular advice executed. Tests should also verify the observable behavior of the aspect.

## **18. Choosing the appropriate interception mechanism**

AOP is not the only mechanism available for implementing cross-cutting concerns in Spring Boot.

Spring also provides servlet filters, MVC interceptors, controller advice, and other specialized mechanisms.

### **Spring Boot REST API interception layers**

Simplified Spring MVC request flow. AOP can also intercept eligible controller and repository methods.

| Requirement                          | Recommended mechanism              |
| ------------------------------------ | ---------------------------------- |
| HTTP request and response processing | Servlet Filter                     |
| HTTP request authentication          | Spring Security                    |
| MVC controller request interception  | HandlerInterceptor                 |
| Service method logging               | Spring AOP                         |
| Method execution monitoring          | AOP or Micrometer                  |
| REST API exception responses         | `@RestControllerAdvice`            |
| Database transactions                | `@Transactional`                   |
| Method authorization                 | Spring Security                    |
| Method result caching                | Spring Cache                       |
| Custom business operation auditing   | Spring AOP                         |
| Distributed tracing                  | Micrometer Tracing / OpenTelemetry |

The appropriate mechanism depends on the application layer where the functionality needs to be applied.

## **19. Advantages and disadvantages of AOP**

**Advantages**

✓ Reduced code duplication

✓ Separation of concerns

✓ Improved maintainability

✓ Reusable functionality

✓ Centralized configuration

✓ Cleaner business logic

✓ Consistent auditing and logging

**Disadvantages**

− More complex execution flow

− More difficult debugging

− Proxy-related limitations

− Additional runtime overhead

− Hidden method behavior

− Potential ordering conflicts

− Risk of overly broad pointcuts

## **20. Best practices for Spring Boot AOP**

**1. Keep aspects focused on a single responsibility.**

Create separate aspects for logging, auditing, and performance monitoring rather than combining unrelated functionality in one class.

**2. Prefer custom annotations for selective interception.**

Custom annotations make intercepted methods easier to identify and provide more precise control.

```
@LogExecutionTime
@Auditable(action = "UPDATE_USER")
public void updateUser() {
    // Business logic
}
```

**3. Use specific pointcut expressions.**

Avoid unnecessarily broad expressions such as:

```
execution(* *(..))
```

Prefer expressions limited to the appropriate application layer.

```
execution(* com.example.demo.service..*.*(..))
```

**4. Avoid placing business logic inside aspects.**

Aspects should implement cross-cutting concerns rather than core application functionality.

**5. Use SLF4J instead of&#x20;**`System.out.println()`**.**

SLF4J provides configurable logging levels and integrates with Spring Boot's logging infrastructure.

**6. Protect sensitive information.**

Do not automatically log passwords, tokens, session identifiers, personal data, or confidential method arguments.

**7. Preserve exception behavior.**

Avoid silently swallowing exceptions in `@Around` advice. Doing so can interfere with transaction management and application error handling.

**8. Avoid unnecessary use of&#x20;**`@Around`**.**

Use the least powerful advice type that satisfies the requirement. If functionality only needs to execute before a method, use `@Before`.

**9. Keep aspects thread-safe.**

Spring aspect beans are normally singletons. Avoid storing request-specific or method-specific mutable information in instance variables.

For example, execution start times should be stored in local variables rather than fields.

**10. Prefer existing Spring functionality.**

Use Spring Security, Spring Cache, Spring transaction management, and Micrometer where appropriate instead of recreating their functionality through custom aspects.

**11. Test aspects through Spring-managed beans.**

Ensure integration tests verify that advice executes correctly, including successful and exceptional execution paths.

**12. Explicitly configure aspect ordering when necessary.**

This is especially important when combining auditing, transactions, authorization, and performance monitoring.

## **21. Conclusion**

Aspect-Oriented Programming is a powerful feature of Spring Boot that allows developers to implement cross-cutting concerns independently of the application's core business logic.

By using aspects, advice, pointcuts, and custom annotations, developers can build applications that are cleaner, more modular, reusable, and easier to maintain.

Spring AOP is particularly valuable in enterprise applications and REST APIs where logging, auditing, security, transaction management, and performance monitoring must be applied consistently across multiple components.

However, AOP should be used carefully. Excessive use can make application behavior less transparent and debugging more difficult. Developers must also understand the limitations of Spring's proxy-based architecture, especially self-invocation and method visibility restrictions.

For most Spring Boot applications, the recommended approach is to combine built-in Spring functionality with focused, annotation-based custom aspects for application-specific cross-cutting concerns.

## **22. Official documentation and additional resources**

- [Spring Framework — Aspect-Oriented Programming](https://docs.spring.io/spring-framework/reference/core/aop.html?utm_source=chatgpt.com)
- [Spring Boot — Aspect-Oriented Programming](https://docs.spring.io/spring-boot/reference/features/aop.html?utm_source=chatgpt.com)
- [Spring Framework — Declaring Pointcuts](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/pointcuts.html?utm_source=chatgpt.com)
- [Spring Framework — Declaring Advice](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html?utm_source=chatgpt.com)
- [Spring Framework — Proxying Mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html?utm_source=chatgpt.com)
- [Spring Framework — Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html?utm_source=chatgpt.com)
- [Spring Security — Method Security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html?utm_source=chatgpt.com)
- [AspectJ Documentation](https://eclipse.dev/aspectj/doc/latest/?utm_source=chatgpt.com)

*Article scope: The examples use Java, Maven, Spring Boot REST APIs, SLF4J, and annotation-based AOP. They are intended for Spring Boot 3.x and 4.x applications, with the corresponding starter dependency. The code examples are illustrative and have not been compiled or executed as part of this article.*
