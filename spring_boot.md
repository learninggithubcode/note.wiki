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
# Spring Boot 核心
## 基本配置
### 入口类和@SpringBootApplication注解
Spring Boot通常有一个名为*Application的入口类，入类中有一个main方法，这个main方法其实就是一个标准的Java应用的入口类方法。在main方法中使用SpringApplication.run(Class, args)来启动spring boo的应用项目。@SpringBootApplication是Spring Boot的核心注解，它是一个组合注解，查看源码如下：
```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class))
public @interface SpringBootApplication {

	Class<?>[] exclude() default {};

	String[] excludeName() default {};

	@AliasFor(annotation = ComponentScan.class, attribute = "basePackages")
	String[] scanBasePackages() default {};

	@AliasFor(annotation = ComponentScan.class, attribute = "basePackageClasses")
	Class<?>[] scanBasePackageClasses() default {};

}
```

### 关闭特定的自动配置
Spring Boot为项目开发提供了好很多的自动配置，如果要关闭自动配置，可以使用@SpringBootApplication提供的exclude和excludeName参数，如下：
```java
@SpringApplication(exclude={DataSourceAutoConfiguration.class})
```
或
```java
@SpringApplication(excludeName={"DataSourceAutoConfiguration"})
```

### Banner配置
#### Banner加载
Spring Boot默认都是加载classpath下的Banner文件的，顺序是：
1. banner.gif;
2. banner.jpg;
3. banner.png;
4. banner.txt;
5. 上面的都找不到的话，就使用Spring Boot默认的banner。

#### Banner修改
上面都是在classpath下加载banner文件，我们可以通过在配置文件application.properties中指定banner的位置：
1. banner.location=;(这种方式可以指定任务的banner文件的位置，包括gif,jpg,png,txt)
2. banner.image.location=,用于指定寻找 banner.(gif|jpg|png) 文件的位置.
3. 其他定制，可以通过setBanner来设置定制的banner

#### Banner关闭
Banner.Mode 有三个值 CONSOLE, LOG, OFF, 默认为 CONSOLE, 可以用 OFF 关闭 Banner 显示, 或是 LOG 让 Banner 在应用 log 中显示。关闭banner如下两种方式：
1. 在配置文件application.properties中加入：spring.main.banner-mode=OFF
2. 在入口类中加入如下代码：
```java
new SpringApplicationBuilder(Application.class).bannerMode(Banner.Mode.OFF).run(args);
```

### 配置文件
Spring boot使用一个全局的配置文件application.properties或application.yml，放置在classpath或classpath/config目录下。Spring boot不仅支持常规的properties配置文件还支持[yaml语言][1]配置的文件。Spring boot会按顺序在如下位置中加载application.properties:
1. 入口类目录下的子目录config；
2. 入口类目录；
3. classpath下的子目录config;
4. classpath
  [1]: http://www.ruanyifeng.com/blog/2016/07/yaml.html?f=tt

### xml配置
Spring Boot提倡零配置，即无xml配置。如有xml配置文件，使用@ImportResource来加载：
```java
@ImportResource({"classpath:spring-aspect.xml","classpath:spring-transaction.xml"})
@SpringBootApplication
public class Application {
    private static Logger logger = Logger.getLogger(Application.class);
    
    
    /**
     * Start
     */
    public static void main(String[] args)
    {
        SpringApplication.run(Application.class, args);
        logger.info("SpringBoot Start Success");
    }
}
```