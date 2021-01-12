# 迁移到SpringBoot

## 原项目介绍

基于ssm框架+jsp开发 ，配置文件较多（其余待补充）



## 改造目标

- 切换到springboot，精简配置文件（已经完成springboot，配置文件完成部分）
- 前端重构，替换掉jsp（规划中）
- 现代码结构如下（配置文件暂未清理）：

![image-20210108181723707](assets/image-20210108181723707.png)



## 改造过程

 ### 前置条件

-   配置maven本地仓库

    设置module中resources标记（*这里由于原项目页面文件位于webapp下，故resources folder需要包含webapp*）

    ![image-20210112150353317](assets/image-20210112150353317.png)

  

 ### springboot配置

- pom依赖配置

  添加springboot所需依赖，添加之后可以根据idea提示或者其他依赖分析插件去掉冗余的依赖，将mybatis、pagehelper等依赖换成对应springboot的依赖（这个应该是可选的，不过最好换了，插件对springboot应该有更好的支持）

  ```xml
  <parent>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-parent</artifactId>
      <version>2.4.1</version>
  </parent>
  <!-- spring核心包 -->
  <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <!--内置tomcat容器，jsp需要引入此依赖-->
  <dependency>
      <groupId>org.apache.tomcat.embed</groupId>
      <artifactId>tomcat-embed-jasper</artifactId>
  </dependency>
  ```

  


- 添加入口类StartApplication.java 

  **@MapperScan需要指向dao接口所在的包路径，否则mybatis会找不到**

  ```java
  @SpringBootApplication
  @MapperScan("com.plm.dao")
  public class StartApplication {
      public static void main(String[] args) {
          SpringApplication.run(StartApplication.class);
      }
  }
  
  ```

- 添加主配置文件application.properties

  *注意：由于前台页面文件不是位于resource目录，并且使用jsp开发，需要在配置文件中指定视图前缀 spring.mvc.view.prefix 和 后缀 spring.mvc.view.suffix*
  
  ```properties
  server.port = 8080
  #spring mvc
  spring.mvc.view.prefix=/WEB-INF/jsp/
  spring.mvc.view.suffix=.jsp
  #数据库
  spring.datasource.url=jdbc:mysql://localhost:3306/db_plm?serverTimezone=UTC&useUnicode=true&characterEncoding=utf8&useSSL=false&allowPublicKeyRetrieval=true
  spring.datasource.username=root
  spring.datasource.password=123456
  spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
  spring.datasource.type=com.alibaba.druid.pool.DruidDataSource
  # 初始化连接数
  spring.datasource.druid.initial-size=1
  # 最小空闲连接数，一般设置和initial-size一致
  spring.datasource.druid.min-idle=1
  # 最大活动连接数
  spring.datasource.druid.max-active=20
  # 从连接池获取连接超时
  spring.datasource.druid.max-wait=60000
  #配置mapper
  mybatis.mapper-locations=classpath:**/mapper/*.xml
  #pagehelper
  pagehelper.helperDialect=mysql
  pagehelper.reasonable=true
  pagehelper.supportMethodsArguments=true
  pagehelper.params=count=countSql
  pagehelper.autoRuntimeDialect=true
  #邮箱
  spring.mail.username=xxxx@163.com
  #spring.mail.password   填写授权码
  spring.mail.password=xxxxxxx
  #spring.mail.host   填写邮箱供应的SMTP地址
  spring.mail.host=smtp.163.com
  spring.mail.port=465
  spring.mail.properties.mail.smtp.ssl.enable=true
  spring.mail.protocol=smtp
  #日志
logging.level.web=debug
  ```
  
- 运行调试

  在这一步遇到了不少问题，比如：

  - mapper找不到

    切换到springboot后，没有读取mybatis.xml文件，解决方法是在application.properties中指定mybatis.mapper-locations=classpath:**/mapper/*.xml

  - 数据库安全问题

    配置useSsl和allowPublicKeyRetrieval后解决

  - 页面404

    配置spring.mvc.view.prefix spring.mvc.view.suffix

  - DEBUG下能够正常访问，打包时丢失配置文件

    解决方法：修改pom下build->resouces标签，添加以下配置：

    ```xml
    <!--build时包含resources下面的配置文件-->
    <resource>
        <directory>src/main/resources</directory>
        <includes>
            <include>**/*.properties</include>
            <include>**/*.xml</include>
            <include>**/*.yml</include>
        </includes>
        <filtering>false</filtering>
    </resource>
    ```

    