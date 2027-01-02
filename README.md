![Java](https://img.shields.io/badge/Java-9+-orange?logo=java)
![Maven Central](https://img.shields.io/badge/Maven%20Central-available-blue?logo=apachemaven)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-brightgreen?logo=springboot)
![OpenTelemetry](https://img.shields.io/badge/observability-OpenTelemetry-blueviolet?logo=opentelemetry)
![Terraform](https://img.shields.io/badge/Terraform-purple?logo=Terraform)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey?logo=open-source-initiative)


bitryon logger is next generation logging and tracing automation framework. 
Developers only need to annotate methods or classes by @Logging to log the parameters and return as trace.


# Quick start in spring

## 1: Import spring starter through maven
```
<dependency>
  <groupId>io.bitryon</groupId>
  <artifactId>bitryon-logger-spring-boot-starter</artifactId>
  <version>1.0.80</version>
</dependency>
```

## 2. Configurate yaml
```
bitryon:
  logger:
    file-name: ./logs/${spring.application.name} 
    file-max-length: 536870912
    log-sanitizer-patterns: >
      /JSON/*Service*.java*.service.*UserService*#*/MTIzNDU2NzgxMjM0NTY3ODEyMzQ1Njc4/AES(driverLisenceId)/*/MASK$4(deceases)/*/MASK$2(name)/yyyy-MM-dd HH:mm:ss.ssss/DATE_FORMATER(birthday)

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
		// some business logic
		return queryList;
	}
}
```
## 5. Log Sample
```
2026-12-27 04:22:37.732|http-nio-80-exec-4#43|0kCPW3LC2D0PuHtZHoCqj7gkuBrRERz8|4|JSON|
MedicService.java#io.bitryon.example.web.service.MedicService#query#28#|
[{
	"sessionId": "xxx",
	"page": {
		"size": 123,
		"offset": 0
	}
}]
2026-12-27 04:22:37.770|http-nio-80-exec-4#43|0kCPW3LC2D0PuHtZHoCqj7gkuBrRERz8|25|JSON|
MedicService.java#io.bitryon.example.web.service.MedicService#query#28#R|
[[
	{
		"medicConditionDO": {
			"id": 321,
			"deceases": "idk,***ever",
			"timeCreated": "5490-12-21 05:31:51.0051",
			"userId": 123
		},
		"user": {
			"name": "ra***ly",
			"id": 123,
			"driverLisenceId": "WcReqeCH5tn7oeSNcfHyL1Ae04Q0waysU4hlSdiLtYZ",
			"birthday": "2025-08-10 13:42:17.0017",
			"age": null
		}
	}
]]
```

Detailed Document: [API Document](https://www.bitryon.io/doc/index.html)

OpenTelemetry: [bitryon-logger-opentelemetry](https://github.com/FrankNPC/bitryon-logger-opentelemetry) 

Terraform: [terraform-provider-bitryon](https://github.com/FrankNPC/terraform-provider-bitryon)

Stack trace view: ![Screenshot trace](./Screenshot-trace.png)


more language supports coming soon

