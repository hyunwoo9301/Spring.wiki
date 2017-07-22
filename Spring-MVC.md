## Spring MVC
### Spring MVC 흐름 
1) 클라이언트의 HTTP 요청
2) DispatcherServlet에 의해 요청이 가로채짐
3) Handler Mapping을 통해 컨트롤러를 찾음
4) DispatcherServlet은 해당 컨트롤러에 처리를 위임
5) 컨트롤러는 처리 결과를 DispatcherServlet으로 반환
6) DispatcherServlet은 클라이언트에 View를 응답

### DispatcherServlet
클라이언트의 요청을 받아 요청을 처리할 컨트롤러에 처리를 위암, 컨트롤러의 처리 결과를 클라이언트에 제공한다.

* DispatcherServlet의 설정
  * web.xml
    * <servlet-name>
    * <servlet-Class>에 Servlet 등록
      * Spring에서 제공하는 Servlet 재사용
      * Custom Servlet 개발
    * 사용자 요청을 처리할 Controller 목록
    * 사용자에게 보여줄 화면을 찾는 ViewResolver

사용자 요청을 처리할 Controller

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

