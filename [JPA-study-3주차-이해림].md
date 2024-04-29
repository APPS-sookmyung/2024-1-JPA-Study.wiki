SECTION 2 개발

다대다 매핑해서 카테고리를 만들고 카테고리-카테고리아이템-아이템 구조만들기

@JoinTable<name = "category_item">
실무에선 다대다를 다대일 일대다로 풀어내야 하기에 중간테이블(category_item)이 매핑해줘야 해서 이렇게 조인을 함.

@ManyToMany
    @JoinTable(name = "category_item",
        joinColumns = @JoinColumn(name = "category_id"),
            inverseJoinColumns = @JoinColumn(name = "item_id"))
위 코드는 다대다를 중간테이블 카테고리아이템으로 풀어내고 있다.

Q. 카테고리 계층 구조로 쭉 내려가는 것을 어떻게 표현하지? 또한 부모, 자식은 어떻게 하지?
A.  
    @ManyToMany
    @JoinColumn(name = "parent_id")
    private Category parent;

    @OneToMany(mappedBy = "parent") (자식은 여러 개를 가질 수 있기에 일대다)
    private List<Category> child = new ArrayList<>();

최종적으로 h2로 테이블 잘 설정되었는지 확인!

참고, 이론적으로 Getter, Setter 모두 제공하지 않고 꼭 필용한 별도의 메서드를 제공하는 게 가장 이상적임. 하지만, 실무에서 엔티티의 데이터는 조회할 일이 너무 많으므로 Getter의 경우 모두 열어두는 것이 편리함.
Getter는 아무리 호출해도 호출하는 것만으로 어떤 일이 발생하지 않지만 Setter는 호출하면 데이터가 변함. 변한 데이터를 조회하기 위해선 여기저기 막 열어보고 확인해야 하는 번거로움과 변경포인트가 너무 많아 추적하기 점점 힘들어지므로 Setter 여는 것은 비추천함.

실용적인 관점은 Getter 열고 Setter 닫고

Q. name을 왜 테이블명_id로 했는지
A. 조인할때도 그냥 id보단 테이블명이 보이는 id여야 더 쉽기에 (또한, 테이블은 타입이 없기에) 

실무에선 다대다 절대 쓰지말자!

주소값 타입 보충설명
값타입을 지금 Getter만 만들었는데 그 이유는 값타입은 변경이 되면 안됨. 값타입의 좋은 설계는 생성할때만 값이 딱 나오고 그 뒤는 변하지 않는 것이 가장 좋은 설계임. JPA기본 스펙이 생성할때 리프렉션 또는 프록시를 써야할때가 많음. 그게 안되면 즉, 기본 생성자가 없으면  못하기에 기본 생성자를 만들어야함. 더불어, 상속을 함부로 할 수 있는 것도 아니기에 protected 까지는 허용.

생성된것은 그대로 쓰는 것이 아님. 다듬고 정제해야함.

엔티티 설계 주의점
Setter를 사용하지 말자
Setter는 모두 열려있기에 변경포인트가 너무 많다

모든 연관관계는 지연로딩으로 설정해야 함
즉시로딩: 멤버를 줘야할때 연관된 오더를 한번에 다 주는 것 
이것은 예측이 어려움. 최악의 경우 하나 가져가면 모든 연관된 디비를 다 끌고 와버. 뭐 하나 잘못 건들면 그거와 관련된 모든 데이터를 다 끌고 오기에 절대로 즉시로딩은 쓰지말자.
실무에선 모든 연관관계는 지연로딩으로 꼭 설정하자!
오더를 조회하는데 멤버를 fetch = FetchType.EAGER이면 쿼리한번에 멤버를 조인해서 한번에 같이 가짐. 
JPQL select o From order o; -> SQL select * from order  그대로 SQL로 번역이 되어서 문제.

일대일 기본 패치 fetch LAZY
다대일 기본 패치 fetch default EAGER 이기에 LAZY로 변경 필요

컬렉션을 바꾸지 말자 원하는 매커니즘대로 안될 수 있음. 필드에서 바로 초기화가 가장 좋음!

cascade 추가설명
order 저장하면 orderitem은 별개로 저장해야 하는데 cascade를 두면 persist를 굳이 적지 않아도 됨.
모든 엔티티는 persist를 각각해줘야하는데 cascade는 예외.

//==연관관계 메서드==//
    public void setMember(Member member) {
        this.member = member;
        member.getOrders().add(this);
    }
    public static void main(String[] args) {
        Member member = new Member();
        Order order = new Order();

        order.setMember(member);
    }

    public void addOrderItem(OrderItem orderItem) {
        orderItem.add(orderItem);
        orderItem.setOrder(this);
    }

    public void setDelivery(Delivery delivery) {
        this.delivery = delivery;
        delivery.setOrder(this);

public void addChildCategory(Category child) {
        this.child.add(child);
        child.setParent(this); 부모 자식 관계일 땐

SECTION 3

애플리케이션 아키텍처

계층형 구조 사용
controller, web  웹 계층
service 비지니스 로직, 트렌잭션 처리
repository JPA를 직접 사용하는 계층, 엔티티 매니저 사용
domain 엔티티가 모여 있는 계층, 모든 계층에서 사용

패키지 구조
jpabook.jpashop
domain
exception
repository
service
web