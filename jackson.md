> [基于spring boot 1.5.16](https://docs.spring.io/spring-boot/docs/1.5.16.RELEASE/reference/htmlsingle)
1. [@ConfigurationProperties](#@configurationproperties)
1. [Jackson](#jackson)
1. [JacksonProperties](#jacksonproperties)

## @ConfigurationProperties
> springboot注入properties属性到对象

PetricProperties
```java
@ConfigurationProperties(prefix = "spring.petric")
public class PetricProperties {
    private String cardId;
    private String cardName;
    // TODO setter getter toString
}
```

application.properties

```
spring.petric.card-name=Petric #等价于spring.petric.cardName,spring.petric.card_name
spring.petric.cardId=44030xxxxx
```

Test
```java
@RunWith(SpringRunner.class)
@SpringBootTest
@ActiveProfiles(profiles = {"local"})
@EnableConfigurationProperties(PetricProperties.class) // 重点
public class ApplicationTests {
    @Autowired
    private PetricProperties petricProperties;
    @Test
    public void perties(){
        System.out.println(petricProperties);
    } 
}
```
## Jackson
>springboot 默认使用 jackson 解析 json
```
spring.jackson.date-format=yyyy-MM-dd HH:mm:ss
spring.jackson.time-zone=GMT+8
```
如果个别实体需要使用其他格式的 pattern，在实体上加入注解即可
```java
import org.springframework.format.annotation.DateTimeFormat;
import com.fasterxml.jackson.annotation.JsonFormat;
public class MrType {
  @JsonFormat(timezone = "GMT+8",pattern = "yyyy-MM-dd")
  @DateTimeFormat(pattern="yyyy-MM-dd")
  private Date createdDate;
}
```
>Spring Boot 日期数据格式转换@JsonFormat实例

pojo的bean里面通常会有Date类型的数据，直接通过@ResponseBody返回出去的是一个长整型时间戳（从1970到该变量时间的毫秒数），关于原因，网上很多，此处不细讲。如果想要返回自定义的日期格式，如：yyyymmddhhmmss，需做相关处理，网上有很多处理方式，大体都是继承、重写，比较复杂。实际上JSON已有注解@JsonFormat支持，使用实例：
```
@JsonFormat(timezone = "GMT+8", pattern = "yyyyMMddHHmmss")
private Date createTime;
```
作用：1）入参时，请求报文只需要传入yyyymmddhhmmss字符串进来，则自动转换为Date类型数据。2）出参时，Date类型的数据自动转换为14位的字符串返回出去。

>相关的其他注解：

- @JsonIgnoreProperties 此注解是类注解，作用是json序列化时将java bean中的一些属性忽略掉，序列化和反序列化都受影响。 @JsonIgnoreProperties(value = { "word" }) 
- @JsonIgnore 此注解用于属性或者方法上（最好是属性上），作用和上面的@JsonIgnoreProperties一样。
- @JsonSerialize 此注解用于属性或者getter方法上，用于在序列化时嵌入我们自定义的代码，比如序列化一个double时在其后面限制两位小数点。 @JsonSerialize(using = CustomDoubleSerialize.class) 
- @JsonDeserialize 此注解用于属性或者setter方法上，用于在反序列化时可以嵌入我们自定义的代码，类似于上面的@JsonSerialize  @JsonDeserialize(using = CustomDateDeserialize.class)

## JacksonProperties

> 相关源码org.springframework.boot.autoconfigure.jackson

* JACKSON(JacksonProperties)
  - spring.jackson.date-format 
      > 指定日期格式，比如yyyy-MM-dd HH:mm:ss，或者具体的格式化类的全限定名
  - spring.jackson.default-property-inclusion
      > 指定序列化时属性的inclusion方式，具体查看JsonInclude.Include枚举，比如NON_NULL
  - spring.jackson.deserialization.*
      > 是否开启Jackson的反序列化某些参数，具体查询DeserializationFeature，比如spring.jackson.deserialization.FAIL_ON_UNKNOWN_PROPERTIES=true，JSON属性a在javaBean中没这个a属性就报错
  - spring.jackson.generator.*
      > 是否开启json的generators.某些参数
  - spring.jackson.joda-date-time-format 
      > Joda date time format string. If not configured, "date-format" will be used as a fallback if it is configured with a format string.
  - spring.jackson.locale
      > Locale used for formatting.
  - spring.jackson.mapper.*
      > Jackson general purpose on/off features.
  - spring.jackson.parser.* 
      > Jackson on/off features for parsers.
  - spring.jackson.property-naming-strategy
      > One of the constants on Jackson's PropertyNamingStrategy. Can also be a fully-qualified class name of a PropertyNamingStrategy subclass.
  - spring.jackson.serialization.* 
      > Jackson on/off features that affect the way Java objects are serialized.
  - spring.jackson.time-zone 
      >Time zone used when formatting dates. For instance `America/Los_Angeles`