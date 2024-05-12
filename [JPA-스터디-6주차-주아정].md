## ✨ 홈 화면 레이아웃
### slf4j
: 로그를 찍도록 도와주는 프레임워크이다.

```java
Logger log = LoggerFactory.getLogger(getClass());
```

롬복을 사용하면 이 코드를 @Slf4j 하나로 간단하게 줄일 수 있다.

#### 프린트가 아닌 로그를 사용하는 이유
- 출력 형식을 지정할 수 있음
- 로그 레벨에 따라 남기고 싶은 로그를 별도로 지정할 수 있음
- 콘솔뿐만 아니라 파일이나, 네트워크 등 로그를 별도에 위치에 남길 수 있다.
- log 성능이 System.out 보다도 좋다고 한다.

### th.field
- id와 name이 관례상 같은 경우가 많은데, th.field 타임리프 문법을 사용하면 id와 name을 맞춰준다

ex)
``` html
th:field="*{city}"
```

### BindingResult
: 원래 오류가 있으면 설정해놓은 error 페이지나 기본 페이지 (White Error Page)로 넘어가게 되어 있다. 그러나 `BindingResult` 를 사용하게 되면 오류가 담긴 채 계속 실행된다.

```java
// 에러 처리용
if (result.hasErrors()) {
    return "members/createMemberForm";
}
```

타임리프와 함께 쓰게 되면 입력 화면으로 다시 돌아가며 "회원 이름은 필수 입니다" 같은 문구나 경고가 뜨게 만들 수도 있다.
<br /> -> @Valid message를 걸어두었다면 그 메시지가 출력된다.
- th:class="${#fields.hasErrors('name')}? <css 파일> : <css>

- Member 대신 MemberForm를 넣은 이유는 필요 없는 필드들이 많을 수 있기 때문에 필요한 정보만을 담아내 따로 저장한다.

참고로, th.each 문법으로 내용을 html 코드로 뿌릴 수 있다.

- 엔티티에 화면 관련 로직은 최대한 배제해야 한다.