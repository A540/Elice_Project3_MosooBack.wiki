# 1. 문제 상황 파악

- 프론트에서 무한 스크롤 기능을 추가함에 따라 백엔드에서 채팅 조회 시 페이지네이션을 적용함
- 약 1000~2000개의 채팅 추가 후 확인 시 조금씩 느려짐을 확인함

- 데이터가 많아지면 느려지는 문제를 확인해보기 위해 아래의 과정대로 1,000,000개의  데이터를 삽입하고 테스트를 진행함
    1. 채팅 메시지 테이블에 1,000,000개의 샘플 데이터를 삽입
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/8d7db43b-82cc-4c9f-a3aa-349622eaf0af/image.png)
    
    1. 가장 마지막 20개의 채팅 조회
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/4429140c-25dd-4075-9550-076dd6e2babb/image.png)
    
    ⇒ 백만개의 데이터 (생성일 기준 내림차순) 중 가장 마지막에 해당하는 20개를 조회할 때 2.08초가 소요됨
    
    1. 그렇다면 데이터가 1억, 10억개 … 등 더 많이 존재한다면 기하급수적으로 조회 시간이 늘어날 것이라고 판단

---

# 2. 문제 원인 파악

## 2-1. 기존의 페이지네이션 기법

- offset을 사용함
- JPA가 생성하는 쿼리 예시

```java
// JpaRepository 내의 메서드
Page<ChatMessage> findChatMessagesByChatRoomId(Pageable pageable, Long chatRoomId);
```

```sql
-- Jpa가 자동으로 생성해주는 쿼리
SELECT * FROM chat_message
WHERE chat_room_id = ?
ORDER BY created_at DESC
LIMIT 20 OFFSET ?
```

- offset을 사용하는 페이지네이션에 대한 분석

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/a4e06fed-90c8-49f4-8319-33aa4c228933/image.png)

(full-scan 방식)

1. 처음 ~ offset에 해당하는 행까지 데이터를 읽음
2. 그 이후 limit 만큼 행을 읽음
3. 1번에서 읽은 데이터는 필요없으므로 삭제

<aside>
📌

문제점 1

---

만약 첫페이지, 즉 첫 행부터 limit만큼 조회한다면 삭제하는 행 (쓸데없이 조회하는 행)이 없기 때문에 성능에는 차이가 없음 ⇒ 반대로 가장 마지막에 있는 페이지의 데이터를 읽게된다면 그 전까지의 많은 데이터는 쓸데없이 조회와 삭제의 작업을 거치게 됨

⇒ 따라서 데이터의 양이 많을수록 성능 저하는 심해질 것!

</aside>

<aside>
📌

문제점 2

---

만약 새로운 행이 삽입되고 (지금 기준) 다음 페이지를 조회하는 경우에는 중복되는 데이터가 발생할 수 있음!

![예시 그림 (여기서는 10번행이 중복됨)](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/b5dc2809-be2f-4c90-94b8-8c9693bf3e4e/image.png)

예시 그림 (여기서는 10번행이 중복됨)

 

</aside>

---

# 3. 해결 방법 및 결과 검증

## 3-1. no-offset 구조 페이지네이션 (커서 기반 페이지네이션)

- 기존 방식 (offset 사용) 과는 달리 offset을 사용하지 않는 방식
    - 즉, 페이지 번호가 존재하지 않음
- 조회 시작 부분을 인덱스를 기준으로 바로 판단해서 매번 첫 페이지만 읽도록 하는 방식
    - (Jpa는 @Id에 해당하는 컬럼 (pk) 를 인덱스로 자동 설정해 줌)

![no-offset 페이지네이션 동작 방식](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/0cbdcbd0-9608-48a1-8759-f9ae91016383/image.png)

no-offset 페이지네이션 동작 방식

- 예시 sql

```sql
-- 위의 예시 쿼리
SELECT * FROM chat_message
WHERE chat_room_id = ?
ORDER BY created_at DESC
LIMIT 20 OFFSET ?
```

```sql
-- no-offset 방식으로 변경한 예시 쿼리
SELECT * FROM chat_message
WHERE chat_room_id = ? 
			AND  chat_message_id < ?
ORDER BY created_at DESC
LIMIT 20;

```

- 여기서 chat_message_id는 이전 조회 결과에서가장 마지막 채팅의 id를 의미

⇒ 이전 조회 결과의 마지막 채팅을 기준으로 다음 데이터를 조회하기 때문에 매번 이전 데이터를 건너뛸 수 있음

⇒ 따라서 가장 마지막 페이지를 읽는다고 해도 매번 첫 페이지를 읽는 성능과 동일!

## 3-2. sql을 통한 성능 비교

- 테이블에 삽입한 데이터 양은 1,000,000 건
- 쿼리는 위의 예시와 다소 다를 수 있음

1. 기존 방식 (첫 페이지 조회) : 60ms 소요

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/86852757-e01b-4fff-8414-0686123a4e9e/image.png)

1. 기존 방식 (마지막 페이지 조회) : 1s 54ms 소요

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/6f70c1f5-dfe5-429a-96d2-5129d56b4bbc/image.png)

⇒ 기존 방식에서는 페이지가 뒤로 갈 수록 소요 시간이 많이 차이남을 확인 가능함

1. no-offset 방식 (첫 페이지 조회) : 39ms 소요

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/1bdbcb98-d1a1-436c-bdc1-0cfafca93dc6/image.png)

1. no-offset 방식 (마지막 페이지 조회) : 40ms 소요

![데이터 소실로 인해 chat_message_id < 99 로 적은 것 (위의 마지막 페이지 조회와 조회 결과는 동일)](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/da980efb-04d9-49d4-b52f-6dd384246fb9/image.png)

데이터 소실로 인해 chat_message_id < 99 로 적은 것 (위의 마지막 페이지 조회와 조회 결과는 동일)

⇒ no-offset 방식에서는 첫 페이지든 마지막 페이지든 동일한 조회 성능임을 확인 가능함

<aside>
👉🏼

결과 확인

---

마지막 페이지 조회 기준으로 기존 방식 대비 no-offset 방식으로 약 96.2% 성능 개선 가능!

$$
\text{기존방식의 측정시간: }1054 \text{ ms}\\\text{개선방식의 측정시간: }40 \text{ ms}\\\text{개선 시간: }1054 \text{ ms} - 40 \text{ ms} = 1014 \text{ ms}\\\text{개선 비율} = \left( \frac{\text{개선된 시간}}{\text{기존 시간}} \right) \times 100 = \left( \frac{1014 \text{ ms}}{1054 \text{ ms}} \right) \times 100 \\= 96.2\%

$$

</aside>

## 3-3. 코드 구현

<aside>
📌

QueryDSL

---

- Java 기반의 SQL 쿼리 생성 라이브러리
    - java 코드에서 SQL 쿼리를 작성할 수 있음!
</aside>

### 3-3-1. QueryDSL 의존성 추가

- build.grdle

```java
// QueryDSL
implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
annotationProcessor "com.querydsl:querydsl-apt:${dependencyManagement.importedProperties['querydsl.version']}:jakarta"
annotationProcessor "jakarta.annotation:jakarta.annotation-api"
annotationProcessor "jakarta.persistence:jakarta.persistence-api"
```

### 3-3-2. 레포지토리 생성

- QueryDSL 사용하여 SQL 작성하기 위한 레포지토리

- ChatMessageQueryRepository

```java
@Repository
@RequiredArgsConstructor
public class ChatMessageQueryRepository {

    // jpa의 EntityManager 의존 주입
    private final EntityManager em;

    // 특정 채팅방에 대한 채팅 메시지를 no-offset 방식으로 조회하는 메서드
    public Page<ChatMessage> findChatMessagesByChatRoomIdUsingNoOffset(Pageable pageable, Long chatRoomId, @Nullable Long index) {

        // JPAQueryFactory 생성 => QueryDSL 쿼리 작성 가능
        JPAQueryFactory query = new JPAQueryFactory(em);
        QChatRoom chatRoom = QChatRoom.chatRoom;    // QChatRoom 타입 인스턴스 생성
        QChatMessage chatMessage = QChatMessage.chatMessage;    // QChatMessage 타입 인스턴스 생성
        
        List<ChatMessage> results =
                query.select(chatMessage)
                        .from(chatMessage)
                        .join(chatMessage.chatRoom, chatRoom)
                        .where(chatRoom.id.eq(chatRoomId) // 조인 조건
                                .and(ltChatMessageId(index)))   // no-offset 조건
                        .orderBy(chatMessage.createdAt.desc())
                        .limit(20)
                        .fetch();

        return new PageImpl<>(results, pageable, results.size());
    }

    // 주어진 index 보다 작은 chat_message_id에 대한 조건 생성 메서드
    public BooleanExpression ltChatMessageId(@Nullable Long index) {

        return index == null ? null : QChatMessage.chatMessage.id.lt(index);
    }
}
```

### 3-3-3. 서비스 코드 수정

```java
// 기존 채팅 메시지 조회 메서드
public ChatMessageResponseWrapperDto findChatMessages(Long chatRoomId, int offset) {
		
		// 조회 이외의 부분 생략 ...
		
		// 한 페이지에 (offset 부터) 20개, 생성일 기준 내림차순
    int limit = 20;
    PageRequest pageRequest = PageRequest.of(offset/limit, limit,
            Sort.by("createdAt").descending());

    // 채팅 메시지를 생성시간 기준 오름차순으로 조회
    Page<ChatMessage> chatMessageList = chatMessageRepository.findChatMessagesByChatRoomId(pageRequest, chatRoomId);

		// 생략 ...
	
}
```

```java
// 수정한 채팅 메시지 조회 메서드
public ChatMessageResponseWrapperDto findChatMessages(Long chatRoomId, Long index, Pageable pageable) {
		
		// 생략 ...
		
		// 생성일 기준 내림차순, 페이지 당 20개씩 조회
    Pageable pageable = PageRequest.of(0, 20, Sort.by(Sort.Direction.DESC, "created_at")); // Pageable 객체 생성

    // 채팅 메시지를 생성시간 기준 오름차순으로 조회
    Page<ChatMessage> chatMessageList = chatMessageQueryRepository.findChatMessagesByChatRoomIdUsingNoOffset(pageable, chatRoomId, index);
    
    // 생략 ...
    
}    
        
```

### 3-3-4. 컨트롤러 코드 수정

```java
// 기존 채팅 메시지 조회 api
@GetMapping("/api/chatroom/{chatRoomId}")
public ResponseEntity<ChatMessageResponseWrapperDto> findChatRoom(
				@PathVariable("chatRoomId") Long chatRoomId, 
				@RequestParam(required = false, value = "offset", defaultValue = "0") 
				@PositiveOrZero int offset) {

    ChatMessageResponseWrapperDto chatMessageResponseWrapperDto = chatMessageService.findChatMessages(chatRoomId, offset);
    return ResponseEntity.status(HttpStatus.OK).body(chatMessageResponseWrapperDto);
}
```

```java
// no-offset 방식 채팅 메시지 조회 api
@GetMapping("/api/chatroom/no-offset/{chatRoomId}")
public ResponseEntity<ChatMessageResponseWrapperDto> findChatRoom(
        @PathVariable("chatRoomId") Long chatRoomId,
        @RequestParam(value = "index", required = false) Long index) {

    ChatMessageResponseWrapperDto chatMessageResponseWrapperDto = chatMessageService.findChatMessages(chatRoomId, index);
    return ResponseEntity.status(HttpStatus.OK).body(chatMessageResponseWrapperDto);
}
```

## 3-4. api 호출로 성능 개선 결과 확인

- 기존 조회 api 호출

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/7d53dc3c-1c10-4adf-b08f-b53ca50cbe16/image.png)

- no-offset 방식으로 변경한 조회 api 호출

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/52589abb-f656-4eb1-b79c-fe30d28ea609/image.png)

⇒ 2.84s → 85ms로 성능 개선 확인!

<aside>
👉🏼

결과 확인

---

마지막 페이지 조회 기준으로 기존 방식 대비 no-offset 방식으로 약 96.0% 성능 개선 확인!

</aside>

## 3-5. 테스트코드로 성능 개선 확인

⇒ 100만개의 채팅 메세지 삽입 후 테스트 진행

- ChatMessageRepositoryTest

```java

@SpringBootTest // 전체 컨텍스트를 로드
class ChatMessageRepositoryTest {

    @Autowired
    private ChatRoomRepository chatRoomRepository;

    @Autowired
    private ChatMessageRepository chatMessageRepository;

    @Autowired
    private ChatMessageQueryRepository chatMessageQueryRepository;

    @Test
    @DisplayName("기존의 방식대로 100만개 중 마지막 페이지를 조회하면 1초 이상이 걸린다.")
    public void findChatMessagesLegacy() throws Exception {

        //given
        int limit = 20;
        int offset = 1089900;
        PageRequest pageRequest = PageRequest.of(offset / limit, limit,
                Sort.by("createdAt").descending());

        //when
        long startTime = System.nanoTime(); // 시작 시간 기록
        Page<ChatMessage> chatMessagesLegacy = chatMessageRepository.findChatMessagesByChatRoomId(pageRequest, 1L);
        long endTime = System.nanoTime(); // 종료 시간 기록
        System.out.println("성능 개선 전 실행 시간: " + (double) (endTime - startTime)/1000000000 + "s");

        //then
        assertThat(chatMessagesLegacy).hasSize(20);

        List<ChatMessage> legacyMessages = chatMessagesLegacy.getContent();
        for (ChatMessage legacyMessage : legacyMessages) {
            System.out.println("legacyMessage.getContent() = " + legacyMessage.getContent());
        }
    }

    @Test
    @DisplayName("개선한 방식대로 100만개 중 마지막 페이지를 조회하면 1초 미만 (ms단위)으로 걸린다.")
    public void findChatMessagesNoOffset() throws Exception {

        //given
        int limit = 20;
        Pageable pageable = Pageable.ofSize(limit);

        //when
        long startTime = System.nanoTime(); // 시작 시간 기록
        Page<ChatMessage> chatMessagesNoOffset = chatMessageQueryRepository.findChatMessagesByChatRoomIdUsingNoOffset(
                pageable, 1L, 101L);
        long endTime = System.nanoTime(); // 종료 시간 기록
        System.out.println("성능 개선 후 실행 시간: " + (double) (endTime - startTime)/1000000000 + "s");

        //then
        assertThat(chatMessagesNoOffset).hasSize(20);

        // 추가: 메시지 내용 비교
        List<ChatMessage> noOffsetMessages = chatMessagesNoOffset.getContent();
        for (ChatMessage noOffsetMessage : noOffsetMessages) {
            System.out.println("noOffsetMessage.getContent() = " + noOffsetMessage.getContent());
        }
    }
}

```

- 성능 개선 전 조회 시간 체크

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/d0f51f13-9a88-408f-a0ed-e49c0fc3b7ee/image.png)

- 성능 개선 후 조회 시간 체크

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d85fd78d-de88-4966-9b27-62e3e2e8c2a0/accc69dc-5efa-46ac-967d-906ae0e6d9c6/image.png)

---

# 4. 레퍼런스

- https://github.com/Engineering-Student-An/rental-inhaee/blob/43c06301b9183c0b4a2d542e102fb0db38439f38/src/main/java/an/rentalinhaee/repository/RentalQueryRepository.java#L18
- https://thalals.tistory.com/349
- https://waterfogsw.tistory.com/50
- https://jojoldu.tistory.com/528
- https://thalals.tistory.com/350