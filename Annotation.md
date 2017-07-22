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
