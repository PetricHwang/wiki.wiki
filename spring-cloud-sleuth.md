* [TraceAutoConfiguration](#traceautoconfiguration)
* [TraceWebClientAutoConfiguration](#tracewebclientautoconfiguration)

# TraceAutoConfiguration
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

# TraceWebClientAutoConfiguration
```java
@Configuration
@SleuthWebClientEnabled
@ConditionalOnClass(RestTemplate.class)
@ConditionalOnBean(HttpTraceKeysInjector.class)
@AutoConfigureAfter(TraceWebAutoConfiguration.class)
public class TraceWebClientAutoConfiguration {

  @Bean
  @ConditionalOnMissingBean
  public TraceRestTemplateInterceptor traceRestTemplateInterceptor(Tracer tracer,
      HttpSpanInjector spanInjector, HttpTraceKeysInjector httpTraceKeysInjector,
      ErrorParser errorParser) {
    return new TraceRestTemplateInterceptor(tracer, spanInjector,
        httpTraceKeysInjector, errorParser);
  }

  @Configuration
  protected static class TraceInterceptorConfiguration {

    @Autowired(required = false)
    private Collection<RestTemplate> restTemplates;

    @Autowired
    private TraceRestTemplateInterceptor traceRestTemplateInterceptor;

    // 重点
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

  @Configuration
  @ConditionalOnClass({ UserInfoRestTemplateCustomizer.class, OAuth2RestTemplate.class })
  protected static class TraceOAuthConfiguration {

    @Autowired BeanFactory beanFactory;

    @Bean
    UserInfoRestTemplateCustomizerBPP userInfoRestTemplateCustomizerBeanPostProcessor() {
      return new UserInfoRestTemplateCustomizerBPP(this.beanFactory);
    }

    @Bean
    @ConditionalOnMissingBean
    UserInfoRestTemplateCustomizer traceUserInfoRestTemplateCustomizer() {
      return new TraceUserInfoRestTemplateCustomizer(this.beanFactory);
    }

    private static class UserInfoRestTemplateCustomizerBPP implements BeanPostProcessor {

      private final BeanFactory beanFactory;

      UserInfoRestTemplateCustomizerBPP(BeanFactory beanFactory) {
        this.beanFactory = beanFactory;
      }

      @Override
      public Object postProcessBeforeInitialization(Object bean,
          String beanName) throws BeansException {
        return bean;
      }

      @Override
      public Object postProcessAfterInitialization(final Object bean,
          String beanName) throws BeansException {
        final BeanFactory beanFactory = this.beanFactory;
        if (bean instanceof UserInfoRestTemplateCustomizer &&
            !(bean instanceof TraceUserInfoRestTemplateCustomizer)) {
          return new TraceUserInfoRestTemplateCustomizer(beanFactory, bean);
        }
        return bean;
      }
    }
  }
}

class RestTemplateInterceptorInjector {
  private final TraceRestTemplateInterceptor interceptor;

  RestTemplateInterceptorInjector(TraceRestTemplateInterceptor interceptor) {
    this.interceptor = interceptor;
  }
  // 重点
  void inject(RestTemplate restTemplate) {
    List<ClientHttpRequestInterceptor> interceptors = new ArrayList<ClientHttpRequestInterceptor>(
        restTemplate.getInterceptors());
    interceptors.add(this.interceptor);
    restTemplate.setInterceptors(interceptors);
  }
}

class TraceUserInfoRestTemplateCustomizer implements UserInfoRestTemplateCustomizer {

  private final BeanFactory beanFactory;
  private final Object delegate;

  TraceUserInfoRestTemplateCustomizer(BeanFactory beanFactory) {
    this(beanFactory, null);
  }

  TraceUserInfoRestTemplateCustomizer(BeanFactory beanFactory, Object bean) {
    this.beanFactory = beanFactory;
    this.delegate = bean;
  }

  @Override public void customize(OAuth2RestTemplate template) {
    final TraceRestTemplateInterceptor interceptor =
        this.beanFactory.getBean(TraceRestTemplateInterceptor.class);
    new RestTemplateInterceptorInjector(interceptor).inject(template);
    if (this.delegate != null) {
      ((UserInfoRestTemplateCustomizer) this.delegate).customize(template);
    }
  }
}
```