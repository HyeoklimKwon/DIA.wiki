# adb 설정

### 사용 이유

* 이걸로 사용자가 기기에 연결, 기기에 apk 설치 등이 가능
* 환경 변수로 설정해서 adb.exe를 매번 열지 안도록 설정

### 환경변수 설정

1. 내컴퓨터 - 속성 - 고급 시스템 설정 - 환경변수에 들어간다
2. 시스템 변수 에서 Path 클릭 후 맨 아래에 C:\\Users\\본인계정명\\AppData\\Local\\Android\\sdk\\platform-tools 를 입력후 확인을 누른다.
3. 해당 경로에 들어가서 adb version 이라고 입력해보면 잘 나온걸 볼 수 있다

# Android apk 설치

1. 상단 \[Build\] → \[Generate Signed Bundle or APK\]
2. APK 클릭 후 Next
3. Create new 클릭
4. Key store path 설정
   1. C드라이브 내로 설정해주어야 함
5. 비밀번호 설정 및 Next
6. release 클릭 후 Finish
7. 이후 완료되었다는 메세지에 locate를 클릭하면 설치된 경로가 열림

### \[참고\] https://zinle.tistory.com/519

# Wear OS 설정

1. 설정에서 ADB debugging 옵션을 활성화
   1. adb로 무언갈 할 수 있게 해줌
2. 잠시 후 ip와 포트가 나옴. 기록해뒀다가 연결에 사용

### 연결

* adb connect \[HOST:PORT\]
* 이후 워치에서 ok눌러서 연결

### 여러 디바이스 인식 문제

* **adb -s \[디바이스 이름\] \[수행할 명령어\] (대상 타켓을 -s 옵션으로 지정한다.)**

### 설치

* adb push 경로/apk이름.apk /sdcard
  * 해당 경로의 apk를 /sdcard에 다운로드
* adb -e install apk이름.apk
  * 다운로드한 apk 설치
* [여러 디바이스의 경우](https://www.a7la-home.com/ko/how-to-install-apks-on-wear-os-smartwatcheshttps://www.a7la-home.com/ko/how-to-install-apks-on-wear-os-smartwatches)
  * [adb -s \[디바이스 이름\] -e install apk이름.apk 이런 형식](https://www.a7la-home.com/ko/how-to-install-apks-on-wear-os-smartwatcheshttps://www.a7la-home.com/ko/how-to-install-apks-on-wear-os-smartwatches)

### \[참고\] https://www.a7la-home.com/ko/how-to-install-apks-on-wear-os-smartwatches

# Stomp?

* WebSocket위에서 동작하는 문자 기반 메세징 프로토콜
* 클라이언트와 서버가 전송할 메세지의 유형, 형식, 내용들을 정의하는 매커니즘
* TCP와 웹소켓 같은 신뢸 수 있는 양방향 스트리밍 네트워크 프로토콜에서 사용 가능
* 기본적으로 pub/sub 구조

![Untitled__11\_](uploads/43b48ec2974053340bb8e8a005e63d56/Untitled__11\_.png)## naver 이메일 설정

* 네이버 메일 → 환경설정 → POP3/IMAP 설정 - POP3/SMTP 사용 사용함 설정
* 이미지

  ![Untitled__7\_](/ssafy_opensource/7th_dia/-/wikis/uploads/872fb973bb454bc30fb94e3c266b4697/Untitled__7\_.png)

  ![Untitled__8\_](/ssafy_opensource/7th_dia/-/wikis/uploads/b051dbd774526e238eddeca8b077abb0/Untitled__8\_.png)

  ![Untitled__9\_](/ssafy_opensource/7th_dia/-/wikis/uploads/ab6a0d04ad93b6c712e9730442dc03ba/Untitled__9\_.png)

  ![Untitled__10\_](/ssafy_opensource/7th_dia/-/wikis/uploads/2816ede5777937397c62a42fdb719a05/Untitled__10\_.png)

### Spring

* MailConfig

  ```
  package com.ssafy.backend.config;
  
  import org.springframework.beans.factory.annotation.Value; import org.springframework.context.annotation.Bean; import org.springframework.context.annotation.Configuration; import org.springframework.mail.javamail.JavaMailSender; import org.springframework.mail.javamail.JavaMailSenderImpl;
  
  import java.util.Properties;
  
  @Configuration public class MailConfig { // env 파일에 저장된 값 사용 @Value("${mail.host}") private String mailHost; @Value("${mail.username}") private String mailUsername; @Value("${mail.userpassword}") private String mailUserpassword; @Value("${mail.port}") private int mailPort;
  @Bean
  public JavaMailSender javaMailService(){
      JavaMailSenderImpl javaMailSender = new JavaMailSenderImpl();
  
      javaMailSender.setHost(mailHost);
      javaMailSender.setUsername(mailUsername);
      javaMailSender.setPassword(mailUserpassword);
      javaMailSender.setPort(mailPort);
  
      javaMailSender.setJavaMailProperties(getMailProperties());
  
      return javaMailSender;
  }
  
  private Properties getMailProperties(){
      Properties properties = new Properties();
  
      properties.setProperty("mail.transport.protocol", "smtp"); // 프로토콜 설정
      properties.setProperty("mail.smtp.starttls.enable", "true"); // smtp strattles 사용
      properties.setProperty("mail.debug", "true"); // 디버그 사용
      properties.setProperty("mail.smtp.auth", "true"); // smtp 인증
      properties.setProperty("mail.smtp.ssl.enable","true"); // ssl 사용
      properties.setProperty("mail.smtp.ssl.trust", mailHost); // ssl 인증 서버는 smtp.naver.com
  
      return properties;
  }
  }
  ```
* MailController \*

  ```
  package com.ssafy.backend.config;
  
  import org.springframework.beans.factory.annotation.Value; import org.springframework.context.annotation.Bean; import org.springframework.context.annotation.Configuration; import org.springframework.mail.javamail.JavaMailSender; import org.springframework.mail.javamail.JavaMailSenderImpl;
  
  import java.util.Properties;
  
  @Configuration public class MailConfig { // env 파일에 저장된 값 사용 @Value("${mail.host}") private String mailHost; @Value("${mail.username}") private String mailUsername; @Value("${mail.userpassword}") private String mailUserpassword; @Value("${mail.port}") private int mailPort;
  @Bean
  public JavaMailSender javaMailService(){
      JavaMailSenderImpl javaMailSender = new JavaMailSenderImpl();
  
      javaMailSender.setHost(mailHost);
      javaMailSender.setUsername(mailUsername);
      javaMailSender.setPassword(mailUserpassword);
      javaMailSender.setPort(mailPort);
  
      javaMailSender.setJavaMailProperties(getMailProperties());
  
      return javaMailSender;
  }
  
  private Properties getMailProperties(){
      Properties properties = new Properties();
  
      properties.setProperty("mail.transport.protocol", "smtp"); // 프로토콜 설정
      properties.setProperty("mail.smtp.starttls.enable", "true"); // smtp strattles 사용
      properties.setProperty("mail.debug", "true"); // 디버그 사용
      properties.setProperty("mail.smtp.auth", "true"); // smtp 인증
      properties.setProperty("mail.smtp.ssl.enable","true"); // ssl 사용
      properties.setProperty("mail.smtp.ssl.trust", mailHost); // ssl 인증 서버는 smtp.naver.com
  
      return properties;
  }
  }
  ```
* MailService

```
package com.ssafy.backend.service;

import org.springframework.beans.factory.annotation.Autowired; import org.springframework.beans.factory.annotation.Value; import org.springframework.mail.MailException; import org.springframework.mail.javamail.JavaMailSender; import org.springframework.stereotype.Service;

import javax.mail.MessagingException; import javax.mail.internet.InternetAddress; import javax.mail.internet.MimeMessage; import java.io.UnsupportedEncodingException; import java.util.Random;

@Service public class MailService{ @Autowired JavaMailSender emailsender; // Bean 등록해둔 MailConfig 를 emailsender 라는 이름으로 autowired
@Value("${mail.useremail}")
private String mailEmail;
@Value("${mail.username}")
private String mailName;

private String ePw; // 인증번호

// 메일 내용 작성
public MimeMessage createMessage(String to) throws MessagingException, UnsupportedEncodingException {
    MimeMessage message = emailsender.createMimeMessage();

    message.addRecipients(MimeMessage.RecipientType.TO, to);// 보내는 대상
    message.setSubject("회원가입 이메일 인증");// 제목

    StringBuilder msgg = new StringBuilder();
    msgg.append("<div style='margin:100px;'>");
    msgg.append("<h1>ttt 회원가입 인증 메일</h1>");
    msgg.append("<div>");
    msgg.append("Code : ").append(ePw);
    msgg.append("</div>");
    msgg.append("</div>");

    message.setText(msgg.toString(), "utf-8", "html");// 내용, charset 타입, subtype
    // 보내는 사람의 이메일 주소, 보내는 사람 이름
    message.setFrom(new InternetAddress(mailEmail, mailName));// 보내는 사람

    return message;
}

// 랜덤 인증 코드 전송
public String createKey() {
    StringBuffer key = new StringBuffer();
    Random rnd = new Random();

    for (int i = 0; i < 8; i++) { // 인증코드 8자리
        int index = rnd.nextInt(3); // 0~2 까지 랜덤, rnd 값에 따라서 아래 switch 문이 실행됨

        switch (index) {
            case 0:
                key.append((char) ((int) (rnd.nextInt(26)) + 97));
                // a~z (ex. 1+97=98 => (char)98 = 'b')
                break;
            case 1:
                key.append((char) ((int) (rnd.nextInt(26)) + 65));
                // A~Z
                break;
            case 2:
                key.append((rnd.nextInt(10)));
                // 0~9
                break;
        }
    }

    return key.toString();
}

// 메일 발송
// sendSimpleMessage 의 매개변수로 들어온 to 는 곧 이메일 주소가 되고,
// MimeMessage 객체 안에 내가 전송할 메일의 내용을 담는다.
// 그리고 bean 으로 등록해둔 javaMail 객체를 사용해서 이메일 send!!
public String sendSimpleMessage(String to) throws Exception {

    ePw = createKey(); // 랜덤 인증번호 생성

    MimeMessage message = createMessage(to); // 메일 발송
    try {// 예외처리
        emailsender.send(message);
    } catch (MailException es) {
        es.printStackTrace();
        throw new IllegalArgumentException();
    }

    return ePw; // 메일로 보냈던 인증 코드를 서버로 반환
}
}
```

* env.properties

mail.host = smtp.naver.com mail.username = 아이디 mail.userpassword= 비밀번호 mail.port= 465 mail.useremail = 이메일