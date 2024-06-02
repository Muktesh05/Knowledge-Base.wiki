# Get Started with Spring Boot


Use application.yaml instead of application.json
Spring boot supports both yml and json format , rename the json file to yaml and make changes according to the yaml format  and restart the application.
 
 
Change the default tomcat server
 

You will need to update pom.xml, add the dependency for spring-boot-starter-jetty. Also, you will need to exclude default added spring-boot-starter-tomcat dependency.

`<dependency>`
    `<groupId>org.springframework.boot</groupId>`
    `<artifactId>spring-boot-starter-web</artifactId>`
    `<exclusions>`
        `<exclusion>`
            `<groupId>org.springframework.boot</groupId>`
            `<artifactId>spring-boot-starter-tomcat</artifactId>`
        `</exclusion>`
    `</exclusions>`
`</dependency>`
`<dependency>`
    `<groupId>org.springframework.boot</groupId>`
    `<artifactId>spring-boot-starter-jetty</artifactId>`
`</dependency>`
`In gradle,`

`configurations {​​​​`
    `compile.exclude module: "spring-boot-starter-tomcat"`
`}​​​​`
 
`dependencies {​​​​`
    `compile("org.springframework.boot:spring-boot-starter-web")`
    `compile("org.springframework.boot:spring-boot-starter-jetty")`
`}​​​​`


# Intro to SB and aspect oriented programming
AOP
AOP (Aspect-Oriented Programming) is a programming pattern that increases modularity by allowing the separation of the cross-cutting concern. These cross-cutting concerns are different from the main business logic. We can add additional behavior to existing code without modification of the code itself.

Spring's AOP framework helps us to implement these cross-cutting concerns.

Using AOP, we define common functionality in one place. We are free to define how and where this functionality is applied without modifying the class to which we are applying the new feature. The cross-cutting concern can now be modularized into special classes, called aspect.

There are two benefits of aspects:

First, the logic for each concern is now in one place instead of scattered all over the codebase.
Second, the business modules only contain code for their primary concern. The secondary concern has been moved to the aspect.
The aspects have the responsibility that is to be implemented, called advice. We can implement an aspect's functionality into a program at one or more join points.

Benefits of AOP
It is implemented in pure Java.
There is no requirement for a special compilation process.
It supports only method execution Join points.
Only run time weaving is available.
Two types of AOP proxy is available: JDK dynamic proxy and CGLIB proxy.


**Bean** - A spring Bean is a object of java class which is created by IOC.

![image](https://github.com/Muktesh05/Knowledge-Base/assets/20135725/f0baa522-079e-4737-a80e-31cbc4ae8834)

![image](https://github.com/Muktesh05/Knowledge-Base/assets/20135725/266fbcfa-4f7f-49d0-a6a0-0858f4a1c9b7)



Different Module in SB

![image](https://github.com/Muktesh05/Knowledge-Base/assets/20135725/0c54f3ba-0f4c-4b9b-b668-69f436a09dd0)


Difference Between autowiring and Inject

![image](https://github.com/Muktesh05/Knowledge-Base/assets/20135725/a3ef0c27-34d6-4f14-8e20-a141e19aefdc)








 


