# api implementation https://blog.csdn.net/u011598031/article/details/82152071
``` 
// 推荐 implementation
api(compile) a->b, b->c, a->c
implementation a->b, b->c, a!->c
testImplementation 'junit:junit:4.12'
```



https://docs.gradle.org/current/userguide/java_plugin.html#sec:some_source_set_examples
https://blog.csdn.net/itfootball/article/details/42672271

* 原理
http://www.cnblogs.com/davenkin/p/gradle-learning-1.html 

------------------------------------
* [gradle中如何实现maven的bom功能](https://www.coder4.com/archives/5884)
* [gradle 中 添加插件的方法和注意点](https://blog.csdn.net/xiaoliuliu2050/article/details/53424753)
* [Spring IO Platform简介及示例-io.spring.dependency-management](https://www.cnblogs.com/chenliyang/p/6542867.html)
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

```
// buildscript表示gradle需要的插件
buildscript {
    ext {
        springBootVersion = '1.5.15.RELEASE'
    }
    repositories {
        maven { url "http://maven.aliyun.com/nexus/content/groups/public/" }
        maven { url "https://plugins.gradle.org/m2/" }
        mavenCentral()
    }
    dependencies {
        // #org.springframework.boot
        classpath "org.springframework.boot:spring-boot-gradle-plugin:${springBootVersion}"
        // #io.spring.dependency-management 自动寻找依赖版本(https://plugins.gradle.org/plugin/io.spring.dependency-management)
        classpath "io.spring.gradle:dependency-management-plugin:1.0.6.RELEASE"
        // #sonarqube-gradle-plugin
        classpath "org.sonarsource.scanner.gradle:sonarqube-gradle-plugin:2.6.2"
    }
}

apply plugin: 'java'
apply plugin: 'idea'
apply plugin: 'war'
apply plugin: 'io.spring.dependency-management' // #io.spring.dependency-management 自动寻找依赖版本
apply plugin: 'org.springframework.boot' // #org.springframework.boot
apply plugin: 'org.sonarqube' // #sonarqube-gradle-plugin

assert JavaVersion.current().java8Compatible:
        "At least Java $javaVersion is required, current JVM is ${JavaVersion.current()}"
ext {
    def envArg = 'projectEnv'
    def projectEnvList = ['local', 'developing', 'staging', 'proxia', 'pro']
    def hasEnvProp = projectEnvList.contains(project.properties.get(envArg))
    if (!hasEnvProp) {
        println """
    ==> missing: `$envArg` with `-P$envArg` option one of ${projectEnvList.toListString()}
    ==> example: `-P$envArg=developing`"""

        projectEnv = 'local'

        println """    ==> use default project env: ${project[envArg]}
        """
    } else {
        println """
    ==> use project env: ${project.properties.get(envArg)}
        """
    }
}

group 'com.ccsa'

sourceCompatibility = 1.8
targetCompatibility = 1.8

war {
    baseName = 'lotteryservice'
}

tasks.withType(JavaCompile) {
    options.encoding = 'UTF-8'
}

repositories {
    maven { url 'http://maven.aliyun.com/nexus/content/groups/public/' }
    mavenCentral()
}

processResources {
    filesMatching('application.properties') {
        expand(project.properties)
    }
}

// #spring-cloud-dependencies
ext {
    springCloudVersion = 'Edgware.SR5'
}

dependencies {
    compile("org.springframework.boot:spring-boot-starter-web")
    compile("org.springframework.boot:spring-boot-starter-aop")
    compile("org.springframework.boot:spring-boot-starter-data-mongodb")
    compile("commons-codec:commons-codec:1.11")
    compile("org.apache.commons:commons-lang3:3.7")
    compile("org.bouncycastle:bcprov-jdk15on:1.60")

    compile(fileTree(dir: 'libs', include: ['*.jar']))

    compile("org.springframework.cloud:spring-cloud-starter-sleuth") // trace chain
    compile("net.logstash.logback:logstash-logback-encoder:4.11")  // logstash

    runtime("org.springframework.boot:spring-boot-starter-actuator")
    runtime("org.springframework.boot:spring-boot-devtools")
    testCompile("org.springframework.boot:spring-boot-starter-test")
}



dependencyManagement {
    dependencies {
        imports {
            // #spring-cloud-dependencies
            mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
        }
    }
}
```

// 参考
```
buildscript {
   ext {
      springBootVersion = '1.5.9.RELEASE'
   }
   repositories {
      mavenCentral()
   }
   dependencies {
      classpath("org.springframework.boot:spring-boot-gradle-plugin:${springBootVersion}")
   }
}
apply plugin: 'java'
apply plugin: 'eclipse'
apply plugin: 'org.springframework.boot'

group = 'com.yiibai'
version = '0.0.1-SNAPSHOT'
sourceCompatibility = 1.8

repositories {
   mavenCentral()
}
ext {
   springCloudVersion = 'Edgware.RELEASE'
}
dependencies {
   compile('org.springframework.cloud:spring-cloud-config-server')
   testCompile('org.springframework.boot:spring-boot-starter-test')
}
dependencyManagement {
   imports {
      mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
   }
}
```