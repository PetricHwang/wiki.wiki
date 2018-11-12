application.properties
```java
# spring jpa
spring.jpa.database=MYSQL
spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.hibernate.naming.physical-strategy=org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrategy

spring.datasource.url=jdbc:mysql://192.168.3.188:3306/dbname?useUnicode=true&characterEncoding=UTF-8&useSSL=false
spring.datasource.username=dbuser
spring.datasource.password=dbpass
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
```
entity
```java
@Entity
@Table(name = "id_carrier")
public class Idcarrier {
    private static final int INITIAL_VALUE = 1000000000;
    @Id
    // 方法1：指定初始值:，只能是int类型；增长大小1
    // @TableGenerator(name = "idSequences", initialValue = INITIAL_VALUE, allocationSize = 1)
    // @GeneratedValue(strategy = GenerationType.TABLE, generator = "idSequences")
    // 方法2：数据库脚本建表并指定id起始值，托管给数据管理id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Date createdAt = new Date();

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public Date getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(Date createdAt) {
        this.createdAt = createdAt;
    }

    @Override
    public String toString() {
        return ToStringBuilder.reflectionToString(this, ToStringStyle.SHORT_PREFIX_STYLE);
    }
}
```
dao
```java
public interface IdcarrierRepository extends JpaRepository<Idcarrier, Long>{

}
```
