![Java](https://img.shields.io/badge/Java-9+-orange?logo=java)
![Maven Central](https://img.shields.io/badge/Maven%20Central-available-blue?logo=apachemaven)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-brightgreen?logo=springboot)
![OpenTelemetry](https://img.shields.io/badge/observability-OpenTelemetry-blueviolet?logo=opentelemetry)
![Terraform](https://img.shields.io/badge/Terraform-purple?logo=Terraform)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey?logo=open-source-initiative)

Why bitryon logger?

bitryon logger is a logging and tracing automation framework. Developers only need to annotate methods and classes to log the parameters and return as trace without writing any logs manually.

As the next generation logger and tracing solution, bitryon logger seamlessly unify logs across services as traceable workflow, sanitize sensitive/personal identification information/PII content painlessly, and test supports against models and services.

# Quick start in spring

## 1: Import spring starter
```
<dependency>
  <groupId>io.bitryon</groupId>
  <artifactId>bitryon-logger-spring-boot-starter</artifactId>
  <version>1.0-SNAPSHOT</version> <!--  new version https://repo1.maven.org/maven2/io/bitryon/bitryon-logger-spring-boot-starter -->
</dependency>
```

## 2. Configuration yaml
```
bitryon:
  logger:
    file-name: ./logs/${spring.application.name} 
    file-max-length: 536870912
    log-sanitizer-patterns: >
      /JSON/*MedicService*#*/MTIzNDU2NzgxMjM0NTY3ODEyMzQ1Njc4/AES(driverLisenceId)/*/MASK$2(name)/yyyy-MM-dd HH:mm:ss.ssss/DATE_FORMATER(birthday)
```
## 3. Initiate Logger agent
```
// In Spring 
public static void main(String[] args) {
  io.bitryon.logger.boostrap.LoggingAgentInitiation.premain(null);
  new SpringApplicationBuilder(ServerBootApplication.class).run(args);
}
```

## 4. Automatic logging
```
@Service
public class MedicService {
    @Logging
    public List<MedicConditionDO> query(String sessionId, Page page){
        return null;
    }
}
```
## 5. Sample
```
2026-12-27 04:22:37.766|http-nio-80-exec-4#43|0kCPW3LC2D0PuHtZHoCqj7gkuBrRERz8|23|JSON|
MedicService.java#io.bitryon.example.web.service.MedicService#lambda$0#38|
[{
	"userId": 789
}]
2026-12-27 04:22:37.769|http-nio-80-exec-4#43|0kCPW3LC2D0PuHtZHoCqj7gkuBrRERz8|24|JSON|
MedicService.java#io.bitryon.example.web.service.MedicService#lambda$0#38R|
[{
	"name": "ra***ly",
	"id": 123,
	"driverLisenceId": "WcReqeCH5tn7oeSNcfHyL1Ae04Q0waysU4hlSdiLtYZ",
	"birthday": "2025-08-10 13:42:17.0017",
	"age": null
}]
```

Detailed APIs: [API Document](https://www.bitryon.io/doc/index.html)

OpenTelemetry: [bitryon-logger-opentelemetry](https://github.com/FrankNPC/bitryon-logger-opentelemetry) 

Terraform: [terraform-provider-bitryon](https://github.com/FrankNPC/terraform-provider-bitryon)

Stack trace view: ![Screenshot trace](./Screenshot-trace.png)


more language supports coming soon

