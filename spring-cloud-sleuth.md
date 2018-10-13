* TraceAutoConfiguration
```java
@Configuration
// 会读取配置文件，默认是true，因此这个类在启动的时候就会加载了
@ConditionalOnProperty(value="spring.sleuth.enabled", matchIfMissing=true)
// 读取配置类，并且注入spring bean
@EnableConfigurationProperties({TraceKeys.class, SleuthProperties.class})
public class TraceAutoConfiguration {
  @Autowired
  SleuthProperties properties;

  @Bean
  @ConditionalOnMissingBean
  // spanId生成策略，就是随机的
  public Random randomForSpanIds() {
    return new Random();
  }

  // 是否需要传输到zipkin服务端
  @Bean
  @ConditionalOnMissingBean
  public Sampler defaultTraceSampler() {
    return NeverSampler.INSTANCE;
  }

  /**
   * sampler这个类，如果没有引入spring-cloud-sleuth-zikpin，它就是NeverSampler
   * 相反,它会读取spring.sleuth.sampler.percentage来构造一个百分比
   * spanReporter一样道理
   * Tracer：这是一个非常关键的类,下面单独讲一下。就是通过它来进行一系列的创建span,保存,更新等
   */    
  @Bean
  @ConditionalOnMissingBean(Tracer.class)
  public DefaultTracer sleuthTracer(Sampler sampler, Random random,
      SpanNamer spanNamer, SpanLogger spanLogger,
      SpanReporter spanReporter, TraceKeys traceKeys) {
    return new DefaultTracer(sampler, random, spanNamer, spanLogger,
        spanReporter, this.properties.isTraceId128(), traceKeys);
  }

  @Bean
  @ConditionalOnMissingBean
  public SpanNamer spanNamer() {
    return new DefaultSpanNamer();
  }

  @Bean
  @ConditionalOnMissingBean
  public SpanReporter defaultSpanReporter() {
    return new NoOpSpanReporter();
  }

  @Bean
  @ConditionalOnMissingBean
  public SpanAdjuster defaultSpanAdjuster() {
    return new NoOpSpanAdjuster();
  }

  @Bean
  @ConditionalOnMissingBean
  public ErrorParser defaultErrorParser() {
    return new ExceptionMessageErrorParser();
  }

}
```