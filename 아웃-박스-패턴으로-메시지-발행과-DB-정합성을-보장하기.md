## 어떤 문제가 발생했나요?

 잉듀 백엔드에서 영어 교육 컨텐츠를 만들 때 아래의 순서대로 진행돼요.

1. **영어 교육 컨텐츠(파트)를 저장하기 위해 DB에 비어있는 엔티티를 먼저 만든다.**
2. **LLM API 호출을 위한 SQS 메시지를 발행한다.** 
3. **백엔드 서버는 SQS 메시지를 수신하고 LLM API를 실행하여 비어있는 파트 엔티티의 내용물을 채운다.**

 하지만, 서비스 운영 도중 그라파나 모니터링 환경에서 이상한 점이 있었어요. 기존에 모니터링 범주(legend)를 정의해놓은 것과 다르게 listen이 2개가 생기는 등 예상하지 못한 메트릭이 수집되어 그라파나에 그리고 있었어요.

<img width="679" height="337" alt="image" src="https://github.com/user-attachments/assets/b9378823-3ffb-4d0e-8ace-b6ca9646bb9e" />


<br>
<br>

즉시 로키가 수집한 백엔드 로그를 보면서 원인을 분석해봤어요. 아래는 로그의 일부분과 해석에 대해 적어봤어요.

<img width="989" height="534" alt="image" src="https://github.com/user-attachments/assets/327f4dc9-6d8f-42c8-8488-9a1ff0a158e5" />

위에서 언급한 세가지 순서를 지켜야지 영어 교육 컨텐츠가 만들어져요. 하지만, 문제의 시점에선 순서가 완전히 섞여 아래처럼 호출하고 있었어요.

1. **LLM API 호출을 위한 SQS 메시지를 발행한다.** 
2. **백엔드 서버는 SQS 메시지를 수신하고 LLM API를 실행하여 비어있는 파트 엔티티의 내용물을 채운다.**
3. **영어 교육 컨텐츠(파트)를 저장하기 위해 DB에 비어있는 엔티티를 먼저 만든다.**

 서버는 2번을 처리하는 과정에서 DB에 파트 엔티티가 없기 때문에 예외를 반환했고 정상종료가 아닌 `NotFoundExcpetion` 이 포함된 메트릭을 수집했어요. 그라파나에서 이전과 다른 UI를 보게 된 것은 예상하지 못한 새로운 메트릭 수집 때문이였어요.  

백엔드 서버에서 ‘영어 교육 컨텐츠(파트)를 저장하기 위해 DB에 비어있는 엔티티를 먼저 만든다.’는 가장 먼저 실행되어야 해요. 하지만, 의도대로 실행되지 않았던 것은 JPA Cascade를 사용해 DB 엔티티를 삽입하고 있었기 때문에 트랜잭션 커밋시점에 SQL 쿼리를 실행해요. 그래서, 같은 메서드 내부에있는 SQS 메시지 발행 로직이 먼저 실행되었어요.

> JPA에 의해 지금까지 의도한 순서대로 로직이 실행되고 있지 않았어요. 하지만, 이 문제가 대부분의 경우 발생하지 않았던 것은 스프링부트 서버에서 SQS 폴링 시간을 10초로 잡았기 때문에 폴링 주기를 기다리는 시간동안 DB 엔티티가 만들어져있어서 대부분의 상황에서 문제가 없었어요.
> 


<br>
<br>

## 문제의 서비스 코드

```
// DB 엔티티 삽입과 SQS 메시지 발행 코드
public void publishPart(Long userId, Long engduId, PartType partType) {
    Engdu engdu = engduQueryService.findExistingEngdu(engduId);
    engdu.validateOwner(userId);

    Part lockedPart = partQueryService.findWithLock(engduId, partType)
            .orElseGet(() -> Part.of(partType, engdu));

    if (lockedPart.isPublishable()) {
        EngduSqsMessage message = EngduSqsMessage.of(
            engdu.getId(),
            userId,
            partType);

				// DB 트랜잭션과 상관없이 무조건 메시지를 발행한다.
        engduMessagePublisher.publish(message);
    }
}
```

현재 구조는 **메시지 발행과 DB 엔티티 저장을 하나의 트랜잭션처럼 보장하기 어렵다**는 점이 있어요. 두 작업은 **서로 다른 시스템**(DB와 메시지 큐)에서 수행되기 때문에, 하나가 성공했다고 해서 다른 하나의 성공까지 함께 보장되지는 않기 때문이에요.

사실 앞서 다룬 문제는 예외 상황 발생시 SQS 메시지를 완전히 소비한 것이 아니기 때문에 다시 메시지를 소비할 수 있을 때 까지 일정시간(sqs visible time) 기다리면 재시도 로직에 의해 해결할 수 있어요. 

하지만, 사용자는 서비스 사용을 위해 visible time 만큼 더 기다려야 했어요. SQS 소비 워커는 LLM API를 실행해야하기 때문에 visible time을 장시간인 90초로 사용하고 있어요. 그래서, 실제 서비스 사용자는 LLM 생성물을 보기까지 90초를 추가적으로 기다려야 해서 UX에 치명적이였어요. 

> 실제 150초를 기다리신 사용자가 있었지만 저희 서비스를 다시 사용해주시진 않았어요 😭
> 

그리고, DB 트랜잭션이 **롤백될 수 있지만 메시지는 항상 발행**되는 문제점도 존재했어요. 일반적으로 메시지가 발행되었다는 것은 서비스 코드가 정상적으로 실행되었고 다음 작업을 진행할 준비가 되었음을 의미하지만 현재 구조에서는 메시지를 신뢰하기 어려운 문제가 있어요.


<br>
<br>

# 트랜잭셔널 아웃박스 패턴 도입하기

이전의 문제를 정리하면 DB 트랜잭션이 롤백되더라도 메시지는 이미 발행될 수 있고, 반대로 메시지가 먼저 처리되어도 DB에는 아직 데이터가 없는 상황이 발생할 수 있어요. 이 문제를 해결하기 위해 **트랜잭셔널 아웃박스 패턴**을 도입하기로 했어요.

### 트랜잭셔널 아웃박스 패턴이란 ?

트랜잭셔널 아웃박스 패턴은 **DB 변경과 메시지 발행을 하나의 트랜잭션처럼 보장**하기 위한 패턴이에요. 아웃박스 패턴은 메시지를 실제 발행하는 대신 아웃박스 엔티티에 값을 저장해요. 이후에 별도의 로직(폴링, CDC)으로 아웃박스 엔티티에 저장된 메시지를 실제로 발행하는 패턴이에요.

서로 다른 시스템을 동시에 사용함으로 발생한 신뢰성 문제를 먼저 DB에 메시지 발행 사실을 기록하고 별도 로직으로 발행해 트랜잭션을 보장할 수 있어요.


<br>

### 트랜잭셔널 아웃박스 패턴의 구현 방법

트랜잭셔널 아웃박스 패턴은 아래의 두 가지 방식으로 구현할 수 있어요.

1. **CDC (Change Data Capture) 기반**
2. **Polling Publisher 기반**

두 방식은 메시지를 발행하는 방법에 대해 차이가 존재해요.


<br>

### CDC(Change Data Capture)

CDC는 DB의 binlog (변경 로그)를 기반으로 데이터 변경 사항을 감지하고, 이를 메시지로 발행하는 방식이에요.

MySQL에서는 트랜잭션이 커밋될 때 binlog가 생성되는데 CDC 도구로 이 로그를 읽어 변경 사항을 감지하고, 메시지를 거의 **실시간**으로 발행할 수 있어요.


<br>

### Polling Publisher

Polling Publisher는 주기적으로 발행되지 않은 메시지가 있는지 아웃박스 테이블을 조회하고 메시지를 발행하는 배치 작업을 만드는 방식이에요.

가장 단순하고 직관적인 방법이지만 단점으로는 **지연(latency)**이 있어요. 주기적으로 데이터를 조회하기 때문에 CDC에 비해 실시간성은 떨어져요. 또한, 주기적인 데이터 조회로 추가적인 DB 부하가 발생해 **Polling 비용**이 들어요. 


<br>

### 아웃박스 패턴 사용 방법 선택

잉듀에선 아웃박스 패턴 구현에 CDC 대신 Polling 방식을 사용하기로 했어요.

CDC 는 MySQL binlog 관리를 위해 **[[Debezium](https://debezium.io/)](https://debezium.io/) 도구**를 주로 이용해요. 잉듀 개발팀은 CDC 도구를 사용해본 적이 없기 때문에 CDC 도구 학습, 운영, DB 스키마 관리에 따른 비용이 높다고 생각했어요. 

또한, 잉듀 서비스의 서버 자원, 현재 트래픽을 고려했을 때도 폴링 작업이 큰 부담이 되지 않을 거라 생각했어요.


<br>

### 아웃박스 테이블 설계

아웃박스 테이블은 이렇게 설계했어요

```java
message_id   : BIGINT
status       : VARCHAR (NEW, PUBLISHED)
payload      : JSON
published_at : DATETIME
created_at   : DATETIME
```

`status` 필드에 SQS 메시지 발행 실패했을 때를 고려해 FAILED 상태도 추가할지 생각했어요. 하지만,운영하면서 한 번도 메시지 발행에 실패해본 경험이 없었고 FAILED 상태의 재시도 로직 작성등 부가적인 작업이 많다고 생각했어요. 우선,  두가지 상태로 관리하는 가장 간단한 방법으로 구현해보고 문제점, 한계가 존재한다면 상태 필드를 추가하기로 결정했어요. 만약, 메시지 발행에 실패해도 기존 NEW 상태를 유지하기 때문에 다음 스케쥴러 작업에서 성공할 것이라 생각해 문제되지 않는다고 판단했어요.

`payload` 필드는 메시지 형식이 다양할 것을 고려해 자바 객체를 JSON 타입으로 바로 직렬화해서 사용할 수 있도록 했어요.

`published_at`, `created_at` 필드로 엔티티 생성시간, 발행시간을 확인할 수 있도록 설계했어요.


<br>

### 아웃박스 테이블 설계를 자바 코드로 옮기기

자바코드로는 아웃박스 테이블을 이렇게 표현했어요.

```tsx
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@EntityListeners(AuditingEntityListener.class)
public class Message {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "message_id")
    private Long id;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    private MessageStatus status;

    @Enumerated(EnumType.STRING)
    @Column(name = "type", nullable = false)
    private MessageType type;

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(columnDefinition = "JSON", nullable = false)
    private JsonNode payload;

    @CreatedDate
    private LocalDateTime createdAt;

    private LocalDateTime publishedAt;
}
```


<br>

### 아웃박스 패턴 사용 전후의 서비스 로직 차이

**AS IS**

```java
public void publishPart(Long userId, Long engduId, PartType partType) {
    Engdu engdu = engduQueryService.findExistingEngdu(engduId);
    engdu.validateOwner(userId);

    Part lockedPart = partQueryService.findWithLock(engduId, partType)
            .orElseGet(() -> Part.of(partType, engdu));

    if (lockedPart.isPublishable()) {
        EngduSqsMessage message = EngduSqsMessage.of(
            engdu.getId(),
            userId,
            partType);

        engduMessagePublisher.publish(message);
    }
}
```

**TO BE**

```java
public void publishPart(Long userId, Long engduId, PartType partType) {
    Engdu engdu = engduQueryService.findExistingEngdu(engduId);
    engdu.validateOwner(userId);

    Part lockedPart = partQueryService.findWithLock(engduId, partType)
            .orElseGet(() -> Part.of(partType, engdu));

    if (lockedPart.isPublishable()) {
        GenerateEngduPartMessage event = GenerateEngduPartMessage.of(
                engdu.getId(),
                userId,
                partType);

        createMessageService.save(MessageType.GENERATE_ENGDU_PART, event);
    }
}
```

createMessageService의 메시지 저장 로직은 아래처럼 구현되어 있어요.

```java
// 아웃박스 메시지를 생성하고 DB에 저장합니다.
public void save(MessageType type, Object event) {
    Message message = Message.of(type, objectMapper.convertValue(event, JsonNode.class));
    messageRepository.save(message);
}
```


<br>

### 아웃박스 패턴, 메시지 큐 사용에 따른 멱등성 보장

아웃박스 패턴, 메시지를 사용하는 로직에는 멱등성에 주의해야해요. 메시지 큐는 `at least once` 최소 한 번 소비하는 것을 보장하지만 한 번만 소비하는 것에 대해서는 보장하지 않기 때문이에요. 즉, 동일한 메시지를 중복 소비할 수 있어요.

잉듀는 두 가지 상황에서 메시지를 중복 소비할 수 있어요.

1. 메시지를 소비했으나 서비스 로직에서 예외가 생긴경우 SQS에 ACK를 보내지않아 정상적인 소비가 이루어지지 않는다. 이 경우 SQS에 미리 설정해놓은 visible time 뒤에 백엔드에서 중복된 메시지를 소비할 수 있다.
2. 아웃박스 엔티티를 조회하고 SQS 메시지를 발행하는 스케쥴러 로직에서 SQS 메시지는 발행했지만, 상태 변경중 예외가 발생해 아웃박스 엔티티의 상태는 여전히 NEW 일 수 있다.

아웃박스 패턴을 구현하며 멱등성을 보장하기 위해 멱등키와 같이 추가적인 구현은 하지 않았어요. 

 왜냐하면 이미 메시지 소비 로직에서 Part 엔티티에 대해 상태 머신이 구현되어 있기 때문에 다른 워커가 작업을 이미 진행하거나 완료함을 CREATING, DONE 상태로 알 수 있어요. 메시지 소비한 뒤 다른 워커가 처리중, 완료한 작업이라면 부가 작업없이 메서드를 종료하도록 만들어 멱등성을 보장했어요.


<br>

### 마치며

트랜잭셔널 아웃박스 패턴을 간단하게 구현하면서 느낀점은 패턴 자체가 재밌다고 생각했어요. 서로 다른 두 시스템을 동시에 사용하기 때문에 발생한 일관성 문제를 해결하기위해 하 나의 시스템(DB)에 두 과정을 모두 기록하고 이후에 다른 프로세스가 실제로 발행할 것을 기대하는 점이 재밌었어요.

처음에는 구현이 간단하다고 생각했어요. 메시지를 DB에 저장하는 과정까지는 간단했지만 이후에 어떤 방법으로메시지를 발행할건지? 이때 실패하면 어떻게 재시도 할 것인지? 배치는 어떻게 할 것인지 ? 멱등 처리는 어떻게 할 지 등등 생각할 부분들이 많았어요.

이후 개선사항으로는 메시지 발행 배치에 대해서 개선해보려고 해요. 잉듀 서비스는 트래픽이 많지 않아서 메시지 발행에 대해 크게 신경쓰지 않고 구현했어요. 하지만,트래픽이 많다면 메시지 발행 배치 전략을 잘세우는게 중요하다고 판단했고, 공부하고 배울 포인트들이 많다고 생각하고 있어요.

### 참고자료
## 📚 References

- [AWS Prescriptive Guidance - Transactional Outbox 패턴의 개념과 아키텍처를 공식적으로 설명한 문서 ](https://docs.aws.amazon.com/ko_kr/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

- [RIDI Engineering Blog - 실제 서비스에서 Outbox 패턴을 적용한 설계 및 운영 사례  ](https://ridicorp.com/story/transactional-outbox-pattern-ridi/)

- [29CM Engineering Blog - 실제 서비스에서 Outbox 패턴을 적용한 설계 및 운영 사례  ](https://medium.com/@greg.shiny82/%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%94%EB%84%90-%EC%95%84%EC%9B%83%EB%B0%95%EC%8A%A4-%ED%8C%A8%ED%84%B4%EC%9D%98-%EC%8B%A4%EC%A0%9C-%EA%B5%AC%ED%98%84-%EC%82%AC%EB%A1%80-29cm-0f822fc23edb)