###Spring Framework Basics



##Explain Spring Framework in your own words. Give three reasons a Java team might use it.

Spring Framework is a Java framework that helps developers to build applications in an easier and more organized way. It manages objects and their dependencies, so developers don't have to handle everything manually.
Three reasons to use Spring:
1. Loose coupling
2. Dependency Injection
3. Easy Testing





##What is the difference between IoC and DI? 

IoC (Inversion of Control) is a principle where the responsibility of creating and managing objects is transferred from the application code to the Spring container.
DI (Dependency Injection) is a technique used to achieve IoC. Instead of a class creating its own dependent objects, those objects are provided from outside.




## Explain the role of BeanFactory and ApplicationContext. 

Both BeanFactory and ApplicationContext are Spring containers responsible for managing beans and their dependencies.
BeanFactory is the basic Spring IoC container. It creates and manages beans. It provides basic dependency management.
ApplicationContext is an advanced container built on BeanFactory. It provides additional features like event handling, resource loading and internationalization. It is commonly used in modern Spring applications.




##What is a Spring bean? How can a class become a bean? 

A Spring Bean is simply an object that is created, managed and maintained by the Spring IoC container.
A class can become a Spring Bean in different ways:
1. Using @Component
2. Using @Service
3. Using @Repository
4. Using @Bean inside a configuration class.
5. Using XML configuration.




##Compare constructor injection, setter injection and field injection.

#Constructor Injection

Dependencies are provided through the class constructor.
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}


#Setter Injection

Dependencies are provided through setter methods.
class StudentService {

    private StudentRepository repository;

    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }
}


#Field Injection

Dependencies are injected directly into class variables using @Autowired.
class StudentService {

    @Autowired
    private StudentRepository repository;
}





##What is the difference between @Component, @Service and @Repository?

All three annotations are used to register classes as Spring Beans through component scanning, but they represent different responsibilities.

@Component is a general-purpose annotation used for classes that need to be managed by Spring.
@Service is used for service-layer classes usually contains business logic.
@Repository is used for database or persistence-layer classes. Represents classes responsible for data access.




##When would you use @Bean instead of @Component? 

We use @Bean when we want to create and register an object manually inside a configuration class.
It is especially useful when
- We are working with third-party library classes.
- We cannot modify the original class to add @Component.
- We need more control over how an object is created.



##What is the default bean scope? Explain singleton scope accurately. 

The default bean scope in Spring is Singleton.
In Singleton Scope, Spring creates only one instance of a particular bean definition within a Spring IoC container. Whenever that bean is requested from the same container, the same instance is returned.




##How can Spring resolve two beans of the same interface type?

Spring can solve this using @Qualifier or @Primary.
@Qualifier selects a specific bean.
@Primary marks the preferred bean when multiple candidates exist.





##Name the major stages in a simplified Spring bean lifecycle. 

1. Bean Instantiation
2. Dependency Injection
3. Initialization
4. Bean Ready for Use
5. Destruction




###Coding Tasks



##Create a CourseRepository interface and two implementations. Inject one into CourseService using constructor injection.




##CourseRepository.java

package com.java.spring.repository;

public interface CourseRepository {
    void displayCourses();
}



##OfflineCourseRepository.java

package com.java.spring.repository;

import org.springframework.stereotype.Component;

@Component
public class OfflineCourseRepository implements CourseRepository{
    @Override
    public void displayCourses() {
        System.out.println("Displaying offline courses");
    }
}





##OnlineCourseRepository.java


package com.java.spring.repository;

import org.springframework.stereotype.Component;

@Component
public class OnlineCourseRepository implements CourseRepository{
    @Override
    public void displayCourses() {
        System.out.println("Displaying online courses");
    }

}




##CourseService.java


package com.java.spring.service;

import com.java.spring.repository.CourseRepository;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class CourseService {
    private final CourseRepository courseRepository;

    // Constructor Injection
    public CourseService(
            @Qualifier("onlineCourseRepository")
            CourseRepository courseRepository) {

        this.courseRepository = courseRepository;
    }

    public void showCourses() {
        courseRepository.displayCourses();
    }
}



##AppConfig.java


package com.java.spring.config;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan(basePackages = "com.java.spring")
public class AppConfig {
}




##Main.java


package com.java.spring;

import com.java.spring.config.AppConfig;
import com.java.spring.service.CourseService;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

//TIP To <b>Run</b> code, press <shortcut actionId="Run"/> or
// click the <icon src="AllIcons.Actions.Execute"/> icon in the gutter.
public class Main {
    public static void main(String[] args) {

        AnnotationConfigApplicationContext context =
                new AnnotationConfigApplicationContext(AppConfig.class);

        CourseService service = context.getBean(CourseService.class);

        service.showCourses();


        context.close();
    }
}


