https://docs.gradle.org/current/userguide/java_plugin.html#sec:some_source_set_examples
https://blog.csdn.net/itfootball/article/details/42672271

* 原理
http://www.cnblogs.com/davenkin/p/gradle-learning-1.html 

------------------------------------
* @see https://www.cnblogs.com/mr-wuxiansheng/p/6189438.html
```
dependencyManagement {
    dependencies {
        imports {
            mavenBom("org.springframework.cloud:spring-cloud-sleuth:${springCloudSleuthVersion}")
            mavenBom("org.springframework.boot:spring-boot-dependencies:${springBootVersion}")
        }
    }
}
```