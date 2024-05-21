## 6주차 과제 
### DTO에 @Setter 여부?
- 엔티티의 변화를 주는게 아니라 DTO로 데이터를 옮겨주는 것이기 때문에 DTO에 Setter를 열어둬도 될 것 같음
- 보통 DTO에 setter를 여는건 성능 최적화 때문에 여는 경우가 많음
- 이번 과제에서는 DTO에 setter 안열고 생성자 만들어주면 됨
- Member에서 생성자 위에 @Builder 해주면 Member 엔티티에 @NoArgsConstructor만 써줘도 과제2 해결됨
- @Builder를 생성자에 작성하면 id 같은 pk 값을 protect 할 수 있음
- 엔티티 자체에 필드가 많으면 엔티티에 @Builder를 거는게 좋음

-  public String create(@Valid MemberForm form, BindingResult result) 에서 간단하게 받아올 때는 생략해도 되지만 사진 같은걸 받아올 때는 public String create(@Valid @ModelAttribute MemberForm form, BindingResult result) 필요
- json <-> 자바 객체 형식 변환

- 사실 form이랑 dto는 거의 똑같음 
- 나중에 커지면 서버 계층 간에서도 dto를 사용 가능해짐
 
