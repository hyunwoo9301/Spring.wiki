## servlet 생성
> java 폴더에 servlet을 추가

    import javax.servlet.ServletException;
    import javax.servlet.http.HttpServlet;
    import javax.servlet.http.HttpServletRequest;
    import javax.servlet.http.HttpServletResponse;
    import java.io.IOException;

    public class SimpleServlet extends HttpServlet {
        public SimpleServlet () {
            System.out.println("===>SimpleServlet 객체 생성");
        }

        protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
            System.out.println("doGet()메소드 호출");
        }
    }



## web.xml
> servlet 등록

    <servlet>
        <servlet-name>simple</servlet-name>
        <servlet-class>SimpleServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>simple</servlet-name>
        <url-pattern>/simple.do</url-pattern>
    </servlet-mapping>


## 설정 확인
Tomcat 서버 Configuration 후 http://localhost:8080/simple.do 로 연결 확인