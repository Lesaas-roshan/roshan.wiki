# springmvc 文件上传原理
在引入springmvc到项目中时，需要在web.xml和springmvc的配置文件中配置以下内容<br>
```
web.xml 中配置
  <servlet>
    <servlet-name>springServlet</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <init-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>/WEB-INF/spring-mvc.xml</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
    <servlet-name>springServlet</servlet-name>
    <url-pattern>/</url-pattern>
  </servlet-mapping>

springmvc配置中配置
<bean id="multipartResolver" class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
        <property name="defaultEncoding" value="UTF-8" />
	<property name="maxUploadSize" value="10240000000" />
</bean>

```
下面仅从文件上传方面述说DispatcherServlet 类和CommonsMultipartResolver类。