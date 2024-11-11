# FAQ

## Synchronized 与 Lock 的区别

Synchronized 是重量级锁, 同步对象时, 对象头中的 mark word 指向对象对应的那个 monitor 的地址, 线程可以占有或者释放 monitor

Lock 是接口, 增加了适应性自旋锁, 轻量级锁和偏向销

## 在 Spring 容器中，Bean 的生命周期是怎样的

在 Spring 容器中，Bean 的生命周期包含一系列步骤，容器会负责从 Bean 的创建到销毁的整个过程。理解这些步骤有助于我们更好地控制和管理 Bean 的行为。以下是 Bean 在 Spring 容器中的生命周期：

### 1. 实例化（Instantiation）
   - Spring 容器扫描到一个类，并确定需要创建该类的实例时，会调用类的构造函数来实例化 Bean。这一步可以通过无参构造函数或工厂方法完成。

### 2. 属性填充（Dependency Injection）
   - 实例化后，Spring 容器会进行依赖注入，将所需的属性或依赖 Bean 注入到这个 Bean 中。这个过程涉及读取配置文件、注解等来确定需要注入的内容。

### 3. Bean 名称设置
   - 如果 Bean 实现了 `BeanNameAware` 接口，Spring 容器会调用该接口的 `setBeanName` 方法，将该 Bean 在容器中的名称传入。

### 4. Bean 工厂设置
   - 如果 Bean 实现了 `BeanFactoryAware` 接口，Spring 容器会调用该接口的 `setBeanFactory` 方法，将当前的 BeanFactory 实例传入，Bean 因此可以访问容器中的其他 Bean。

### 5. ApplicationContext 设置
   - 如果 Bean 实现了 `ApplicationContextAware` 接口，Spring 容器会调用该接口的 `setApplicationContext` 方法，将当前的 ApplicationContext 实例传入，使得 Bean 可以访问 Spring 上下文。

### 6. 初始化前处理（Post-Processing Before Initialization）
   - Spring 容器会检测是否有实现了 `BeanPostProcessor` 接口的 Bean，它们的 `postProcessBeforeInitialization` 方法会在 Bean 初始化之前执行，允许我们对 Bean 进行额外的处理。

### 7. 初始化（Initialization）
   - Spring 容器会调用实现 `InitializingBean` 接口的 Bean 的 `afterPropertiesSet` 方法。如果在 XML 配置中指定了 `init-method`，则会调用该方法。
   - 这个阶段可以用来完成 Bean 的初始化操作，比如设置默认值、检查必需的依赖项是否已注入等。

### 8. 初始化后处理（Post-Processing After Initialization）
   - BeanPostProcessor 接口的 `postProcessAfterInitialization` 方法会在 Bean 初始化后执行，以进一步对 Bean 进行处理。

### 9. Bean 使用阶段（Bean is Ready to Use）
   - 此时 Bean 已完全初始化，用户可以在业务代码中使用该 Bean。

### 10. 销毁（Destruction）
   - 当容器关闭时，会调用 Bean 的销毁方法。如果 Bean 实现了 `DisposableBean` 接口，Spring 会调用其 `destroy` 方法。同时，如果在 XML 中指定了 `destroy-method`，该方法也会被调用。
   - 在这个阶段，Bean 应该完成资源清理操作，比如关闭数据库连接、释放文件句柄等。

### Bean 生命周期的总结图示

1. **实例化 -> 依赖注入 -> 设置 Bean 属性 -> 初始化前处理 -> 初始化 -> 初始化后处理 -> 使用 Bean -> 销毁**

每一步都可以通过实现特定的接口或在配置中指定方法来进行自定义。

## 在 Spring 中的 AOP 是如何实现的

在 Spring 中，AOP（面向切面编程）是一种用于在程序运行过程中动态地将代码逻辑（称为“切面”）插入到现有方法或逻辑中的编程技术。AOP 主要用于实现横切关注点，例如日志记录、权限控制、事务管理等，这些功能在业务逻辑中是重复、独立的，但却需要在多个地方应用。

### 1. AOP 的基本概念

- **切面（Aspect）**：一个模块，它封装了横切关注点的实现。例如一个日志切面可以用于记录方法执行的开始和结束。
- **连接点（Join Point）**：程序执行的某个点，比如方法调用、异常抛出等。Spring AOP 支持的方法级别的连接点。
- **切入点（Pointcut）**：定义在哪些连接点执行切面。例如，日志切面可能仅应用到某些特定的业务方法上。
- **通知（Advice）**：在连接点上执行的操作。例如，在方法调用前后进行日志记录的操作。通知可以分为以下几种：
  - `Before`：方法执行前的通知。
  - `After`：方法执行后的通知。
  - `AfterReturning`：方法成功返回后的通知。
  - `AfterThrowing`：方法抛出异常后的通知。
  - `Around`：方法执行前后都执行的通知。
- **目标对象（Target Object）**：被增强的对象。AOP 会在运行时创建目标对象的代理对象，将切面逻辑织入其中。
- **织入（Weaving）**：将切面应用到目标对象的过程，Spring 使用动态代理来实现 AOP。

### 2. Spring AOP 的实现方式

Spring AOP 主要基于**动态代理**来实现 AOP 功能。它提供两种方式：

- **JDK 动态代理**：如果目标对象实现了接口，Spring 会使用 JDK 的动态代理生成代理对象。
- **CGLIB 动态代理**：如果目标对象没有实现接口，Spring 会使用 CGLIB 库生成目标对象的子类代理。

无论哪种方式，代理对象会拦截方法调用，在调用目标方法前后插入切面逻辑。

### 3. AOP 的实际应用示例

假设我们有一个服务类 `UserService`，它包含用户的业务逻辑。我们想在 `UserService` 的方法执行前后进行日志记录。

#### 3.1 定义业务类

```java
public class UserService {
    public void createUser(String username) {
        System.out.println("User created: " + username);
    }
}
```
#### 3.2 定义日志切面

我们可以定义一个日志切面，在方法执行前后输出日志。

```java
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class LoggingAspect {

    @Around("execution(* UserService.*(..))")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        System.out.println("Method " + joinPoint.getSignature().getName() + " is starting");

        Object result = joinPoint.proceed(); // 执行目标方法

        System.out.println("Method " + joinPoint.getSignature().getName() + " has finished");
        return result;
    }
}
```

 * @Aspect：声明这个类是一个切面。
 * @Around：定义环绕通知，execution(* UserService.*(..)) 表示匹配 UserService 中的所有方法。
 * ProceedingJoinPoint：用于获取方法的信息，并允许我们在方法执行前后插入逻辑。


#### 3.3 配置 Spring AOP

Spring Boot 中，Spring AOP 会自动检测到 @Aspect 注解，因此只需要在 Spring Boot 的应用类上加上 @EnableAspectJAutoProxy 即可。

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.EnableAspectJAutoProxy;

@SpringBootApplication
@EnableAspectJAutoProxy
public class AopExampleApplication {
    public static void main(String[] args) {
        SpringApplication.run(AopExampleApplication.class, args);
    }
}
```

#### 3.4 测试 AOP 功能

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class ApplicationRunner implements CommandLineRunner {

    @Autowired
    private UserService userService;

    @Override
    public void run(String... args) {
        userService.createUser("JohnDoe");
    }
}
```

#### 3.5 执行结果

运行应用时，日志切面会拦截 createUser 方法，并在方法执行前后输出日志：
```
Method createUser is starting
User created: JohnDoe
Method createUser has finished
```

### 4. 总结

Spring AOP 的实现过程概述如下：

 1. 定义切面类，包含切入点和通知逻辑。
 2. 配置 AOP（如果使用 Spring Boot，@EnableAspectJAutoProxy 可以自动配置）。
 3. 代理对象执行方法时触发切面逻辑，切面在连接点处注入通知。

这种 AOP 实现方式在解耦和减少重复代码方面非常有用，尤其适合需要多处重复实现的功能（如日志、事务、权限检查等）。

## spring boot 的启动过程 

Spring Boot 的启动过程是一个非常完整的生命周期管理过程，从准备环境、加载配置、初始化上下文到启动 Web 服务器，再到启动完成后等待请求处理。通过这种架构，Spring Boot 实现了高度的自动化和便捷的配置管理，使开发者能够快速构建、配置和启动应用。 启动过程涉及了多个组件的初始化与自动配置，但总体上可以分为几个主要步骤。从高层次来看，启动过程包括以下步骤：


**1. 准备阶段：启动类加载器与设置启动环境**

  
Spring Boot 应用程序从 main 方法启动。典型的启动类如下：

  
```
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```
 

* SpringApplication.run() 方法启动应用。这是 Spring Boot 应用的核心入口。
* SpringApplication **类**用于引导和配置 Spring 应用的上下文。


**主要执行步骤：**


* 检查运行环境，创建或识别 Spring 的 ApplicationContext。
* 通过 SpringApplication 的静态初始化代码加载默认的配置（例如 application.properties、application.yml）。


**2. 创建 SpringApplication 实例**


在 SpringApplication.run() 中，首先创建 SpringApplication 实例：


* 设置应用类型：Spring Boot 会根据类路径中的依赖自动判断应用是 Servlet 应用还是 Reactive 应用。
* 配置 ApplicationContext：选择合适的 ApplicationContext 类型。Web 应用默认使用 AnnotationConfigServletWebServerApplicationContext，非 Web 应用则使用 AnnotationConfigApplicationContext。
* 加载应用程序的初始化类：SpringApplication 会找到实现了 ApplicationContextInitializer 接口的所有类。

**3. 调用 run() 方法******

进入 run() 方法后，Spring Boot 执行启动的主要流程：

**3.1 创建并配置 Environment**

SpringApplication 会创建一个 Environment 对象，它表示当前应用的运行环境，包含系统属性、环境变量、命令行参数等。主要步骤包括：

* **加载外部配置**：例如 application.properties、application.yml 文件。
* 将命令行参数绑定到 Environment 中，允许在启动时传入参数来覆盖默认配置。


**3.2 创建 ApplicationContext**


SpringApplication 根据应用类型创建合适的 ApplicationContext，并将 Environment 与 ApplicationContext 进行关联。ApplicationContext 是 Spring 的核心容器，用于管理 Bean 生命周期与依赖注入等。


**3.3 准备 ApplicationContext******


在 ApplicationContext 初始化过程中，Spring Boot 会加载 Bean、执行配置文件并完成自动配置。


* **加载并注册所有 Bean**：@SpringBootApplication 注解会触发 @ComponentScan 扫描，注册应用中的所有组件（例如 @Component、@Service、@Repository 等）。

* **执行自动配置**：Spring Boot 自动配置通过 @EnableAutoConfiguration 注解激活，加载自动配置类并按条件初始化相关 Bean。比如，在类路径中有 spring-boot-starter-web 依赖时，Spring Boot 会自动配置 DispatcherServlet、EmbeddedWebServer 等 Web 相关的组件。

  


**3.4 加载 ApplicationRunner 和 CommandLineRunner**


• ApplicationRunner 和 CommandLineRunner 是 Spring Boot 提供的两个接口，它们允许在 Spring 应用启动后立即执行一些代码。

• CommandLineRunner 接收 String 类型的参数，ApplicationRunner 接收 ApplicationArguments 对象。


**3.5 初始化生命周期事件广播**

  
Spring Boot 使用 SpringApplicationRunListeners 监听应用启动的不同阶段并广播事件。这些事件包括：


• ApplicationStartingEvent：应用开始启动时发布。

• ApplicationEnvironmentPreparedEvent：Environment 准备完成时发布。

• ApplicationContextInitializedEvent：ApplicationContext 准备完成时发布。

• ApplicationPreparedEvent：ApplicationContext 加载完成，Bean 已经定义，但未实例化时发布。

• ApplicationStartedEvent：应用启动完成且所有 Bean 已实例化时发布。

• ApplicationReadyEvent：应用完全启动并准备好处理请求时发布。

• ApplicationFailedEvent：应用启动失败时发布。



开发者可以通过实现 ApplicationListener 来监听这些事件并执行相应的操作。

  
**4. 刷新 ApplicationContext**
  

在 ApplicationContext 完成准备后，Spring Boot 会调用 ApplicationContext 的 refresh() 方法。这一步非常重要，因为它会完成以下几件事：

  

* 初始化所有单例 Bean。
* 扫描并注册所有 Bean，并进行依赖注入。
* 注册 BeanPostProcessor 和 BeanFactoryPostProcessor，实现 Bean 的进一步初始化。


这一步完成后，应用的主配置类、所有依赖的 Bean 和相关的自动配置都已初始化并加载。

  
**5. 启动 Web 服务器（Web 应用特有）**


如果是 Web 应用，Spring Boot 会启动内嵌的 Web 服务器（如 Tomcat、Jetty 或 Undertow），并将 DispatcherServlet 注册到 Servlet 上下文中：


* 内嵌服务器实例化并启动：比如，TomcatServletWebServerFactory 会启动嵌入式 Tomcat。
* 配置 DispatcherServlet：Spring Boot 自动为 Web 应用注册一个 DispatcherServlet 来处理 HTTP 请求。

  
**6. 调用 CommandLineRunner 和 ApplicationRunner**


当 Spring 应用启动完成后，Spring Boot 会检查并执行所有实现了 CommandLineRunner 和 ApplicationRunner 的 Bean。


* 如果应用中定义了多个 CommandLineRunner 或 ApplicationRunner，可以通过 @Order 注解控制它们的执行顺序。


**7. 应用进入运行状态**


到这里，Spring Boot 应用已完全启动，所有 Bean 已初始化并准备好接收请求。此时，应用进入运行状态，等待处理客户端请求。

 
**8. 关闭应用程序（Graceful Shutdown）**

  
当应用程序接收到关闭信号（例如 SIGTERM），Spring Boot 会执行关闭过程：

* **调用** DisposableBean **的** destroy() **方法**：会释放资源和执行 Bean 的清理操作。
* **关闭 Web 服务器**：如果应用是 Web 应用，Spring Boot 会优雅地关闭 Web 服务器并等待当前请求处理完成。
* **发布** ContextClosedEvent **事件**：让监听器可以响应关闭事件。
* **销毁** ApplicationContext：销毁所有 Bean，并清理 ApplicationContext 中的资源。