### Annotation
@를 이용한 주
classpath scanning을 통해으로 구현한 클래스가 자동으로 등록되게 한다. 

@Component
  * 스프링이 관리하는 컴포넌트를 나타내는 일반적인 스테레오 타입
  * 유즈케이스에 의해 구체화된 형태는 아래와 같다.
    * Repository - DAO에 적용, DB Exception Translation 기능, 영속성을 가지는 속성(DB,File)
    * Service - 비즈니스 로직
    * Controller - 
    * RestContoller

@ResponseMapping
@RequestMapping
@ResponseBody
@RequestBody
@ResponseHeader
@RequestHeader


@Contoller
* [[Spring MVC|Spring MVC]]

@RestContoller
* [[Spring REST|Spring REST]]