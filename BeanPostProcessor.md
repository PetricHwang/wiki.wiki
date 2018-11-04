http://uule.iteye.com/blog/2094549
https://www.cnblogs.com/fangjian0423/archive/2014/07/02/spring-beanPostProcessor.html
https://www.cnblogs.com/zrtqsk/p/3735273.html

### BeanPostProcessor[interface]
>bean的后置处理器，所有bean初始化前后处理工作
  - postProcessBeforeInitialization: 在bean初始化之前工作
  - postProcessAfterInitialization: 在bean初始化之后工作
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