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



