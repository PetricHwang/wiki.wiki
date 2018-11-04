http://uule.iteye.com/blog/2094549
https://www.cnblogs.com/fangjian0423/archive/2014/07/02/spring-beanPostProcessor.html
https://www.cnblogs.com/zrtqsk/p/3735273.html

### BeanPostProcessor[interface]
>bean的后置处理器，所有bean初始化前后处理工作
  - postProcessBeforeInitialization: 在bean初始化之前工作
  - postProcessAfterInitialization: 在bean初始化之后工作

* 执行顺序部分源码
```java
/**遍历容器中所有的BeanPostProcessor；挨个执行BeforeInitialization，
一但返回null,跳出for循环，不会执行后面的后置BeanPostProcessor.postProcessBeforeInitialization

BeanPostProcessor原理
populateBean(beanName, mbd, instanceWrapper); // 给bean进行属性赋值（getter setter）
initializeBean=
{
  wrappedBean = applyBeanPostProcessorsBeforeInitialization(wrappedBean, beanName);
  invokeInitMethods(beanName, wrappedBean, mbd); // 执行自定义初始化
  wrappedBean = applyBeanPostProcessorsAfterInitialization(wrappedBean, beanName);
}


Spring底层对BeanPostProcessor的使用
    bean赋值、注入其他组件、@Autowired，生命周期注解功能，@Async,xxx
1. ApplicationContextAwareProcessor 组件里注入IOC容器
2. BeanValidationPostProcessor 数据校验，对象创建完，对赋值后数据校验，web页面提交值校验
3. InitDestroyAnnotationBeanPostProcessor 执行处理javax.annotation.PostConstruct和javax.annotation.PreDestroy注释的方法
4. AutowiredAnnotationBeanPostProcessor 处理@Autowired注解
*/

```

```java
/**
*bean初始化前后
*/
@Component
public class MyBeanPostProcessor implements BeanPostProcessor {

    /**
    * @param bean 容器刚创建的bean实例，还未初始化，
    * @param beanName 这个bean实例在容器里的名称
    * @return 返回对象，不能返回null，否则getBean()无法获取到bean；直接返回bean或者bean的包装类
    */
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
        System.out.println("postProcessBeforeInitialization..." + beanName +"-->"+ bean);
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
        System.out.println("postProcessAfterInitialization..." + beanName +"-->"+ bean);
        return bean;
    }
}
```