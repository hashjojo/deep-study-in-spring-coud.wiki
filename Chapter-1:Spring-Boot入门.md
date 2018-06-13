
# 一、为什么需要Spring Boot 
1. 简化配置；
2.自身嵌入Jetty、Tomcat等容器，通过Spring Boot构建的项目不再需要打包成war包，然后部署到Tomcat容器这样的步骤；只需要将spring Boot应用打包成jar包，并通过java -jar 命令直接启动运行一个标准化的web应用；
3.在dependencies中引入的如下两个依赖称为：Starter POMS
`
spring-boot-stater-web:全栈web开发模块，包含嵌入式的Tomocat以及spring MVC
spring-boot-stater-test:通用测试模块
`
4.多环境的配置：application-{profile}.properties
* application-dev.properties

