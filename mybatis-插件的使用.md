### mybatis 插件的使用
1. pom 文件中添加引用

```
    <dependencyManagement>
        <!-- 定义版本 -->
        <dependencies>
            <!-- 定义 structure 版本依赖  -->
            <dependency>
                <groupId>cn.structured.boot</groupId>
                <artifactId>structure-dependencies</artifactId>
                <version>1.1.0.RELEASE</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
         <!-- 引用 mybatis plugin starter   -->
        <dependency>
            <groupId>cn.structured.boot</groupId>
            <artifactId>structure-mybatis-plugin-starter</artifactId>
        </dependency>
    </dependency>
```
2. YML 配置

```
# 动态数据源配置
spring:
  datasource:
    dynamic:
      #链接池配置
      hikari:
        max-pool-size: 20
        connection-timeout: 30000
        idle-timeout: 600000
        max-lifetime: 1765000
        primary: master
      datasource:
        master:
          username: root
          password: ENC(Y3ycHCcZGa+N+OK+qXTWA0gJ1L1N+FYrswTgRQEegdKVTefiujYxjlytR6zOuV5Y3AifL/P10yWshYKQaqpkkQ==)
          driver-class-name: com.mysql.cj.jdbc.Driver
          url: jdbc:mysql://127.0.0.1:3306/user?useUnicode=true&useSSL=true&allowMultiQueries=true&verifyServerCertificate=false&serverTimezone=Asia/Shanghai
        slave_1:
          username: root
          password: ENC(Y3ycHCcZGa+N+OK+qXTWA0gJ1L1N+FYrswTgRQEegdKVTefiujYxjlytR6zOuV5Y3AifL/P10yWshYKQaqpkkQ==)
          driver-class-name: com.mysql.cj.jdbc.Driver
          url: jdbc:mysql://127.0.01:3306/user?useUnicode=true&useSSL=true&allowMultiQueries=true&verifyServerCertificate=false&serverTimezone=Asia/Shanghai
```
如果项使用默认的单独数据源配置需要在pom引用移除

```
    <groupId>com.baomidou</groupId>
    <artifactId>dynamic-datasource-spring-boot-starter</artifactId>
```
例如：

```
       <!-- 引用 mybatis plugin starter   -->
    <dependency>
        <groupId>cn.structured.boot</groupId>
        <artifactId>structure-mybatis-plugin-starter</artifactId>
        <exclusions>
            <exclusion>
                <groupId>com.baomidou</groupId>
                <artifactId>dynamic-datasource-spring-boot-starter</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
```
但是这种方式不为推荐，因为会失去 structure 的意义，即使是单库 structure 也是可以解决，只需要配置一个主库便可，只是配置和原生不同需要遵循structure 的配置，structure 的动态数据源引用 dynamic-datasource-spring-boot-starter 详细配置可查阅 dynamic-datasource-spring-boot-starter的官方文档
