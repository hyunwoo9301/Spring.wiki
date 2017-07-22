### Singleton Pattern
프로그램 내에서 하나의 인스턴스로 관리, 생성자를 private로 선언해 외부에서 직접 new 키워드로 생성을 막음
```
class Singleton{
    private static Singleton instance = new Singleton();
    private Singleton(){}
    public static Singleton getInstance(){
        return instance;
    }
}
```