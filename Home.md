## 使用方式
### Springboot项目
1. 引入maven依赖
```xml
<dependency>
    <groupId>com.wesuresoft.sdk</groupId>
    <artifactId>openai-spring-boot-starter</artifactId>
    <version>{version}</version>
</dependency>
```
2. `application.yml`文件增加如下配置
```yaml
openai:
  app-key: '用户key'
  app-secret: '用户密钥'
```
### 非SpringBoot项目
1. 引入maven依赖
```xml
<dependency>
    <groupId>com.wesuresoft.sdk</groupId>
    <artifactId>openai</artifactId>
    <version>{version}</version>
</dependency>
```
2. 创建OpenAiService
```java
AiConfig config = new AiConfig();
config.setAppKey("用户key");
config.setAppSecret("用户密钥");
config.setVersion("v1"); //接口版本

OpenAiService openAiService = new OpenAiServiceHttpClientImpl();
openAiService.setAiConfig(config);
```


## 使用方式（以springboot为例）
```java
@Autowired
private OpenAiService openAiService;
```
```java
// 用户类方法
UserService userService = openAiService.getUserService();
// ai类方法
AiService aiService = openAiService.getAiService();
// 疾病类方法
DiseaseService diseaseService = openAiService.getDiseaseService();
// 问卷类方法
SurveyService surveyService = openAiService.getSurveyService();
```

