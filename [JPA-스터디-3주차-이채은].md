
**실무 개발 유의사항**

- setter 대신에 변경 메서드를 추가로 만들어서 서비스를 개발해야함
- ManyToMany 관계 사용을 최대한 지양 → 만약 불가피하게 사용해야한다면 중간 table을 생성해서 만든다
    1. JoinTable annotation 
    2. 중간 entity 를 따로 생성한다.
- 값 타입 (ex. address) entity의 경우, 수정이 불가한게 일반적 ⇒ Setter annotation 제거후 객체가 처음 생성될 때 한번만 create 되는걸로 코드 작성
    
    ⇒ @Embedded 를 사용할때는 생성자를 public 이나 protected 를 사용해서 작성 
    

[[[JPA] @JoinColumn 파헤치기 (feat. JPA 연관관계별 사용)](https://ksh-coding.tistory.com/105)](https://ksh-coding.tistory.com/105)