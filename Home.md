Welcome to the chatspringboot wiki!

### Change to stable version v2.7.9

### Relevant dependencies

```java
<dependency>
            <groupId>org.apache.tomcat.embed</groupId>
            <artifactId>tomcat-embed-jasper</artifactId>
            <version>9.0.44</version>
        </dependency>
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>jstl</artifactId>
            <version>1.2</version>
        </dependency>
        
        <dependency>
    		<groupId>org.springframework.boot</groupId>
    		<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
```

### enable servlet container

```java
@SpringBootApplication
public class ChatspringbootApplication extends SpringBootServletInitializer {
	
	protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
		return application.sources(ChatspringbootApplication.class);
	}

	public static void main(String[] args) {
		SpringApplication.run(ChatspringbootApplication.class, args);
	}
}
```

### 