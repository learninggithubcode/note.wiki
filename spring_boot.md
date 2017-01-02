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
eg：配置端口号为9090，访问路径为/helloboot
```
server.port=9090
server.context-path=/helloboot
```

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

## 外部配置文件
* 1、命令好行参数配置：java -jar xx.jar --server.port=9090;
* 2、常规属性配置；
在application.properties中增加：
```
book.name=spring boot
book.author=张三
```
在java代码中，通过spring 表达式注入
```java
@RestController
@SpringBootApplication
public class Application
{
    @Autowired
    private AuthorSettings authorSettings;
    
    @Value("${book.name}") //从application.properties读取book.name的值：spring boot
    private String bookName;
    
    @Value("${book.author}") //从application.properties读取book.author的值：张三
    private String bookAuthor;
    
    @RequestMapping("/")
    public String index()
    {
        return "book name is :" + bookName + " and book author is：" + bookAuthor;
    }
    
    @RequestMapping("/author")
    public String author()
    {
        return "name：" + authorSettings.getName() + "age：" + authorSettings.getAge();
    }
    
    public static void main(String[] args)
    {
       SpringApplication app = new SpringApplication(Application.class);
       app.run(args);
    }
}
```
* 3、通过@ConfigurationProperties配置；
在application.properties文件中加入如下配：
```
author.name=zhangsan
author.age=20
```
在java代码中：
```java
@Component
@ConfigurationProperties(prefix = "author")
public class AuthorSettings
{
    private String name;
    
    private int age;
    
    public String getName()
    {
        return name;
    }
    
    public void setName(String name)
    {
        this.name = name;
    }
    
    public int getAge()
    {
        return age;
    }
    
    public void setAge(int age)
    {
        this.age = age;
    }
}
```
通过@ConfigurationProperties加载properties文件内的配置，通过prefix属性指定properties的配置前缀，通过locations指定properties文件的位置，如：
```java
@ConfigurationProperties(prefix = "author", locations = {"classpath:config/AuthorSettings"})
```

## 日志配置
Spring Boot支持Java Util Logging, Commons Logging, Log4J， SLF4J，Log4j2、Logback作为日志框架，默认使用Logback。如果使用自定义的日志配置文件，则必须按照如下方式命名放在根目录下，spring boot才会为我们自动加载：
|日志框架|配置文件名|
|--------|----------|
|Logback|logback-spring.xml, logback-spring.groovy, logback.xml,logback.groovy|
|Log4j2|log4j2-spring.xml or log4j2.xml|
|JDK (Java Util Logging)|logging.properties|
spring boot推荐使用xx-spring.xml这种方式配置。配置文件可在application.properties中通过属性`logging-config`属性指定：
```
logging-config=classpath:logback-spring.xml
```

配置日志级别，可直接在application.properties中通过如下属性配置：
```
logging.level.root=WARN
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate=ERROR
```

根据不同的profile配置：使用标签`<springProfile>`来包含或者排除指定的profile时，使用特定的日志配置
```xml
<springProfile name="staging">
    <!-- 当staging配置文件激活时，该配置生效 -->
</springProfile>

<springProfile name="dev, staging">
    <!-- 当dev或staging配置文件激活时，该配置生效 -->
</springProfile>

<springProfile name="!production">
    <!-- production配置文件未被激活时，配置生效 -->
</springProfile>
```
## Profile配置
### spring Boot中有两方式配置profile:

*  1、Java代码中使用@Profile注解（该注解可用在任何的@Component、@Configuration标注的类上）
```java
@Configuration
@Profile("prod")
public class ProdConfiguration {
    
}
```
*  2、使用配置文件配置：application-{profile}.properties

### 激活profile
1. 在application.properties中使用spring.profiles.active=prod来激活指定的profile
2. 在命令行中使用：java -jar xx.jar --spring.profiles.active=prod来激活

> 如果在命令行中指定了--spring.profiles.active，那么会覆盖在application.properties中spring.profiles.active设置的值。

如果不想覆盖，想两种方式添加的profile都生效，可以使用如下两种方式：
1. 在application.properties中指定spring.profiles.include属性
2. 在入口类中调用setAdditionalProfiles()方法来设置

> 上面这两种方式设置的profile会无条件的激活

### Maven中profile
配置方式同上，如：在classpath中配置了三个文件：application-dev.properties、pplication-test.properties、pplication-prod.properties，在pom.xml文件中如下配置：
```xml
<profiles>
    <profile>
        <id>dev</id>
        <properties>
            <env>dev</env>
        </properties>
    </profile>
    <profile>
        <id>test</id>
        <properties>
            <env>test</env>
        </properties>
    </profile>
    <profile>
        <id>prod</id>
        <properties>
            <env>prod</env>
        </properties>
    </profile>
</profiles>
```

在application.properties中如下配置：`spring.profiles.active=@env@`，打包时，会选择根据maven激活的配置文件。

## Spring Boot运行原理
通过在一个有main方法的普通Java类上加上@SpringBootApplication注解，便可以启动一个Spring Boot应用，@SpringBootApplication注解源码如下：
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
这个注解是一个组合注解，核心功能是有@EnableAutoConfiguration注解提供的，该注解源码如下：
```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@AutoConfigurationPackage
@Import(EnableAutoConfigurationImportSelector.class)
public @interface EnableAutoConfiguration {

	String ENABLED_OVERRIDE_PROPERTY = "spring.boot.enableautoconfiguration";
	Class<?>[] exclude() default {};

	String[] excludeName() default {};

}
```
这里的关键功能是@Import导入的功能：`EnableAutoConfigurationImportSelector`。`EnableAutoConfigurationImportSelectors`使用SpringFactoriesLoader.loadFactoryNames方法来扫描具有`META-INF/spring.factories`文件的jar包，spring.factories通过键值对的方式声明了有哪些需要自动配置的类，spring-boot-autoconfigure包下的spring.factories中的部分内容如下(文件中的`\`是为了换行后还能读到属性)：
```
# Auto Configure
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.boot.autoconfigure.admin.SpringApplicationAdminJmxAutoConfiguration,\
org.springframework.boot.autoconfigure.aop.AopAutoConfiguration,\
org.springframework.boot.autoconfigure.amqp.RabbitAutoConfiguration,\
org.springframework.boot.autoconfigure.MessageSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.PropertyPlaceholderAutoConfiguration,\
org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.JdbcTemplateAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.JndiDataSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.XADataSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.DataSourceTransactionManagerAutoConfiguration,\
org.springframework.boot.autoconfigure.jms.JmsAutoConfiguration,\
org.springframework.boot.autoconfigure.jmx.JmxAutoConfiguration,\
org.springframework.boot.autoconfigure.jms.JndiConnectionFactoryAutoConfiguration,\
org.springframework.boot.autoconfigure.jms.activemq.ActiveMQAutoConfiguration,\
org.springframework.boot.autoconfigure.jms.artemis.ArtemisAutoConfiguration,\
org.springframework.boot.autoconfigure.jms.hornetq.HornetQAutoConfiguration,\
org.springframework.boot.autoconfigure.flyway.FlywayAutoConfiguration,\
org.springframework.boot.autoconfigure.groovy.template.GroovyTemplateAutoConfiguration,\
org.springframework.boot.autoconfigure.jersey.JerseyAutoConfiguration,\
org.springframework.boot.autoconfigure.jooq.JooqAutoConfiguration,\
org.springframework.boot.autoconfigure.liquibase.LiquibaseAutoConfiguration,\
org.springframework.boot.autoconfigure.mail.MailSenderAutoConfiguration,\
org.springframework.boot.autoconfigure.mail.MailSenderValidatorAutoConfiguration,\
org.springframework.boot.autoconfigure.mobile.DeviceResolverAutoConfiguration,\
org.springframework.boot.autoconfigure.mobile.DeviceDelegatingViewResolverAutoConfiguration,\
org.springframework.boot.autoconfigure.mobile.SitePreferenceAutoConfiguration,\
org.springframework.boot.autoconfigure.mongo.embedded.EmbeddedMongoAutoConfiguration,\
org.springframework.boot.autoconfigure.mongo.MongoAutoConfiguration,\
org.springframework.boot.autoconfigure.mustache.MustacheAutoConfiguration,\
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration,\
org.springframework.boot.autoconfigure.reactor.ReactorAutoConfiguration,\
org.springframework.boot.autoconfigure.security.SecurityAutoConfiguration,\
org.springframework.boot.autoconfigure.security.SecurityFilterAutoConfiguration,\
org.springframework.boot.autoconfigure.security.FallbackWebSecurityAutoConfiguration,\
org.springframework.boot.autoconfigure.security.oauth2.OAuth2AutoConfiguration,\
org.springframework.boot.autoconfigure.sendgrid.SendGridAutoConfiguration,\
org.springframework.boot.autoconfigure.session.SessionAutoConfiguration,\
org.springframework.boot.autoconfigure.social.SocialWebAutoConfiguration,\
org.springframework.boot.autoconfigure.social.FacebookAutoConfiguration,\
org.springframework.boot.autoconfigure.social.LinkedInAutoConfiguration,\
org.springframework.boot.autoconfigure.social.TwitterAutoConfiguration,\
org.springframework.boot.autoconfigure.solr.SolrAutoConfiguration,\
org.springframework.boot.autoconfigure.velocity.VelocityAutoConfiguration,\
org.springframework.boot.autoconfigure.thymeleaf.ThymeleafAutoConfiguration,\
org.springframework.boot.autoconfigure.transaction.TransactionAutoConfiguration,\
org.springframework.boot.autoconfigure.transaction.jta.JtaAutoConfiguration,\
org.springframework.boot.autoconfigure.web.DispatcherServletAutoConfiguration,\
org.springframework.boot.autoconfigure.web.EmbeddedServletContainerAutoConfiguration,\
org.springframework.boot.autoconfigure.web.ErrorMvcAutoConfiguration,\
org.springframework.boot.autoconfigure.web.HttpEncodingAutoConfiguration,\
org.springframework.boot.autoconfigure.web.HttpMessageConvertersAutoConfiguration,\
org.springframework.boot.autoconfigure.web.MultipartAutoConfiguration,\
org.springframework.boot.autoconfigure.web.ServerPropertiesAutoConfiguration,\
org.springframework.boot.autoconfigure.web.WebClientAutoConfiguration,\
org.springframework.boot.autoconfigure.web.WebMvcAutoConfiguration,\
org.springframework.boot.autoconfigure.websocket.WebSocketAutoConfiguration,\
org.springframework.boot.autoconfigure.websocket.WebSocketMessagingAutoConfiguration,\
org.springframework.boot.autoconfigure.webservices.WebServicesAutoConfiguration

```

在autoconfigure报下的任意个文件中，一般都有如下一个或多个条件注入：
* @ConditionalOnBean：当容器中有指定的Bean的条件下；
* @ConditionalOnClass：当容器中有指定的类的条件下；
* @ConditionalOnExpression：基于SpEL表达式作为判断条件
* @ConditionalOnJava：基于JVM版本作为判断条件
* @ConditionalOnJndi：在JNDI存在的条件下查找指定的位置
* @ConditionalOnMissingBean：当容器中没有指定Bean的情况下
* @ConditionalOnMissingClass：当容器中没有指定的类的条件下
* @ConditionalOnNotWebApplication：当前项目不是Web项目的条件下
* @ConditionalOnWebApplication：当前项目是web项目的条件下
* @ConditionalOnProperty：指定的属性是否有指定的值
* @ConditionalOnResource：类路径下是否有指定的值
* @ConditionalOnSingleCandidate：当指定Bean在容器中只有一个，或者虽然有多个但是指定首选的Bean
