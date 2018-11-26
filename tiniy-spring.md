[参考](https://www.zybuluo.com/dugu9sword/note/382745)


## XmlBeanDefinitionReaderTest
```java
AbstractBeanDefinitionReader // 从配置中读取bean并解析为BeanDefinition
private Map<String,BeanDefinition> registry; // 存储各种bean定义，key为beanId
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:tx="http://www.springframework.org/schema/tx" xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="
	http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
	http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-2.5.xsd
	http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-2.5.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd">

    <bean id="outputService" class="us.codecraft.tinyioc.OutputServiceImpl">
    </bean>

    <bean id="helloWorldService" class="us.codecraft.tinyioc.HelloWorldServiceImpl">
        <property name="text" value="Hello World!"></property>
        <property name="outputService" ref="outputService"></property>
    </bean>

    <bean id="autoProxyCreator" class="us.codecraft.tinyioc.aop.AspectJAwareAdvisorAutoProxyCreator"></bean>

    <bean id="timeInterceptor" class="us.codecraft.tinyioc.aop.TimerInterceptor"></bean>

    <bean id="aspectjAspect" class="us.codecraft.tinyioc.aop.AspectJExpressionPointcutAdvisor">
        <property name="advice" ref="timeInterceptor"></property>
        <property name="expression" value="execution(* us.codecraft.tinyioc.*.*(..))"></property>
    </bean>

</beans>
```
```java
1. XmlBeanDefinitionReaderTest // 继承AbstractBeanDefinitionReader；读取xml配置文件，并解析bean保存到 registry
private Map<String,BeanDefinition> registry;
key=outputService,helloWorldService,autoProxyCreator,timeInterceptor,aspectjAspect

key = "outputService"
value = {BeanDefinition@1244} 
 bean = null
 beanClass = {Class@1084} "class us.codecraft.tinyioc.OutputServiceImpl"
 beanClassName = "us.codecraft.tinyioc.OutputServiceImpl"
 propertyValues = {PropertyValues@1253} 
  propertyValueList = {ArrayList@1590}  size = 0

key = "helloWorldService"
value = {BeanDefinition@1160} 
 bean = null
 beanClass = {Class@1233} "class us.codecraft.tinyioc.HelloWorldServiceImpl"
 beanClassName = "us.codecraft.tinyioc.HelloWorldServiceImpl"
 propertyValues = {PropertyValues@1518} 
  propertyValueList = {ArrayList@1594}  size = 2
   0 = {PropertyValue@1596} 
    name = "text"
    value = "Hello World!"
   1 = {PropertyValue@1597} 
    name = "outputService"
    value = {BeanReference@1601} 
	
key = "autoProxyCreator"
value = {BeanDefinition@1336} 
 bean = null
 beanClass = {Class@1334} "class us.codecraft.tinyioc.aop.AspectJAwareAdvisorAutoProxyCreator"
 beanClassName = "us.codecraft.tinyioc.aop.AspectJAwareAdvisorAutoProxyCreator"
 propertyValues = {PropertyValues@1515} 
  propertyValueList = {ArrayList@1609}  size = 0


key = "timeInterceptor"
value = {BeanDefinition@1414} 
 bean = null
 beanClass = {Class@1411} "class us.codecraft.tinyioc.aop.TimerInterceptor"
 beanClassName = "us.codecraft.tinyioc.aop.TimerInterceptor"
 propertyValues = {PropertyValues@1512} 
  propertyValueList = {ArrayList@1584}  size = 0  

key = "aspectjAspect"
value = {BeanDefinition@1486} 
 bean = null
 beanClass = {Class@1483} "class us.codecraft.tinyioc.aop.AspectJExpressionPointcutAdvisor"
 beanClassName = "us.codecraft.tinyioc.aop.AspectJExpressionPointcutAdvisor"
 propertyValues = {PropertyValues@1611} 
  propertyValueList = {ArrayList@1613}  size = 2
   0 = {PropertyValue@1615} 
    name = "advice"
    value = {BeanReference@1618} 
   1 = {PropertyValue@1616} 
    name = "expression"
    value = "execution(* us.codecraft.tinyioc.*.*(..))"  

```

## BeanFactoryTest
```java
将AbstractBeanDefinitionReader#registry扔到AbstractBeanFactory#registerBeanDefinition中

public abstract class AbstractBeanFactory implements BeanFactory {
    // key: beanId, value:beanDefinition
    private Map<String, BeanDefinition> beanDefinitionMap = new ConcurrentHashMap<String, BeanDefinition>();

    // beanId
    private final List<String> beanDefinitionNames = new ArrayList<String>();
    // bean的后置处理器，在所有bean beanFactory.registerBeanDefinition之后执行beanPostProcessors.add()，查看refresh()
    private List<BeanPostProcessor> beanPostProcessors = new ArrayList<BeanPostProcessor>();

    // ...
}
```

## AbstractBeanFactory
```java
@Override
public Object getBean(String name) throws Exception {
	BeanDefinition beanDefinition = beanDefinitionMap.get(name);
	if (beanDefinition == null) {
		throw new IllegalArgumentException("No bean named " + name + " is defined");
	}
	Object bean = beanDefinition.getBean();
	if (bean == null) {
		bean = doCreateBean(beanDefinition); // 1.1
		bean = initializeBean(bean, name); // 2.1
		beanDefinition.setBean(bean);
	}
	return bean;
}

// 1.1
protected Object doCreateBean(BeanDefinition beanDefinition) throws Exception {
	Object bean = createBeanInstance(beanDefinition); // 1.2
	beanDefinition.setBean(bean);
	applyPropertyValues(bean, beanDefinition); // 1.3
	return bean;
}

// 1.2
protected Object createBeanInstance(BeanDefinition beanDefinition) throws Exception {
	return beanDefinition.getBeanClass().newInstance();
}

// 1.3
protected void applyPropertyValues(Object bean, BeanDefinition mbd) throws Exception {
	if (bean instanceof BeanFactoryAware) {
		((BeanFactoryAware) bean).setBeanFactory(this);
	}
	for (PropertyValue propertyValue : mbd.getPropertyValues().getPropertyValues()) {
		Object value = propertyValue.getValue();
		if (value instanceof BeanReference) {
			BeanReference beanReference = (BeanReference) value;
			value = getBean(beanReference.getName());
		}

		try {
			Method declaredMethod = bean.getClass().getDeclaredMethod(
					"set" + propertyValue.getName().substring(0, 1).toUpperCase()
							+ propertyValue.getName().substring(1), value.getClass());
			declaredMethod.setAccessible(true);

			declaredMethod.invoke(bean, value);
		} catch (NoSuchMethodException e) {
			Field declaredField = bean.getClass().getDeclaredField(propertyValue.getName());
			declaredField.setAccessible(true);
			declaredField.set(bean, value);
		}
	}
}

// 2.1
protected Object initializeBean(Object bean, String name) throws Exception {
	for (BeanPostProcessor beanPostProcessor : beanPostProcessors) {
		bean = beanPostProcessor.postProcessBeforeInitialization(bean, name);
	}

	// TODO:call initialize method
	for (BeanPostProcessor beanPostProcessor : beanPostProcessors) {
		bean = beanPostProcessor.postProcessAfterInitialization(bean, name);
	}
	return bean;
}
```

## ApplicationContextTest
```java
AbstractApplicationContext

public void refresh() throws Exception {
	loadBeanDefinitions(beanFactory); // 1.1
	registerBeanPostProcessors(beanFactory); // 1.2
	onRefresh(); // 1.3
}

// 1.1
ClassPathXmlApplicationContext
@Override
protected void loadBeanDefinitions(AbstractBeanFactory beanFactory) throws Exception {
	XmlBeanDefinitionReader xmlBeanDefinitionReader = new XmlBeanDefinitionReader(new ResourceLoader());
	xmlBeanDefinitionReader.loadBeanDefinitions(configLocation);
	for (Map.Entry<String, BeanDefinition> beanDefinitionEntry : xmlBeanDefinitionReader.getRegistry().entrySet()) {
		beanFactory.registerBeanDefinition(beanDefinitionEntry.getKey(), beanDefinitionEntry.getValue());
	}
}

// 1.2
protected void registerBeanPostProcessors(AbstractBeanFactory beanFactory) throws Exception {
	List beanPostProcessors = beanFactory.getBeansForType(BeanPostProcessor.class);
	for (Object beanPostProcessor : beanPostProcessors) {
		beanFactory.addBeanPostProcessor((BeanPostProcessor) beanPostProcessor);
	}
}

// 1.3
protected void onRefresh() throws Exception{
	beanFactory.preInstantiateSingletons();
}
```

## registerBeanPostProcessors
```java
public void refresh() throws Exception {
	loadBeanDefinitions(beanFactory);
	registerBeanPostProcessors(beanFactory); // 1.1
	onRefresh();
}

// 1.1
protected void registerBeanPostProcessors(AbstractBeanFactory beanFactory) throws Exception {
	List beanPostProcessors = beanFactory.getBeansForType(BeanPostProcessor.class); // 1.2
	for (Object beanPostProcessor : beanPostProcessors) {
		beanFactory.addBeanPostProcessor((BeanPostProcessor) beanPostProcessor); // 1.3
	}
}

// 1.2
public List getBeansForType(Class type) throws Exception {
	List beans = new ArrayList<Object>();
	for (String beanDefinitionName : beanDefinitionNames) {
		if (type.isAssignableFrom(beanDefinitionMap.get(beanDefinitionName).getBeanClass())) {
			beans.add(getBean(beanDefinitionName)); 
		}
	}
	return beans;
}
// 1.3
public void addBeanPostProcessor(BeanPostProcessor beanPostProcessor) throws Exception {
	this.beanPostProcessors.add(beanPostProcessor);
}
private List<BeanPostProcessor> beanPostProcessors = new ArrayList<BeanPostProcessor>();
```