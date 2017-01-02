# 目录
  *  目录
  *  简介
  *  起步
  *  Spring Boot 核心
  *  Spring Boot web开发
  *  Spring Boot数据访问
  *  Spring Boot开发部署与测试
  *  应用监控
  
# 简介
  Spring Boot本身并不提供Spring框架的核心特性以及扩展功能，只是用于快速、敏捷地开发新一代基于Spring框架的应用程序。它并不是用来替代Spring的解决方案，而是和Spring框架紧密结合用于提升Spring开发者体验的工具。同时它集成了大量常用的第三方库配置（例如Jackson, JDBC, Mongo, Redis, Mail等等），Spring Boot应用中这些第三方库几乎可以零配置的开箱即用（out-of-the-box），大部分的SpringBoot应用都只需要非常少量的配置代码，开发者能够更加专注于业务逻辑。Spring Boot使用“习惯优于配置”的理念，让项目快速运行起来。

# 起步
 1. 新建一个普通的maven项目（maven-archetype-quickstart）
 2. 在pom.xmlz文件中添加如下依赖
   ```java
   <!--1-->
  <parent>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-parent</artifactId>
      <version>1.4.2.RELEASE</version>
  </parent>
  
  <!--2-->
  <dependencies>
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
      </dependency>
  </dependencies>
   ```
 3. 新建一个java类,类名上使用`@SpringBootApplication`注解，代码如下
   ```java
    @RestController // 3
    @SpringBootApplication // 4
    public class Application
    {
        public static void main(String[] args)
        {
            SpringApplication.run(Application.class, args);
        }
    }
   ```

 4. 运行，右键——>Run As——>Application.main()
 


----------


#### 注释
1. 添加Spring Boot的父级依赖，这样当前行项目就是Spring Boot项目了
2. 在dependencies添加Web支持的starter pom，添加Web的依赖。添加了spring-boot-starter-web依赖，会自动添加tomcat和Spring MVC的依赖，Spring Boot会对Tomcat和Spring MVC进行自动配置
3. @RestController注解：是Spring提供的注解，是@Controller和@ResponseBody的结合体，两个标注合并起来的作用。
4. @SpringBootApplication注解：是Spring boot的核心注解，组合了@SpringBootConfiguration、@EnableAutoConfiguration、@ComponentScan。其中，@SpringBootConfiguration又组合了@Configuration注解。在入口类上使用@SpringBootConfiguration+@EnableAutoConfiguration+@ComponentScan，效果等同于使用@SpringBootApplication。@EnableAutoConfiguration让Spring Boot根据类路径中的jar包依赖为当前项目进行自动配置。

    Spring Boot会自动扫描@SpringBootApplication所在类的同级包以及下级包里的Bean,建议Spring Boot项目的入口类放置在groupId+arctifactID组合的包名下。

----------
