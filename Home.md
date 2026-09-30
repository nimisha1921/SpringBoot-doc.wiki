# Welcome to the SpringBoot-doc interview guide questionaire

### 1. What is the main annotation used in main class of a Spring boot application ?
Ans : @SpringBootApplication - It is combination of following three annotation:-
>       @Configuration - Indicates that the class contains Spring bean definitions.
>       @ComponentScan - Tells Spring where to search for components such as:
>              @Component
>              @Service
>              @Controller
>              @Repository
>       @EnableAutoConfiguration - Tells Spring Boot to automatically configure beans based on:
>               1. Dependencies on the classpath
>               2. Existing beans
>               3. Configuration properties
>               4. Conditions

### 2. What is the significance of annotation @Primary and @Qualifier ?
> Ans: @Primary is used to specify the default bean that Spring should select when multiple beans of the same type are available. @Qualifier is used to explicitly specify which particular bean should be injected. So @Primary is useful for defining a default implementation, while @Qualifier provides fine-grained control at the injection point.
> | @Primary | @Qualifier |
> |----------|------------|
> | Defines the default choice | Defines the specific choice |
> | Used on the bean | Usually used at injection point |
> | Useful when one implementation is normally preferred | Useful when different consumers need different implementations |
> | Less explicit | More explicit |

### 3. How does Spring Security Filter Chain work ? 
### 4. What is IoC ?
> Ans: Inversion of Control means the responsibility for creating and managing objects is transferred from the application code to the Spring container.

### 5. What is Dependency Injection ?
> Ans: DI is the mechanism through which Spring provides required dependencies to a class.
>      Three common forms:
>        1. Constructor Injection(Recommended)
>        2. Setter based Injection
>        3. Field Injection

### 6. How does Spring resolves Circular dependency ?
### 7. What are the different types of cache in Hibernate ?



