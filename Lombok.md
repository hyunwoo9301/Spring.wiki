### lombok이란?
애노테이션 하나로 자동으로 바이트코드를 만들어주는 라이브러리

### @Data
* Constructor, Getter, Setter, hasCode, equals, toString 등을 자동으로 생성해주는 라이브러리
* staticConstructor 속성을 통해 static한 생성자를 만들 수 있다. ex) (staticConstructor = "valueOf")
  * final 변수는 필수 생성자에 포함된다. 하지만 new로는 초기화할 수 없다.
  * DataObject dataObject = DataObject.valueOf(value); 로 사용가능하다.

### @XXXXArgsConstructor
> 생성자를 생성해주는 애노테이션
* NoArgsConstructor
* AllArgsConstructor
* RequiredArgsConstructor

### @Getter, @Setter
