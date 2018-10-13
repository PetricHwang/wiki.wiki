```java
@ConditionalOnClass(RestTemplate.class) // classpath下存在RestTemplate.class则实例化该配置
@ConditionalOnBean(HttpTraceKeyInjector.class) // Spring容器上下文存在HttpTraceKeyInjector对象则实例化该配置 
@AutoConfigureAfter(TraceWebAutoConfiguration.class) // 在TraceWebAutoConfiguration实例化之后实例化该配置
@ConditionalOnProperty(value="spring.sleuth.enabled", matchIfMissing=true)  //缺少spring.sleuth.enabled时是否可以加载。如果为true，没有该property也会正常加载；反之报错
@ConfigurationProperties("spring.sleuth.keys") 自动注入properties文件中的属性到类中，该类要实例化需要@EnableConfigurationProperties
@EnableConfigurationProperties({TraceKeys.class, SleuthProperties.class}) // 使TraceKeys.class和SleuthProperties.class实例化并(注入properties文件的值到相应的对象中，TraceKey.class和SleuthProperties都需要@ConfigurationProperties）
@ConditionalOnMissingBean // 不存在该类型的对象才生成
```

```java
@Bean
@ConditionalOnMissingBean
public Random randomForSpanIds() {
    return new Random();
}
```