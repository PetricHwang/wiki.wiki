- [quartz定时报错](#quartz定时报错)
- [quartz深入分析](#quartz深入分析)

## quartz定时报错
> quartz定时报错，连接失效出现问题排查
```
Jan  9 09:28:04 ip-10-200-120-59 server: {"@timestamp":"2019-01-09T09:28:04.013+00:00","@version":1,
"message":"[c3p0] A PooledConnection that has already signalled a Connection error is still in use!",
"logger_name":"com.mchange.v2.c3p0.impl.NewPooledConnection","thread_name":"schedulerFactoryBean_QuartzSchedulerThread",
"level":"WARN","level_value":30000,"project":"syncssservice"}
Jan  9 09:28:04 ip-10-200-120-59 server: {"@timestamp":"2019-01-09T09:28:04.013+00:00","@version":1,
"message":"[c3p0] Another error has occurred [ com.mysql.jdbc.exceptions.jdbc4.MySQLNonTransientConnectionException: 
No operations allowed after connection closed. ] which will not be reported to isteners!",
"logger_name":"com.mchange.v2.c3p0.impl.NewPooledConnection","thread_name":"schedulerFactoryBean_QuartzSchedulerThread","level":"WARN",
"level_value":30000,"stack_trace":"com.mysql.jdbc.exceptions.jdbc4.MySQLNonTransientConnectionException: No operations allowed after connection closed.\n\tat 
sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)\n\tat sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)\n\tat
 sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)\n\tat java.lang.reflect.Constructor.newInstance(Constructor.java:423)\n\tat 
 com.mysql.jdbc.Util.handleNewInstance(Util.java:425)\n\tat com.mysql.jdbc.Util.getInstance(Util.java:408)\n\tat com.mysql.jdbc.SQLError.createSQLException(SQLError.java:918)\n\tat 
 com.mysql.jdbc.SQLError.createSQLException(SQLError.java:897)\n\tat com.mysql.jdbc.SQLError.createSQLException(SQLError.java:886)\n\tat 
 com.mysql.jdbc.SQLError.createSQLException(SQLError.java:860)\n\tat com.mysql.jdbc.ConnectionImpl.throwConnectionClosedException(ConnectionImpl.java:1187)\n\tat 
 com.mysql.jdbc.ConnectionImpl.checkClosed(ConnectionImpl.java:1182)\n\tat com.mysql.jdbc.ConnectionImpl.rollback(ConnectionImpl.java:4546)\n\tat 
 com.mchange.v2.c3p0.impl.NewProxyConnection.rollback(NewProxyConnection.java:855)\n\tat sun.reflect.GeneratedMethodAccessor4462.invoke(Unknown Source)\n\tat 
 sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)\n\tat java.lang.reflect.Method.invoke(Method.java:498)\n\tat 
 org.quartz.impl.jdbcjobstore.AttributeRestoringConnectionInvocationHandler.invoke(AttributeRestoringConnectionInvocationHandler.java:73)\n\tat 
 com.sun.proxy.$Proxy3369.rollback(Unknown Source)\n\tat org.quartz.
```
> 解决办法：分析https://blog.csdn.net/l2000h_ing/article/details/78621632

PoolingConnectionProvider:maxIdleSeconds
```
private void initialize(
	String dbDriver, 
	String dbURL, 
	String dbUser,
	String dbPassword, 
	int maxConnections, 
	int maxStatementsPerConnection, 
	String dbValidationQuery,
	boolean validateOnCheckout,
	int idleValidationSeconds,
	int maxIdleSeconds // 重点这个设置，若为0则永不丢弃。Default: 0
        ) throws SQLException, SchedulerException {
}
```
解决办法：
1.查看源码看是否加上需要加上最大空闲时间 设置为60s

quartz的属性配置是discardIdleConnectionsSeconds

org.quartz.dataSource.myDS.discardIdleConnectionsSeconds：60

2.validationQuery:每次返回连接时执行数据库sql查询到池中确保它仍然有效。

org.quartz.dataSource.myDS.validationQuery：SELECT 1 FROM DUAL

## quartz深入分析
> 阅读源码 https://www.cnblogs.com/youzhibing/p/10056696.html
