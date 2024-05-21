## 수강 강의

- 섹션 7. 웹 계층 개발
- [x]  홈 화면과 레이아웃
- [x]  회원 등록
- [x]  회원 목록 조회
- [x]  상품 등록
- [x]  상품 목록
- [x]  상품 수정

## [6주차 과제](https://www.notion.so/6-82444f0e7a8d4142b03e459a9dae35e8?pvs=21)

[6주차 과제](https://www.notion.so/6-82444f0e7a8d4142b03e459a9dae35e8?pvs=21)

[[6주차 과제 풀이](https://www.notion.so/6-643c2bc59d9443b899fb34f7c43a15af?pvs=21)](https://www.notion.so/6-643c2bc59d9443b899fb34f7c43a15af?pvs=21)

## 홈 화면과 레이아웃

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/414d40e0-a3ad-4fde-80d7-fa575a7c2556/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/b764ec34-8ce3-4810-9319-ec68b53c45da/Untitled.png)

```java
Logger log = LoggerFactory.getLogger(getClass()); //slf4j 사용 
-> @Slf4j 어노테이션으로 대체 가능
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/0fb72e5e-8310-49ca-ad2e-437dc600059b/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/0bd4e4fe-26c6-4cf2-9f18-cbd5efa4f1bd/Untitled.png)

### 타임리프 템플릿 등록

- home.html

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/0daa8e42-eb6a-4ff4-aeed-b8f51074b364/Untitled.png)

```java
<head th:replace="fragments/header :: header">
```

: “fragments/header”로 header를 대체하겠다는 의미

- “fragments/header”를 생성하지 않은 채로 localhost:8080에 접속

→ 에러

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/05fe79fa-f63a-4dbf-9a8d-94d0c42a707e/Untitled.png)

→ [log.info](http://log.info/)(”home controller”) 는 똑바로 찍힌 것을 볼 수 있음

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/314ffd61-9187-4022-b0fb-ac78e4564e3a/Untitled.png)

- fragments/header.html

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/28912586-f7db-49f2-9e61-bcc93073dc0f/Untitled.png)

- fragments/bodyHeader.html

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/82fbd1de-ed40-4642-94c0-7ae96f6be01c/Untitled.png)

- fragments/footer.html

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/bf1022fc-f52b-4eed-9b1f-57d61d7f062e/Untitled.png)

### 결과 화면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/3e5ebcc9-0952-4860-b31c-f2271cbff3c8/Untitled.png)

- layout
    
    include 스타일, 계층형 레이아웃 스타일 존재
    
    현재 위의 코드는 include 스타일로 작성
    
    중복을 없애려면 계층형 레이아웃으로 작성
    https://www.thymeleaf.org/doc/articles/layouts.html
    

### view 리소스 등록

- getbootstrap

다운받은 js, css 파일을 resources/static에 모두 복사, 붙여넣기

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/860d2bb6-42ce-4e3f-a728-4f2dcc72b342/Untitled.png)

→ 복붙만 하고 새로고침 하면 결과화면이 아래와 같이 바뀜

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/d89f6391-bd26-4715-a3a2-448a887f623a/Untitled.png)

- jumbotron-narrow.css 파일을 추가하면 아래와 같이 바뀜

```css
/* Space out content a bit */
body {
 padding-top: 20px;
 padding-bottom: 20px;
}
/* Everything but the jumbotron gets side spacing for mobile first views */
.header,
.marketing,
.footer {
 padding-left: 15px;
 padding-right: 15px;
}
/* Custom page header */
.header {
 border-bottom: 1px solid #e5e5e5;
}
/* Make the masthead heading the same height as the navigation */
.header h3 {
 margin-top: 0;
 margin-bottom: 0;
 line-height: 40px;
 padding-bottom: 19px;
}
/* Custom page footer */
.footer {
 padding-top: 19px;
 color: #777;
 border-top: 1px solid #e5e5e5;
}
/* Customize container */
@media (min-width: 768px) {
 .container {
 max-width: 730px;
 }
}
.container-narrow > hr {
 margin: 30px 0;
}
/* Main marketing message and sign up button */
.jumbotron {
 text-align: center;
 border-bottom: 1px solid #e5e5e5;
}
.jumbotron .btn {
 font-size: 21px;
 padding: 14px 24px;
}
/* Supporting marketing content */
.marketing {
 margin: 40px 0;
}
.marketing p + h4 {
 margin-top: 28px;
}
/* Responsive: Portrait tablets and up */
@media screen and (min-width: 768px) {
 /* Remove the padding we set earlier */
 .header,
 .marketing,
 .footer {
 padding-left: 0;
 padding-right: 0;
 }
 /* Space out the masthead */
 .header {
 margin-bottom: 30px;
 }
 /* Remove the bottom border on the jumbotron for visual effect */
 .jumbotron {
 border-bottom: 0;
 }
}
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/637ff1b9-025d-449c-8eae-f619531c3234/Untitled.png)

## 회원 등록

웹에서 회원 가입을 누르면 members/new로 이동됨

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/7db70925-ec77-4542-9dcd-899a961df071/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/efbde612-06b3-4fba-be9c-d97b277848a7/Untitled.png)

- Controller/MemberForm (회원 등록 폼 객체 → 화면 계층과 서비스 계층 분리)
    
    회원 가입을 누르면 회원을 등록하는 form이 뜨도록 하기 위함
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/2287f53b-4aa7-43ba-b72e-f84218e8e25a/Untitled.png)
    
    - @NotEmpty(message = “회원 이름은 필수입니다.”)
        
        이름은 필수로 있어야 함
        
- Controller/MemberController (회원 등록 컨트롤러)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/d1ee3725-3e02-4f38-aa01-110e2eba65e3/Untitled.png)
    
    - return “members/createMemberForm 을 해주고 있으므로 createMemberForm html 생성

- templates/members/createMemberForm.html (회원 등록 폼 화면)
    
    ```html
    <!DOCTYPE HTML>
    <html xmlns:th="http://www.thymeleaf.org">
    <head th:replace="fragments/header :: header" />
    <style>
     .fieldError {
     border-color: #bd2130;
     }
    </style>
    <body>
    <div class="container">
     <div th:replace="fragments/bodyHeader :: bodyHeader"/>
     <form role="form" action="/members/new" th:object="${memberForm}"  
    method="post"> // form 태그 시작
     <div class="form-group">
     <label th:for="name">이름</label>
     <input type="text" th:field="*{name}" class="form-control"
    placeholder="이름을 입력하세요"
     th:class="${#fields.hasErrors('name')}? 'form-control 
    fieldError' : 'form-control'">
     <p th:if="${#fields.hasErrors('name')}"
    th:errors="*{name}">Incorrect date</p>
     </div>
     <div class="form-group">
     <label th:for="city">도시</label>
     <input type="text" th:field="*{city}" class="form-control"
    placeholder="도시를 입력하세요">
     </div>
     <div class="form-group">
     <label th:for="street">거리</label>
     <input type="text" th:field="*{street}" class="form-control"
    placeholder="거리를 입력하세요">
     </div>
     <div class="form-group">
     <label th:for="zipcode">우편번호</label>
     <input type="text" th:field="*{zipcode}" class="form-control"
    placeholder="우편번호를 입력하세요">
     </div>
     <button type="submit" class="btn btn-primary">Submit</button>
     </form> // form 태그 끝
     <br/>
     <div th:replace="fragments/footer :: footer" />
    </div> <!-- /container -->
    </body>
    </html>
    ```
    

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/089c36d6-06e6-472b-8386-0cdbbf33e398/Untitled.png)

model을 이용해서 new MemberForm()을 넘겼기 때문에 폼 객체에 접근 가능

→ *{name} 등으로 사용

```html
<form role="form" action="/members/new" th:object="${memberForm}"  
method="post"> // form 태그 시작
 <div class="form-group">
 <label th:for="name">이름</label>
 <input type="text" th:field="*{name}" class="form-control"
placeholder="이름을 입력하세요"
 th:class="${#fields.hasErrors('name')}? 'form-control 
fieldError' : 'form-control'">
 <p th:if="${#fields.hasErrors('name')}"
th:errors="*{name}">Incorrect date</p>
 </div>
```

⇒ submit → members/new의 method가 post로 넘어감

### 결과 화면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/2c9ca48a-c736-474c-82ff-dd43e50491d7/Untitled.png)

- MemberController에 @PostMapping
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/6dc25d80-da31-4b07-b098-b86b501c6975/Untitled.png)
    
    - @Valid
        
        validation을 인식해서 MemberForm에 있는 @NotEmpty와 같은 어노테이션들을 사용 가능하게 해줌
        
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/38b29998-28f3-46fd-8c6a-576d9372c404/Untitled.png)
    
    - form에 넣은 City, Street, Zipcode를 get으로 가져와서 address 생성
    - Member를 생성해서 form의 name로 name set, 위에서 생성한 address로 setAddress
    - memberService.join으로 member 저장
    - return “redirect:/”로 첫번째 페이지로 돌아감(여러번 재로딩 되면 안좋기 때문)

### 결과 화면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/5f777b86-89cd-4b48-9540-705e1f545153/Untitled.png)

- submit 하면 첫페이지로 돌아옴
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/02ad8ba2-8c80-452d-ad7c-5b7f1ac7a192/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/fc8f9f60-c3c9-4ce5-979c-19a12eba4a2f/Untitled.png)
    
    - 데이터 베이스에 저장된 것을 확인 가능
- 실패한 케이스
    
    회원 이름 없이 submit 한 경우
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/e370ed57-99f4-4602-b5ca-751f80573fae/Untitled.png)
    
    NotEmpty error 발생 → message : 회원 이름은 필수입니다.
    
    → Whirelabel을 띄우지 않고 form에서 회원을 입력해야 한다고 보여주는 것이 좋음
    
    ⇒ BindingResult → 오류가 나더라도 그 내용을 담아서 아래 코드를 실행해줌
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/287ba2c6-0da6-4fb4-b4d7-761eb198e8bf/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/bf741771-256e-4297-a111-fe99d3a36494/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/c4196308-1026-4bce-8922-a9ac5e632e2b/Untitled.png)
    
    → p 태그가 메세지 출력
    
- Member 엔티티를 사용하지 않고 form 객체를 만들어서 사용하는 이유
    
    : 요구 사항이 정말 단순할 때는 member 엔티티를 직접 등록과 수정화면에서 사용해도 됨
    
    그러나 화면 요구사항이 복잡해지면 엔티티에 기능이 점점 추가되어 엔티티가 화면에 종속적으로 변하고 유지보수가 어려워진다.
    
    실무에서 엔티티 : 핵심 비즈니스 로직만, 화면을 위한 로직 X
    
    화면이나 API에 맞는 폼 객체나 DTO를 사용해서 화면이나 API 요구사항을 처리하고, 엔티티는 최대한 순수하게 유지해야 한다.
    

## 회원 목록 조회

회원 목록을 누르면 members로 이동

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/527067bb-76e2-4a14-a28f-806f4bb828cb/Untitled.png)

- @GetMapping(”/members”) (회원 목록 컨트롤러)
    
    Controller에 작성
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/ffae8ba9-1d35-402a-a2da-4233b896ca5b/Untitled.png)
    
    - findMembers로 모든 멤버 조회 → model로 담아서 화면에 넘김
    
    → 템플릿에 members/memberList.html 만들어야 함
    
- templates/members/memberList.html (회원 목록 뷰)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/0693c91f-3cce-43a4-adeb-9a9d58cfc82c/Untitled.png)

[[트러블 슈팅](https://www.notion.so/d94558e0f1694a02845b4edc121a2424?pvs=21)](https://www.notion.so/d94558e0f1694a02845b4edc121a2424?pvs=21)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/b1a11c86-b7e1-4255-912e-ae1d4e01cf81/Untitled.png)

## 상품 등록

- items.new로 이동

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/23322cf5-4d10-488d-bc85-aa6e00ad58a3/Untitled.png)

- [[BookForm.java](http://bookform.java/)](http://BookForm.java) (상품 등록 폼)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/338bbe67-f847-465c-9be3-334cf11a0bf5/Untitled.png)
    

- ItemController (상품 등록 컨트롤러)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/c1a4c226-8056-4adb-877d-f3738da0f255/Untitled.png)
    

- items/createItemForm.html (상품 등록 뷰)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/3cf73430-baf2-4bac-a5af-964fbc63a3cb/Untitled.png)

### 결과 화면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/cb4bf987-219d-44e1-af10-153db176bd82/Untitled.png)

## 상품 목록 조회

- ItemController
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/cbde173b-4605-4b42-bcb7-a46b00e7c158/Untitled.png)
    
    → itemList.html 만들어야 함
    

- itemList.html (상품 목록 뷰)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/48b2e212-411f-43a3-9674-603e687f48af/Untitled.png)
    

### 결과 화면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/ed73e4e0-a6eb-42d1-b449-722a83282d06/Untitled.png)

- 수정 버튼 → 상품 수정

## 상품 수정

- JPA에서 권장 : 변경 감지를 사용해서 수정

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/3ca7e2b3-0d20-4250-aa0a-aee1e84a5e88/Untitled.png)

- 수정 url : /items/1/edit
- ItemController - 상품 수정 폼
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/cfa1968e-16db-4b43-9ff5-3b033164feea/Untitled.png)
    
    - itemService.findOne(itemId)로 수정할 상품 조회
    - 조회 결과를 model에 담아서 updateForm으로 전달
- items/updateItemForm.html (상품 수정 폼 화면)
    
    ```html
    <!DOCTYPE HTML>
    <html xmlns:th="http://www.thymeleaf.org">
    <head th:replace="fragments/header :: header" />
    <body>
    <div class="container">
     <div th:replace="fragments/bodyHeader :: bodyHeader"/>
     <form th:object="${form}" method="post">
     <!-- id -->
     <input type="hidden" th:field="*{id}" />
     <div class="form-group">
     <label th:for="name">상품명</label>
     <input type="text" th:field="*{name}" class="form-control"
    placeholder="이름을 입력하세요" />
     </div>
     <div class="form-group">
     <label th:for="price">가격</label>
     <input type="number" th:field="*{price}" class="form-control"
    placeholder="가격을 입력하세요" />
     </div>
     <div class="form-group">
     <label th:for="stockQuantity">수량</label>
     <input type="number" th:field="*{stockQuantity}" class="formcontrol" placeholder="수량을 입력하세요" />
     </div>
     <div class="form-group">
     <label th:for="author">저자</label>
     <input type="text" th:field="*{author}" class="form-control" 
    placeholder="저자를 입력하세요" />
     </div>
     <div class="form-group">
     <label th:for="isbn">ISBN</label>
     <input type="text" th:field="*{isbn}" class="form-control" 
    placeholder="ISBN을 입력하세요" />
     </div>
     <button type="submit" class="btn btn-primary">Submit</button>
     </form>
     <div th:replace="fragments/footer :: footer" />
    </div> <!-- /container -->
    </body>
    </html
    ```
    

### 결과 화면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/0afb2ca3-a9a8-4871-adc0-c4188ac51579/Untitled.png)

→ post mapping을 안했기 때문에 submit 하면 에러

- ItemController
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/9d0644ab-6cc2-4dad-8183-e9bf8e76e708/Untitled.png)
    

### 결과 화면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/f8291d94-ebf2-4ae2-98e0-8cb316b7cd05/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/87491401-7990-47ce-8490-f7fd62700c4a/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/ebb949e4-dd53-4df0-aac7-e2d1a674c0d5/Untitled.png)

>>

itemService.saveItem(book);을 하면 book 엔티티가 넘어감

넘어가서 save로 들어가면 현재 id가 null이 아니기 때문에 merge 됨

⇒ 다음 시간에 설명(실무에서 merge 사용할 일 없음)