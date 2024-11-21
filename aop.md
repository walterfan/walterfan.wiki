# AOP
## AOP overview

1. **AOP（Aspect - Oriented Programming）基本概念**
   - **定义**：AOP是一种编程范式，它允许将横切关注点（如日志记录、性能监控、事务管理等）从业务逻辑中分离出来，以提高代码的模块化程度和可维护性。简单来说，它是一种可以在不修改原始业务逻辑代码的情况下，对代码进行增强的技术。
   - **横切关注点示例**：以一个Web应用中的用户注册功能为例。业务逻辑主要是收集用户信息、验证信息、将用户数据保存到数据库等。但在这个过程中，可能还需要记录用户注册的时间（日志记录）、确保整个注册过程的事务完整性（事务管理）等。这些日志记录和事务管理的功能就是横切关注点，它们会横跨多个业务方法。

2. **AOP中的关键术语**
   - **切面（Aspect）**：是一个模块化的横切关注点，它包含了切点（Pointcut）和通知（Advice）。例如，一个日志记录切面包含了定义在哪些方法上执行日志记录（切点）以及如何进行日志记录（通知）的内容。
   - **切点（Pointcut）**：用于定义在哪些连接点（Join Point）上应用通知。连接点是程序执行过程中的一个点，如方法调用、方法执行、异常抛出等。切点可以通过表达式来指定，例如在Spring AOP中，可以使用AspectJ的切点表达式来指定哪些方法应该被拦截。例如，`execution(* com.example.service..*.*(..))`这个切点表达式表示拦截`com.example.service`包及其子包下的所有类的所有方法。
   - **通知（Advice）**：定义了在切点所指定的连接点上要执行的操作。常见的通知类型有：
     - **前置通知（Before Advice）**：在目标方法执行之前执行的通知。例如，在调用一个业务方法之前记录日志，记录方法开始执行的时间和参数等信息。
     - **后置通知（After Advice）**：在目标方法执行之后执行的通知，无论目标方法是否抛出异常都会执行。可以用于清理资源、记录方法执行结束的时间等。
     - **返回通知（After - Returning Advice）**：在目标方法正常返回后执行的通知。它可以访问目标方法的返回值，用于对返回值进行一些处理，比如对返回数据进行加密或者格式化。
     - **异常通知（After - Throwing Advice）**：在目标方法抛出异常时执行的通知。可以用于记录异常信息、进行异常处理或者通知监控系统。
     - **环绕通知（Around Advice）**：这是最强大的一种通知类型，它可以在目标方法执行前后都进行操作，类似于在目标方法外面包裹了一层代码。可以控制目标方法是否执行，以及在什么时候执行，还可以修改目标方法的参数和返回值。

3. **AOP在Java中的实现方式（以Spring AOP为例）**
   - **基于代理的实现**：Spring AOP默认使用动态代理来实现AOP。当一个目标对象（被代理的对象）需要被增强时，Spring会根据目标对象是否实现接口来选择使用JDK动态代理或者CGLIB代理。
     - **JDK动态代理**：如果目标对象实现了接口，Spring会使用JDK动态代理。它通过反射来生成一个代理类，这个代理类实现了目标对象的接口，并且在代理方法中可以调用通知和目标方法。例如，假设我们有一个`UserService`接口和它的实现类`UserServiceImpl`，当对`UserServiceImpl`进行AOP增强时，如果`UserServiceImpl`实现了`UserService`接口，Spring会使用JDK动态代理生成一个代理类，这个代理类也实现了`UserService`接口，并且在代理方法中可以插入通知逻辑和调用`UserServiceImpl`的方法。
     - **CGLIB代理**：如果目标对象没有实现接口，Spring会使用CGLIB代理。CGLIB是通过字节码增强技术来生成目标对象的子类，这个子类覆盖了目标对象的方法，并且在方法中可以插入通知逻辑和调用目标对象的方法。例如，对于一个没有实现接口的`OrderService`类，Spring会使用CGLIB生成一个`OrderService`的子类作为代理类，这个代理类的方法会包含AOP通知逻辑和对`OrderService`方法的调用。
   - **配置AOP**：在Spring中，可以通过XML配置或者注解来配置AOP。
     - **XML配置方式（较旧但仍可用）**：在Spring的配置文件中，可以定义切面、切点和通知。例如，定义一个日志记录切面：
       ```xml
       <aop:config>
           <aop:aspect id="loggingAspect" ref="loggingService">
               <aop:pointcut id="serviceMethods" expression="execution(* com.example.service..*.*(..))"/>
               <aop:before pointcut - ref="serviceMethods" method="logBefore"/>
           </aop:aspect>
       </aop:config>
       ```
       这里定义了一个名为`loggingAspect`的切面，引用了`loggingService`这个Bean（这个Bean中包含了通知方法），定义了一个切点`serviceMethods`，它会拦截`com.example.service`包及其子包下的所有类的所有方法，并且配置了一个前置通知，在拦截的方法执行之前会调用`loggingService`中的`logBefore`方法。
     - **注解方式（更常用）**：使用`@Aspect`注解来定义切面，`@Pointcut`注解来定义切点，`@Before`、`@After`等注解来定义通知。例如：
       ```java
       @Aspect
       @Component
       public class LoggingAspect {
           @Pointcut("execution(* com.example.service..*.*(..))")
           public void serviceMethods() {}
           @Before("serviceMethods()")
           public void logBefore(JoinPoint joinPoint) {
               System.out.println("方法开始执行: " + joinPoint.getSignature().getName());
           }
       }
       ```
       这里定义了一个名为`LoggingAspect`的切面类，使用`@Aspect`和`@Component`注解标记。`@Pointcut`注解定义了切点方法`serviceMethods`，切点表达式和前面XML配置中的一样。`@Before`注解应用在`logBefore`方法上，表示这是一个前置通知，会在`serviceMethods`切点所匹配的方法执行之前调用，并且可以通过`JoinPoint`参数获取方法相关的信息。

4. **AOP的优势和应用场景**
   - **优势**：
     - **代码分离和模块化**：将横切关注点从业务逻辑中分离出来，使得业务逻辑代码更加简洁、专注于核心业务。例如，将日志记录代码从业务方法中分离，业务方法只需要关注业务处理，而日志记录的代码可以在切面中统一管理。
     - **可维护性和可扩展性**：当需要修改横切关注点的功能时，比如修改日志记录的格式或者添加新的事务管理策略，只需要在切面中修改相关的通知代码，而不需要在每个业务方法中进行修改。这样可以大大减少代码的修改范围，提高代码的可维护性和可扩展性。
   - **应用场景**：
     - **日志记录**：在方法调用前后记录详细的日志信息，包括方法名称、参数、返回值、执行时间等，方便进行系统监控和故障排查。
     - **性能监控**：可以在方法执行前后记录时间，计算方法的执行时间，从而监控系统的性能瓶颈。对于性能较差的方法，可以针对性地进行优化。
     - **事务管理**：在涉及数据库操作的方法中，通过AOP来管理事务的开启、提交和回滚。例如，确保一组数据库操作要么全部成功（提交事务），要么全部失败（回滚事务），保证数据的一致性。
     - **权限验证**：在方法调用前验证用户是否具有访问该方法的权限。例如，在一个Web应用中，对于某些需要特定权限才能访问的接口，通过AOP在接口方法调用前进行权限验证。

## 切点

1. **Pointcut的定义**
   - Pointcut（切点）在AOP（面向切面编程）中是一个关键概念，它用于精准地定义在程序执行过程中的哪些“连接点”（Join Point）上应用“通知”（Advice）。连接点是程序执行过程中的一些特定的点，例如方法调用、方法执行、构造函数调用、属性访问等。而切点就是用来筛选出我们感兴趣的那些连接点的表达式或者规则。

2. **Pointcut示例 - 基于方法执行的切点（以Spring AOP为例）**
   - **简单的全匹配切点表达式**：
     - 假设我们有一个包`com.example.service`，里面包含了多个服务类，如`UserService`、`OrderService`等。如果我们想对这个包下的所有类的所有方法应用一个切面（例如日志记录切面），可以使用以下切点表达式：
       ```java
       @Pointcut("execution(* com.example.service..*.*(..))")
       public void serviceMethods() {}
       ```
       这里的`execution(* com.example.service..*.*(..))`就是切点表达式。`execution`表示我们关注的是方法执行这个连接点。`*`在不同位置有不同含义：第一个`*`表示返回类型任意；`com.example.service..`表示`com.example.service`包及其子包；第二个`*`表示类名任意；`*(..)`表示方法名任意且参数任意。这个切点表达式就筛选出了`com.example.service`包及其子包下所有类的所有方法执行这个连接点，只要方法执行就会触发对应的通知。
   - **基于方法名和参数的切点表达式**：
     - 假设我们只想对`UserService`类中以`get`开头的方法并且这个方法有一个`Long`类型的参数应用切面，切点表达式可以这样写：
       ```java
       @Pointcut("execution(* com.example.service.UserService.get*(Long))")
       public void getUserMethods() {}
       ```
       这里精确地指定了返回类型任意、类是`UserService`、方法名以`get`开头并且只有一个`Long`类型参数的方法执行这个连接点。
   - **基于方法返回值的切点表达式**：
     - 比如我们希望对`OrderService`类中返回`List<Order>`类型的方法应用切面，切点表达式可以是：
       ```java
       @Pointcut("execution(java.util.List<com.example.entity.Order> com.example.service.OrderService.*(..))")
       public void getOrderListMethods() {}
       ```
       这个表达式指定了返回类型是`java.util.List<com.example.entity.Order>`，类是`OrderService`，方法名任意且参数任意的方法执行这个连接点。

3. **Pointcut示例 - 其他类型的连接点和切点（AspectJ支持更多类型）**
   - **构造函数调用切点**：
     - 如果我们想在某个类的构造函数被调用时应用切面，例如对`Product`类的构造函数调用进行拦截，可以使用以下切点表达式（AspectJ语法）：
       ```java
       @Pointcut("initialization(com.example.entity.Product.new(..))")
       public void productConstructor() {}
       ```
       这里的`initialization`表示我们关注的是构造函数初始化这个连接点，`com.example.entity.Product.new(..)`表示`Product`类的构造函数调用，参数任意。
   - **属性访问切点**：
     - 假设我们有一个`Configuration`类，里面有一个`isDebugMode`属性，我们想在这个属性被访问（读取或者写入）时应用切面，可以这样写切点表达式（AspectJ语法）：
       ```java
       @Pointcut("get(int com.example.config.Configuration.isDebugMode) || set(int com.example.config.Configuration.isDebugMode)")
       public void debugModeAccess() {}
       ```
       这里的`get`和`set`分别表示属性读取和写入连接点，`int com.example.config.Configuration.isDebugMode`表示`Configuration`类中的`isDebugMode`属性（类型是`int`）的访问。

4. **Pointcut的作用和重要性**
   - **精准定位**：通过定义切点，我们可以精确地指定在程序的哪些位置应用切面逻辑。这使得我们可以有针对性地对特定的业务方法、特定的操作（如构造函数调用、属性访问等）进行增强，而不是对所有的连接点都应用相同的切面逻辑，从而避免不必要的性能开销和功能混乱。
   - **模块化和可维护性**：切点表达式将切面应用的位置规则集中定义，使得当业务逻辑发生变化或者我们需要调整切面应用的范围时，可以方便地在一个地方修改切点表达式，而不需要在每个切面通知代码中去判断是否应该应用这个切面。例如，如果我们将`UserService`类移动到了另一个包下，只需要修改对应的切点表达式中的包名部分，就可以正确地将切面应用到新位置的`UserService`类的方法上。

1. **execution表达式（最常用）**
    - **基本语法**：`execution(<修饰符模式>? <返回类型模式> <方法名模式>(<参数模式>) <异常模式>?)`。
    - **各部分含义**：
      - **修饰符模式**：通常可以是`public`、`private`、`protected`等访问修饰符，也可以使用`*`表示任意修饰符。不过在实际应用中，一般较少关注修饰符部分，更多关注返回类型、方法名和参数。例如，`public *`表示匹配所有公共方法。
      - **返回类型模式**：可以是具体的类型（如`int`、`String`等），也可以是`*`表示任意返回类型。如果是返回类型为某个接口或者抽象类的子类，还可以使用`+`表示。例如，`java.util.List<*>`表示返回类型是`java.util.List`接口的任意实现类的实例，其中元素类型任意；`+java.io.Serializable`表示返回类型是`java.io.Serializable`接口的任意子类。
      - **方法名模式**：可以是具体的方法名，也可以使用通配符。`*`表示任意方法名，`set*`表示以`set`开头的方法名，`*do`表示以`do`结尾的方法名等。例如，`*doSomething`表示所有以`doSomething`结尾的方法。
      - **参数模式**：可以是具体的参数类型，多个参数之间用逗号分隔。`()`表示无参数方法，`(..)`表示任意参数（包括无参数和有任意多个参数的情况），`(*)`表示有一个任意类型的参数。例如，`(int, java.lang.String)`表示有两个参数，第一个是`int`类型，第二个是`java.lang.String`类型的方法；`(..)`可以匹配像`method1()`、`method2(int)`、`method3(String, int, double)`等各种参数情况的方法。
      - **异常模式**：通常很少使用，用于指定方法可能抛出的异常类型。可以是具体的异常类型，也可以是`*`表示任意异常。例如，`throws java.io.IOException`表示方法可能抛出`java.io.IOException`异常。
    - **示例**：
      - `execution(public * com.example.service..*.*(..))`：表示匹配`com.example.service`包及其子包下所有类中的所有公共方法，方法的返回类型任意、参数任意。
      - `execution(* com.example.dao.UserDao.findUserById(int))`：表示匹配`com.example.dao.UserDao`类中名为`findUserById`且只有一个`int`类型参数的方法，返回类型任意。

2. **within表达式**
    - **基本语法**：`within(<类型表达式>)`。
    - **含义**：用于匹配指定类型内的连接点。主要用于指定包、类或者接口内部的方法调用等连接点。如果是包，会匹配包下所有类的所有方法；如果是类，会匹配类中的所有方法。
    - **示例**：
      - `within(com.example.service.*)`：表示匹配`com.example.service`包下所有类的所有方法（不包括子包）。
      - `within(com.example.dao.UserDao)`：表示匹配`UserDao`类中的所有方法。

3. **this和target表达式**
    - **基本语法**：`this(<类型表达式>)`和`target(<类型表达式>)`。
    - **含义**：
      - `this`用于匹配当前AOP代理对象的类型，`target`用于匹配目标对象（被代理的对象）的类型。它们在运行时判断代理对象或者目标对象是否是指定类型或者是指定类型的子类。
    - **示例**：
      - `this(com.example.service.UserService)`：如果当前AOP代理对象的类型是`UserService`或者是`UserService`的子类，就会匹配。通常用于判断代理后的对象是否符合某种类型条件，例如在一些复杂的代理场景下，确保只有特定类型的代理对象才应用某些切面逻辑。
      - `target(com.example.dao.BaseDao)`：如果目标对象（被代理的对象）的类型是`BaseDao`或者是`BaseDao`的子类，就会匹配。比如在数据库访问层的切面中，确保只有对特定类型的`BaseDao`及其子类对象的方法调用才应用切面逻辑。

4. **args表达式**
    - **基本语法**：`args(<参数类型表达式>)`。
    - **含义**：用于匹配方法参数类型是指定类型的连接点。和`execution`表达式中的参数模式不同，`args`更侧重于在运行时判断方法的实际参数类型是否符合指定的类型。
    - **示例**：
      - `args(int, java.lang.String)`：表示匹配有两个参数，且第一个参数是`int`类型，第二个参数是`java.lang.String`类型的方法连接点。它会在方法调用时检查实际传入的参数类型是否符合要求。

5. **@annotation表达式**
    - **基本语法**：`@annotation(<注解类型表达式>)`。
    - **含义**：用于匹配带有指定注解的方法。这在将切面逻辑和自定义注解相结合的场景中非常有用，例如，可以创建一个用于日志记录的注解，然后通过`@annotation`切点表达式来匹配所有带有这个日志记录注解的方法，并在这些方法上应用日志记录切面。
    - **示例**：
      - `@annotation(com.example.annotation.Loggable)`：表示匹配带有`com.example.annotation.Loggable`注解的方法。

这些语法可以单独使用，也可以组合使用，以更精确地定义切点，满足复杂的AOP应用场景。例如，可以通过`execution`和`@annotation`组合来定义一个切点，匹配带有某个注解且符合特定方法签名的方法，如`execution(* *(..)) && @annotation(com.example.annotation.Transactional)`，这个切点会匹配所有带有`com.example.annotation.Transactional`注解的方法，不管方法的返回类型和参数如何。