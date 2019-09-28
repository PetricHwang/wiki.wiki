内嵌tomcat大概 https://www.jianshu.com/p/8cfdf532a64c

AbstractApplicationContext
```js
refresh() 【创建刷新】
1、# AnnotationConfigApplicationContext.prepareRefresh()刷新前的预处理；
    1）、initPropertySources();初始化一些属性设置；子类自定义个性化的属性设置方法；
    2）、getEnvironment().validateRequiredProperties();检验属性的合法等；
    3）、this.earlyApplicationEvents = new LinkedHashSet<ApplicationEvent>();保存容器中的一些早期的事件；

 2、ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();获取BeanFactory；
    1）、refreshBeanFactory();刷新【创建】BeanFactory
        	创建了一个this.beanFactory = new DefaultListableBeanFactory();
            this.beanFactory.setSerializationId(getId());设置id；
    2）、getBeanFactory();返回刚才GenericApplicationContext创建的BeanFactory
    3）、将创建的BeanFactory【DefaultListableBeanFactory】返回；

3、prepareBeanFactory(beanFactory);BeanFactory预准备工作（BeanFactory进行一些s设置）；
    1）、设置BeanFactory的类加载器、支持表达式解析器。。。
    2）、添加部分BeanPostProcessor【ApplicationContextAwareProcessor】
    3）、设置忽略的自动装配接口EnvironmentAware、EmbeddedValueResolverAware、xxx
	4）、注册可以解析的自动装配；我们能直接在任何组件中自动注入：
			BeanFactory、ResourceLoader、ApplicationEventPublisher、ApplicationContext
	5）、添加BeanPostProcessor【ApplicationListenerDetector】
	6）、添加编译时的AspectJ；
	7）、给BeanFactory中注册一些能用的组件；
		environment【ConfigurableEnvironment】、
		systemProperties【Map<String, Object>】、
		systemEnvironment【Map<String, Object>】
4、postProcessBeanFactory(beanFactory);BeanFactory准备工作完成后进行的后置处理工作；
	1）、子类通过重写这个方法来在BeanFactory创建并预准备完成以后做进一步的设置
======================以上是BeanFactory的创建及预准备工作==================================
```