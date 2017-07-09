## 프로젝트 생성
Intellij에서 시작프로젝트를 Maven으로 설정하고, groupId, artifactId를 설정하여 프로젝트를 생성한다.

## Maven 설정
pom.xml에 Spring과 관련된 dependency를 추가하고 Auto-Import를 Enable한다.
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>4.3.1.RELEASE</version>
    </dependency>

    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-web</artifactId>
        <version>4.3.1.RELEASE</version>
    </dependency>

    <dependency>
        <groupId>javax.servlet</groupId>
        <artifactId>servlet-api</artifactId>
        <version>2.5</version>
    </dependency>
</dependencies>