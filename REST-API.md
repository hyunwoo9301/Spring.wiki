## REST
MVC 컨트롤러와 REST 컨트롤러의 주요 차이점은 HTTP 응답 바디가 생성되는 방식이다. 
* MVC 컨트롤러는 View 기술을 사용하지만, RESTful 웹 서비스 컨트롤러는 객체를 반환하기 만하면 객체 데이터는 JSON / XML 형식의 HTTP 응답에 직접 작성되게 됩니다.
Spring 에서 restful 하게 작성하기 위해 @Controller 내에 @ResponseBody 사용하거나 혹은 @RestController 을 사용할 수 있습니다.


### RestTemplate
Spring에서 제공하는 HTTP Request 요청을 처리할 수 있게 설계된 모듈이다.
* REST 요청에 최적화 되어 있으나, JSON 타입의 API요청이 아닌 경우에도 사용가능하다.
* RestTemplate이 등장하기 전에는 URLConnection(jdk), httpClient(apache library)를 사용하였다.
* Method
    * ANY: exchange(): RequestEntity를 매개변수로가지며, URI로 요청하고 ResponseEntity를 반환한다.
    * POST: postForObject(), postForLocation(): URI로 POST, postfix를 반환한다.
    * GET: getForObject(), getForEntity(): URI로 GET하고 postfix를 반환한다.

### HttpEntity
Spring에서 제공하는 HttpEntity는 http 프로토콜을 이용하는 통신의 header와 body 관련 정보를 저장할 수 있게 한다.

### RequestEntity, ResponseEntity
* ResponseEntity: HttpEntity를 상속받아 statusCode(HttpStatus)를 추가한 클래스
* RequestEntity: HttpEntity를 상속받아 HttpMethod(GET, POST, PUT, DELETE 등)와 uri를 추가한 클래스
