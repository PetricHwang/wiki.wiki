- [MySQL](#mysql)
- [MongoDB](#mongodb)

### MySQL
build.gradle
```java
compile("org.springframework.boot:spring-boot-starter-data-jpa")
compile("mysql:mysql-connector-java")
```

application.properties
```java
# spring jpa
spring.jpa.database=MYSQL
spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.hibernate.naming.physical-strategy=org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrategy

spring.datasource.url=jdbc:mysql://192.168.1.222:3306/dbname?useUnicode=true&characterEncoding=UTF-8&useSSL=false
spring.datasource.username=dbuser
spring.datasource.password=dbpass
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
```
entity
```java
@Entity
@Table(name = "user")
public class User {
    private static final int INITIAL_VALUE = 1000000000;
    @Id
    // 方法1：指定初始值:，只能是int类型；增长大小1
    // @TableGenerator(name = "idSequences", initialValue = INITIAL_VALUE, allocationSize = 1)
    // @GeneratedValue(strategy = GenerationType.TABLE, generator = "idSequences")
    // 方法2：数据库脚本建表并指定id起始值，托管给数据管理id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Date createdAt = new Date();

    // TODO setter getter
}
```
dao
```java
public interface UserRepository extends JpaRepository<User, Long>{

}
```
>数据指定初始值脚本
```sql
CREATE DATABASE test DEFAULT CHARACTER SET utf8;
use test;
CREATE TABLE `user` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `created_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1000000000000000000 DEFAULT CHARSET=utf8;
```

### MongoDB
build.gradle
```java
compile("org.springframework.boot:spring-boot-starter-data-mongodb")
```

application.properties
```java
# mongodb
spring.data.mongodb.field-naming-strategy=org.springframework.data.mapping.model.SnakeCaseFieldNamingStrategy

spring.data.mongodb.uri=mongodb://dbuser:dbpass@192.168.3.182:27017/dbname?readPreference=primaryPreferred
```
Annotation
```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface AutoValue {

}
```
SaveMongoEventListener
```java
@Component
public class SaveMongoEventListener extends AbstractMongoEventListener<Object> {
    @Autowired
    private MongoTemplate mongoTemplate;

    @Override
    public void onBeforeConvert(BeforeConvertEvent<Object> event) {
        final Object source = event.getSource();

        if (source != null) {
            ReflectionUtils.doWithFields(source.getClass(), new ReflectionUtils.FieldCallback() {
                @Override
                public void doWith(Field field) throws IllegalArgumentException, IllegalAccessException {
                    ReflectionUtils.makeAccessible(field);
                    // 如果字段添加了我们自定义的AutoValue注解
                    if (field.isAnnotationPresent(AutoValue.class) && field.get(source) instanceof Number
                            && field.getLong(source) == 0) {
                        // field.get(source) instanceof Number &&
                        // field.getLong(source)==0
                        // 判断注解的字段是否为number类型且值是否等于0.如果大于0说明有ID不需要生成ID
                        // 设置自增ID
                        field.set(source, getNextId(source.getClass().getSimpleName()));
                    }
                }
            });
        }
    }

    /**
     * 获取下一个自增ID
     *
     * @param collName 集合（这里用类名，就唯一性来说最好还是存放长类名）名称
     * @return 序列值
     */
    private Long getNextId(String collName) {
        Query query = new Query(Criteria.where("collName").is(collName));
        Update update = new Update();
        update.inc("seqId", 1);
        FindAndModifyOptions options = new FindAndModifyOptions();
        options.upsert(true);
        options.returnNew(true);
        SequenceId sequenceId = mongoTemplate.findAndModify(query, update, options, SequenceId.class);
        return sequenceId.getSeqId();
    }
}
```

entity
```java
@Document(collection = "sequence_id")
@TypeAlias("SequenceId")
public class SequenceId {
    @Id
    private String id;

    @CreatedDate
    private Date createdAt;

    @LastModifiedDate
    private Date updatedAt;

    /**
     * 集合名称
     */
    private String collName;

    /**
     * 序列值
     */
    private long seqId;

    // TODO setter getter
}

@Document(collection = "user")
@TypeAlias("User")
public class User {
    @Id
    private String id;

    @CreatedDate
    private Date createdAt;

    @LastModifiedDate
    private Date updatedAt;

    @AutoValue // 重点
    @Indexed(name = "uk_haha", unique = true)
    private long haha;

    // TODO setter getter
}
```
dao
```java
public interface UserRepository extends CrudRepository<User, String>{

}
```
>数据指定初始值脚本
```sql
db.sequence_id.insertOne({
    "coll_name" : "User",
    "seq_id" : NumberLong(1000000000000000000)
})
```