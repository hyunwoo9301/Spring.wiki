## Spring MVC
### Spring MVC 흐름 
1) 클라이언트의 HTTP 요청
2) DispatcherServlet에 의해 요청이 가로채짐
3) Handler Mapping을 통해 컨트롤러를 찾음
4) DispatcherServlet은 해당 컨트롤러에 처리를 위임
5) 컨트롤러는 처리 결과를 DispatcherServlet으로 반환
6) DispatcherServlet은 클라이언트에 View를 응답

### DispatcherServlet
클라이언트의 요청을 받아 요청을 처리할 컨트롤러에 처리를 위임, 컨트롤러의 처리 결과를 클라이언트에 제공한다.

DispatcherServlet 설정
1) Spring에서 제공하는 Servlet 사용
* web.xml
  * ContextLoaderListener 등록
```
<listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>
```
  * ContextConfigLocation 등록
```
<servlet>
        <servlet-name>audio-admin</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>/WEB-INF/servlet.xml</param-value>
        </init-param>
    </servlet>
```
* servlet.xml
  * 사용자 요청을 처리할 Controller 등록
```
<context:component-scan base-package="[package-name]" use-default-filters="false">
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Controller"/>
</context:component-scan>
```
  * 사용자에게 보여줄 화면을 찾는 [ViewResolver](http://isstory83.tistory.com/117)
```
<bean id="jspViewResolver" class="org.springframework.web.servlet.view.UrlBasedViewResolver">
        <property name="viewClass" value="org.springframework.web.servlet.view.JstlView"/> <!--JSTL 사용-->
        <property name="prefix" value="/WEB-INF/view/"/>
        <property name="suffix" value=".jsp"/>
</bean>
```

2) [[Custom Servlet|Custom Servlet]] 


@Component
  * 스프링이 관리하는 컴포넌트를 나타내는 일반적인 스테레오 타입
  * 구체화된 형태
    * Repository
    * Service
    * Controller

@ResponseMapping
@RequestMapping
@ResponseBody
@RequestBody
@ResponseHeader
@RequestHeader
### Annotation
classpath scanning을 통해으로 구현한 클래스가 자동으로 등록되게 한다. 

@Controller
* Dispatc

@RestController
* 객체를 간단히 JSON/XML 타입으로 반환하는 REST 서비스를 위한 컨트롤러
* @ResponseBody 없이도 컨트롤러를 통해 반환되는 Http Response가 자동으로 JSON으로 변환된다.

