```java
@ConditionalOnClass(RestTemplate.class) // classpath下存在RestTemplate.class则实例化该配置
@ConditionalOnBean(HttpTraceKeyInjector.class) // Spring容器上下文存在HttpTraceKeyInjector对象则实例化该配置 
@AutoConfigureAfter(TraceWebAutoConfiguration.class) // 在TraceWebAutoConfiguration实例化之后实例化该配置
@ConditionalOnProperty(value="spring.sleuth.enabled", matchIfMissing=true)  //缺少spring.sleuth.enabled时是否可以加载。如果为true，没有该property也会正常加载；反之报错
@ConfigurationProperties("spring.sleuth.keys") 自动注入properties文件中的属性到类中，该类要实例化需要@EnableConfigurationProperties
@EnableConfigurationProperties({TraceKeys.class, SleuthProperties.class}) // 使TraceKeys.class和SleuthProperties.class实例化并(注入properties文件的值到相应的对象中，TraceKey.class和SleuthProperties都需要@ConfigurationProperties）

@Import // 导入组件，id默认是组件的全类名；Spring Boot 使用最多是实现ImportSelector，返回需要导入的组件的全类名数组
```

- [@ConditionalOnMissingBean](#conditionalonmissingbean)
- [@PostConstruct](#postconstruct)

### @ConditionalOnMissingBean
>仅仅在当前上下文中不存在某个对象时，才会实例化一个Bean；可以给该注解传入参数例如@ConditionOnMissingBean(name = "example")，这个表示如果name为"example"的bean存在，这该注解修饰的代码块不执行。
```java
@Bean
@ConditionalOnMissingBean
public Random randomForSpanIds() {
    return new Random();
}
```

### @PostConstruct
>在具体Bean的实例化过程中，@PostConstruct注释的方法，会在构造方法之后，init方法之前进行调用
```java
@Configuration
protected static class TraceInterceptorConfiguration {

  @Autowired(required = false)
  private Collection<RestTemplate> restTemplates;

  @Autowired
  private TraceRestTemplateInterceptor traceRestTemplateInterceptor;

  @PostConstruct
  public void init() {
    if (this.restTemplates != null) {
      for (RestTemplate restTemplate : this.restTemplates) {
        new RestTemplateInterceptorInjector(
            this.traceRestTemplateInterceptor).inject(restTemplate);
      }
    }
  }
}
```