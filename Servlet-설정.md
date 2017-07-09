## servlet 생성
> java 폴더에 servlet을 추가

{
public class SimpleServlet extends HttpServlet {
    public SimpleServlet () {
        System.out.println("===>SimpleServlet 객체 생성");
    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        System.out.println("doGet()메소드 호출");
    }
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
