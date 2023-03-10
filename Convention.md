**<span dir="">Git Commit & Branch</span>**

**Commit 전략**

* **FEAT** : 새로운 기능 추가
* **FIX** : 버그 수정
* **DOCS** : 문서 수정 및 추가
* **STYLE** : 코드 스타일 관련 변경(코드 포매팅, 세미콜론 누락 등)
* **REFACTOR** : 코드 리팩토링
* **TEST** : 테스트 코드, 리팩토링 테스트 코드 추가
* **CHORE** : 빌드 task 수정, 패키지 매니저 수정(.gitignore 수정 같은 경우)

<pre>\\\\\\\`git commit -m "\\\\\\\\\\\\\\\[FEAT\\\\\\\\\\\\\\\] create new feature 피처 부가 설명" # shift enter 2회 치고 부가 설명 작성\\\\\\\`</pre>![gitflow__1\_](uploads/2bda62b2ccecbceeaccb224899dc0618/gitflow__1\_.png)

<span dir="">#</span># 기본 브랜치

**master**

**develop**

**develop_FE**

**develop_BE**

feature-back/blabla

feature-front/blabla

---

### **기본 설정**

* git flow init -d
  * → error 뜰 시, git stash 후에 다시 git flow init -d
* 각자가 기능을 만들 때

EX) OAuth2기능을 만들고 싶다.

<pre>\\\\\\\\\\\\\\\`git flow feature start OAuth2 git flow feature publish OAuth2 하게 되면 feature/OAuth2 라는 이름으로 브랜치가 생성됨 그리고 개발을 하다가 중간 완료가 된다면, git add . git commit -m "커밋 메세지" git push origin feature/OAuth2 위 명령어를 통하여 중간 저장이 가능하며 최종본이 완성되면 코드리뷰를 통하여 문제가 없음이 확인된다면 git flow feature finish OAuth2 명령어를 사용하여 만들었던 feature/OAuth2 를 develop 브랜치로 merge 한 후, git add . git commit -m "커밋 메세지" git push origin develop\\\\\\\\\\\\\\\`</pre>명령어를 사용하여 merge된 develop 변경사항을 push하여 원격 저장소에 저장

그 후, 기능 개발이 끝난 다음 master에 request merge를 보내고 코드 리뷰로 오류가 없음을 확인 마지막으로 찬이형이 merge 승인 하면 최신 코드인 develop에 있던 코드들이 master로 merge가 됨.

---

### **추가**

git branch : 해당 이름으로 branch 생성

git branch -v : 로컬 branch를 최종 커밋내역과 함께 확인

git branch -r : 리모트 branch를 확인

git branch -a : 모든 branch 확인

git checkout origin : 해당 branch로 이동

리모트 branch를 가져오고 싶을 때

<pre>\\\\\\\\\\\\\\\`\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\[특정이름 지정시\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\] $ git checkout -b work2 origin/work2 \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\[원격 branch 이름을 그대로 사용할 경우\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\] $ git checkout -t origin/work2\\\\\\\\\\\\\\\`</pre>\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\*git branch -m (변경할 branch이름) (변경될 branch이름) : branch 이름 변경\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\*

![June_2024__3\_](uploads/2c79e98f775ee251afea9a09757713fc/June_2024__3\_.png)

### 학습 공유

## 브랜치 종류

* Master
  * 제품으로 출시될 수 있는 브랜치
* Develop
  * 다음 출시 버전을 개발하는 브랜치
* Feature
  * 기능을 개발하는 브랜치
* Release
  * 이번 출시 버전을 준비하는 브랜치
* Hotfix
  * 출시 버전에서 발생한 버그를 수정 하는 브랜치

## 흐름

1. Master만 존재
2. Master에서 Develop 브랜치 생성
3. Develop 브랜치에서 Feature 브랜치 생성
4. Feature 브랜치에서 작업 완료시 Develop 브랜치에 Merge
   * Feature 브랜치는 Mere와 함께 삭제
5. 모든 기능이 Develop에 Merge된 경우 QA를 위해 Release브랜치 생성
6. QA 진행하며 발생한 버그를 Release 브랜치에서 수정
7. QA 통과시 Release 브랜치를 Develop, Master 브랜치 모두에게 Merge
8. Master [브랜치에서 버전 태그 추가](https://techblog.woowahan.com/2553/https://techblog.woowahan.com/2553/)

---

우아한 형제들 기술블로그 - https://techblog.woowahan.com/2553/

## Entity

* 실제 DB 테이블과 매핑되는 핵심 클래스
* DB의 테이블에 존재하는 컬럼들을 필드로 가지는 객체 (테이블이 가지지 않는 컬럼을 필드로 가지면 안됨)
* DB 영속성의 목적으로 사용되는 객체
  * Request, Response 값을 전달하는 클래스로 자용하는것은 지양해야함
* JPA를 사용시 실제 dB와 관련된 중요 역할 담당

<pre>\\\\\\\\\\\\\\\`@Builder @Getter @Entity @NoArgsConstructor public class Membmer { @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long idx; private String name; private String email; public Member(Long idx, String name, String email) { this.idx = idx;\\\\\\\\\\\\\\\` \\\\\\\\\\\\\\\`this.name\\\\\\\\\\\\\\\` \\\\\\\\\\\\\\\`= name;\\\\\\\\\\\\\\\` \\\\\\\\\\\\\\\`this.email\\\\\\\\\\\\\\\` \\\\\\\\\\\\\\\`= email; } }\\\\\\\\\\\\\\\`</pre>## DTO (Data Transfer Object)

* Layer간 데이터 교환이 이루어 질 수 있도록 하는 객체
* JSON serialization과 같은 직렬화에도 사용
* Controller 등 클라이언트단과 직접 마주하는 계층에서는 Entity 대신 DTO를 사용하여 데이터 교환
* 주로 View와 Controller 사이의 데이터를 주고받을때 활용성이 높음
* 목적 : 전달 → 일기, 쓰기 모두 가능, 일회성으로 사용되는 성격이 강함

<pre>\\\\\\\\\\\\\\\`public class MemberDTO { pulic MemberDTO() { } private String name; public String getName() { return name; } public void setName(String name) {\\\\\\\\\\\\\\\` \\\\\\\\\\\\\\\`this.name\\\\\\\\\\\\\\\` \\\\\\\\\\\\\\\`= name; } }\\\\\\\\\\\\\\\`</pre>## VO (Value Object)

* 값 자체를 표현하는 객체
* 객체들의 주소값이 달라도 데이터 값이 같으면 동일한 것으로 여김
* getter, 비지니스 로직 포함 가능
* setter는 가지지 않음
* 필요시 equals, hashCode 메서드 오버라이딩
* read only 특징

## Entity와 DTO 분리

* DB와 View 사이의 역할 분리

---

https://wildeveloperetrain.tistory.com/m/101

### 