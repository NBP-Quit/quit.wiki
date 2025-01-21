## 문제 상황
동시에 여러 사용자가 동일한 자원을 예약하려고 할 때 데이터 일관성이 보장되지 않는 상태에서 경합 발생

## 문제 정의
1. **동시성 제어 부족**
    - 서버가 여러 사용자의 예약 요청을 동시에 처리하면서 동일한 자원(예: 특정 시간 슬롯)을 다수에게 허용하여 데이터 충돌 및 불일치 발생.
2. **트래픽 증가 대비 부족**
    - 트래픽 급증 시 요청 처리 속도 지연으로 트랜잭션 경합과 데이터 불일치 문제가 심화.
3. **예약 가능 인원 체크 로직의 타이밍 이슈**
    - 외부 서비스(가게 서비스)에서 데이터를 조회 후 예약 생성까지의 시간 간격 동안 다른 요청에 의해 예약 가능 인원이 변경될 수 있음.
    - 이로 인해 예약 가능 인원이 초과되는 문제가 발생.

## 가설
- Redis 분산 락을 사용해 자원 동시 접근을 제어하면 데이터 정합성을 보장할 수 있음.
- 데이터 경합으로 인한 오류가 줄어들고 동시 요청이 발생하더라도 데이터 일관성이 유지됨.
- 모든 예약 및 상태 변경 작업이 원자적으로 수행되어 요청 순서가 보장됨.
- 예약 슬롯에 대한 동시성 문제가 감소하여 동일한 슬롯에서의 초과 예약 및 데이터 불일치 문제가 해소됨.

## 제약 조건
- 문제를 해결할 대 준수해야 할 기술적 또는 비즈니스적 제약
    1. **기존 시스템과의 호환성**
        - Redis 분산 락을 적용하더라도 기존 서비스 로직에 대한 변경은 최소화해야 한다.
    2. **시간 제약**
        - 락 적용으로 인해 처리 속도가 과도하게 저하되지 않도록 해야 한다.
        - 처리 속도 향상을 위해 멀티 인스턴스 구성을 추가로 적용할 수 있다.

## 해결 방안
1. **Redis 분산 락 활용**
    - 예약 생성 시 Lock Key를 **가게 ID + 예약 날짜 + 예약 시간**으로 설정.
    - 예약 상태 변경 시 Lock Key를 **예약 슬롯 ID(예약 스케줄 ID)**로 설정하여 자원에 대한 동시 접근을 제어.
    - 예약 슬롯을 관리하는 가게 서비스에서, 예약 생성 시 발행되는 Kafka 메시지를 소비하여 **현재 예약 인원 증가 및 복구 메서드**를 실행할 때 Lock Key를 예약 슬롯 ID로 설정하고 분산 락을 적용하여 동시에 자원 변경이 이루어지지 않도록 제한함으로써 데이터 정합성을 보장.
    - **데이터베이스 커밋이 완료될 때까지 락을 유지**해 데이터 일관성을 보장.
2. **분산 락 제어 타이밍**
    - **예약 생성 요청 처리 시**
        - 가게 정보를 확인하는 단계에서 동시에 발생할 수 있는 정보 확인 경합 문제를 방지.
        - 예약 가능 인원 체크 로직의 타이밍 이슈를 보완하여 정확한 예약 가능 여부를 보장.
    - **예약 상태 변경 처리 시**
        - 가게에 확정 정보를 전달할 때 동시 요청으로 인해 발생할 수 있는 충돌 문제를 해결.
        - A 요청이 먼저 처리되어야 하는 상황에서 B 요청이 먼저 처리되는 문제를 방지.
    - **현재 예약 인원 증가 및 복구 처리 시**
        - 락이 설정된 상태에서만 예약 인원을 증가 및 복구시키는 작업을 진행하여 경합 문제를 방지.

## 구현
<details>
<summary>RedissonConfig</summary>
    
```java
    @Configuration
    public class RedissonConfig {
    
        @Value("${spring.data.redis.host}")
        private String redisHost;
    
        @Value("${spring.data.redis.port}")
        private int redisPort;
    
        private static final String REDISSON_HOST_PREFIX = "redis://";
    
        @Bean
        public RedissonClient redissonClient() {
            RedissonClient redisson;
            Config config = new Config();
            config.useSingleServer().setAddress(REDISSON_HOST_PREFIX + redisHost + ":" + redisPort);
            redisson = Redisson.create(config);
            return redisson;
        }
    }
```
</details>
    
<details>
<summary>DistributedLock</summary>    

- 분산락을 `@DistributedLock` 애노테이션으로 사용하기 위한 인터페이스
    
```java
    @Target(ElementType.METHOD)
    @Retention(RetentionPolicy.RUNTIME)
    public @interface DistributedLock {
    
        /* 락의 이름*/
        String key();
    
        /* 락의 시간 단위*/
        TimeUnit timeUnit() default TimeUnit.SECONDS;
    
        /* 락을 기다리는 시간 (default- 5s)
        *  락 획득을 위해 waitTime 만큼 대기한다.*/
        long waitTime() default 5L;
    
        /* 락 임대 시간 (default- 3s)
        *  락을 획득한 이후 leaseTime 이 지나면 락을 해제한다 */
        long leaseTime() default 3L;
    }
```
</details>


<details>
<summary>DistributedLockAop</summary>      

- 락 관련 로직 AOP로 적용하기 위한 클래스
    
```java
    @Aspect
    @Component
    @RequiredArgsConstructor
    @Slf4j
    public class DistributedLockAop {
        private static final String REDISSON_LOCK_PREFIX = "LOCK:";
    
        private final RedissonClient redisson;
        private final AopForTransaction aopForTransaction;
    
        @Around("@annotation(com.quit.reservation.infrastructure.lock.DistributedLock)")
        public Object lock(final ProceedingJoinPoint joinPoint) throws Throwable {
            MethodSignature signature = (MethodSignature) joinPoint.getSignature();
            Method method = signature.getMethod();
            DistributedLock distributedLock = method.getAnnotation(DistributedLock.class);
    
            String key = REDISSON_LOCK_PREFIX + CustomSpringELParser
                    .getDynamicValue(signature.getParameterNames(), joinPoint.getArgs(), distributedLock.key());
            RLock rLock = redisson.getLock(key);
    
            try {
                log.info("락 획득 시도: {}", key);
                boolean available = rLock.tryLock(
                        distributedLock.waitTime(), distributedLock.leaseTime(), distributedLock.timeUnit()
                );
                if (!available) {
                    return false;
                }
    
                log.info("락 획득 성공: {}", key);
                return aopForTransaction.proceed(joinPoint);
            } catch (InterruptedException e) {
                throw new InterruptedException();
            } finally {
                try {
                    rLock.unlock();
                    log.info("락 해제: {}", key);
                } catch (IllegalMonitorStateException e) {
                    log.info("Redisson Lock Already Unlock {} {}", method.getName(), key);
                }
            }
        }
    }
```
</details>

<details>
<summary>AopForTransaction</summary>
    
- 락 획득 후 비즈니스 로직을 별도 트랜잭션으로 분리하기 위한 클래스
    
```java
    @Component
    public class AopForTransaction {
    
        @Transactional(propagation = Propagation.REQUIRES_NEW)
        public Object proceed(final ProceedingJoinPoint joinPoint) throws Throwable {
            return joinPoint.proceed();
        }
    }
```
</details>


<details>
<summary>CustomSpringELParser</summary>      

- `@DistributedLock` 애노테이션 적용했을 때 Lock Key를 커스텀하게 사용하기 위한 클래스
    
```java
    public class CustomSpringELParser {
        private CustomSpringELParser() {
        }
    
        public static Object getDynamicValue(String[] parameterNames, Object[] args, String key) {
            ExpressionParser parser = new SpelExpressionParser();
            StandardEvaluationContext context = new StandardEvaluationContext();
    
            for (int i = 0; i < parameterNames.length; i++) {
                context.setVariable(parameterNames[i], args[i]);
            }
    
            return parser.parseExpression(key).getValue(context, Object.class);
        }
    }
```
</details>


<details>
<summary>service에 `@DistributedLock` 적용</summary>        

- 예약 생성 및 확정
        
```java
            @DistributedLock(key = "#request.storeId + ':' + #request.reservationDate + ':' + #request.reservationTime")
            public CreateReservationResponse createReservation(CreateReservationDto request, String customerId) {
                log.info("예약 생성 작업 시작");
                GetReservationSlotResponse response = reservationSlotClientService
                        .getSlotByDateAndTime(request.getStoreId(), request.getReservationDate(), request.getReservationTime())
                        .getData();
        
                log.info("예약 슬롯 ID: {}", response.getSlotId());
        
                validateCreateReservationRequest(request);
                Boolean isAvailable = response.getIsAvailable();
                int availableCapacity = response.getMaxCapacity() - response.getCurrentCapacity();
        
                if (isAvailable.equals(true) && availableCapacity >= request.getGuestCount()) {
                    Reservation reservation = reservationRepository.save(
                            Reservation.create(customerId, request.getStoreId(),
                                    request.getGuestCount(), request.getReservationDate(),
                                    request.getReservationTime(), ReservationStatus.PENDING,
                                    0, response.getSlotId())
                    );
        
                    log.info("예약 UUID : {}", reservation.getReservationId());
                    log.info("예약 정보 생성 완료");
                    return CreateReservationResponse.of(reservation.getReservationId());
                }
        
                log.info("예약 정보 생성 실패");
                throw new CustomException(ErrorType.FAILED_CREATED_RESERVATION);
            }
            
            
            @DistributedLock(key = "#slotId")
            public void changeReservationStatusAsync(UUID reservationId, ReservationStatus status, UUID slotId) {
                log.info("비동기 예약 상태 변경 시작");
                log.info("slotId: {}", slotId);
                Reservation reservation = findReservation(reservationId);
                validationService.validateChangeReservationStatus(status, reservation.getReservationStatus());
        
                reservation.changeStatus(status);
                log.info("예약 정보 메시지 전송");
                messageProducer.sendReservationData(reservation.getSlotId(), reservation.getGuestCount());
                log.info("비동기 예약 상태 변경 완료");
            }
```
        
- 현재 예약 인원 감소 및 복구
        
```java
            @Transactional
            @DistributedLock(key = "'reservationSlotId:' + #slotId")
            public void increaseCapacity(UUID slotId, Integer currentCapacity) {
                log.info("현재 예약 인원 증가 시작");
                ReservationSlot slot = checkSlot(slotId);
                validateSlotIsAvailable(slot);
                validateCapacityLimit(slot, currentCapacity);
                slot.increaseCapacity(currentCapacity);
                log.info("현재 예약 인원 증가 완료");
            }
            
            @Transactional
            @DistributedLock(key = "'reservationSlotId:' + #slotId")
            public void restoreCapacity(UUID slotId, Integer currentCapacity) {
                log.info("현재 예약 인원 복구 시작");
                ReservationSlot slot = checkSlot(slotId);
                validateSlotIsAvailable(slot);
                validateSufficientCapacity(slot, currentCapacity);
                slot.restoreCapacity(currentCapacity);
                log.info("현재 예약 인원 복구 완료");
            }
        
```
</details>

➡️ AOP 적용으로 제약 조건인 기존 시스템과의 호환성을 준수

## 결과
- **예약 관련 동시성 문제 해결**
    - Redisson 분산 락을 통해 예약 생성 및 확정 처리 시 특정 가게의 같은 시간대 예약 작업에 대한 충돌 문제를 방지하고 데이터 정합성을 유지하고 동시성을 제어할 수 있게 됨.
    - 예약 취소 및 복구 과정에서도 동일한 락을 사용하여 현재 예약 인원의 증가/감소 작업이 원자적으로 처리되도록 보장할 수 있게 됨.
    - Kafka를 활용해 예약 관련 이벤트를 메시지 큐로 처리함으로써 예약 및 상태 변경 작업의 비동기성을 확보하고 락과 결합하여 트랜잭션 안정성을 강화함.
- **성과**
    - 동시 요청이 많았던 상황에서도 안정적으로 예약 시스템이 작동하여 사용자 경험을 개선할 수 있음.
    - 초과 예약이나 중복 예약과 같은 문제가 사라졌으며, 모든 예약 처리에서 데이터 정합성과 요청 순서가 보장됨.
    - Redisson 락과 Kafka를 결합하여 높은 트래픽 환경에서도 안정적인 성능을 유지할 수 있는 기반을 마련함.


## 부하 테스트
<details>
<summary>테스트코드</summary>
    
```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/tests")
public class KafkaTestController {

    private final ReservationMessagingProducer reservationMessagingProducer;

    // 대기열 메세지 발행
    @PostMapping("/queue")
    public ResponseEntity<String> createSend(@RequestBody ReservationMessage message) {
        String key = message.getStoreId() + ":" + message.getUserId();
        reservationMessagingProducer.sendMessage("queue.process.success", key, message);
        return ResponseEntity.ok(key);
    }

    // 결제 성공 메세지 발행
    @PostMapping("/payment")
    public ResponseEntity<String> paymentSend(@RequestBody PaymentMessage message) {
        String key = String.valueOf(message.getReservationId());
        reservationMessagingProducer.sendMessage("payment.create.success", key, message);
        return ResponseEntity.ok(key);
    }
    
    // 예약 생성 메세지 발행
    @PostMapping("/slot/success")
    public ResponseEntity<String> reservationSuccess() {
        UUID slotId = UUID.fromString("32b68d4f-dd64-4782-8ebd-f59d7cccad8e");
        reservationMessagingProducer.sendReservationData(slotId,2);
        return ResponseEntity.ok(slotId.toString());
    }
		
    // 예약 취소 메세지 발행
    @PostMapping("/slot/fail")
    public ResponseEntity<String> reservationFail() {
        UUID slotId = UUID.fromString("32b68d4f-dd64-4782-8ebd-f59d7cccad8e");
        reservationMessagingProducer.sendReservationFailed(slotId,2);
        return ResponseEntity.ok(slotId.toString());
    }
}

```
</details>


<details>
<summary>JMETER 테스트 결과 및 애플리케이션 로그</summary>
    
- 예약 생성 및 확정
  - 예약 생성 Jmeter 보고서

    ![동시성 제어 PNG](https://github.com/user-attachments/assets/fd72bf18-692d-4eef-a5e9-79bbd9735da2)
  
  - 예약 확정 Jmeter 보고서
   
    ![동시성 제어2 PNG](https://github.com/user-attachments/assets/51f1c42a-7680-4d42-b91c-354b86709dba)

  - 애플리케이션 로그

    ![로그2 PNG](https://github.com/user-attachments/assets/b16c0692-6549-4d28-9b99-3b4d6e90377d)

- 현재 예약 인원 증가 및 복구
  - 현재 예약 인원 증가 Jmeter 보고서
    <img width="956" alt="Image" src="https://github.com/user-attachments/assets/167a5383-9996-4918-9056-4de60521053a" />

  - 예약 인원 복구 Jmeter 보고서
    <img width="959" alt="Image" src="https://github.com/user-attachments/assets/5d3a08f8-1a3c-4ca4-9669-3c6e0ac8f2f9" />

  - 애플리케이션 로그
    <img width="1209" alt="Image" src="https://github.com/user-attachments/assets/7aa1ed67-c7b3-4287-9931-2fadbef7de03" />
    ![Image](https://github.com/user-attachments/assets/715aeadd-149a-47d3-a2c6-c473faee8731)
</details>


## 멀티 스레드 환경 테스트

<details>
<summary>테스트코드</summary>

- 예약 인원 증가
```java
   // 분산락 미적용
   @Test
   public void increaseCapacityTestWithoutLock() throws InterruptedException {
   
       int decrement = 1;
       int threadCount = 50;

       // 멀티 스레드 실행
       ExecutorService executor = Executors.newFixedThreadPool(threadCount);
       CountDownLatch latch = new CountDownLatch(threadCount);
   
       for (int i = 0; i < threadCount; i++) {
           executor.submit(() -> {
               try {
                   reservationSlotService.increaseCapacity(slotId, decrement);
               } finally {
                   latch.countDown();
               }
           });
       }

       latch.await();
       executor.shutdown();

       ReservationSlot updatedSlot = reservationSlotRepository.findById(slotId).orElse(null);
       assert updatedSlot != null;
       System.out.println("Without Lock - Final Capacity: " + updatedSlot.getCurrentCapacity());
   }

   // 분산락 적용
   @Test
   public void increaseCapacityTestWithLock() throws InterruptedException {

       int decrement = 1;
       int threadCount = 50;
    
       // 멀티 스레드 실행
       ExecutorService executor = Executors.newFixedThreadPool(threadCount);
       CountDownLatch latch = new CountDownLatch(threadCount);

       for (int i = 0; i < threadCount; i++) {
           executor.submit(() -> {
               try {
                   reservationSlotService.increaseCapacity(slotId, decrement);
               } finally {
                   latch.countDown();
               }
           });
       }

       latch.await();
       executor.shutdown();

       ReservationSlot updatedSlot = reservationSlotRepository.findById(slotId).orElse(null);
       System.out.println("With Lock - Final Capacity: " + updatedSlot.getCurrentCapacity());
       assertEquals(threadCount, updatedSlot.getCurrentCapacity());
   }

   }

```

- 예약 인원 복구
```java
// 분산락 미적용
@Test
public void restoreCapacityTestWithoutLock() throws InterruptedException {
    ReservationSlot slot = reservationSlotRepository.findById(slotId).orElse(null);
    assert slot != null;
    slot.increaseCapacity(50);
    reservationSlotRepository.save(slot);

    int increment = 1;
    int threadCount = 50;

    // 멀티 스레드 실행
    ExecutorService executor = Executors.newFixedThreadPool(threadCount);
    CountDownLatch latch = new CountDownLatch(threadCount);

    for (int i = 0; i < threadCount; i++) {
        executor.submit(() -> {
            try {
                reservationSlotService.restoreCapacity(slotId, increment);
            } finally {
                latch.countDown();
            }
        });
    }

    latch.await();
    executor.shutdown();

    ReservationSlot updatedSlot = reservationSlotRepository.findById(slotId).orElse(null);
    assert updatedSlot != null;
    System.out.println("Without Lock - Final Capacity: " + updatedSlot.getCurrentCapacity());
}

@Test
public void restoreCapacityTestWithLock() throws InterruptedException {
    ReservationSlot slot = reservationSlotRepository.findById(slotId).orElse(null);
    assert slot != null;
    slot.increaseCapacity(50);
    reservationSlotRepository.save(slot);
 
    int increment = 1;
    int threadCount = 50;

    // 멀티 스레드 실행
    ExecutorService executor = Executors.newFixedThreadPool(threadCount);
    CountDownLatch latch = new CountDownLatch(threadCount);

    for (int i = 0; i < threadCount; i++) {
        executor.submit(() -> {
            try {
                reservationSlotService.restoreCapacity(slotId, increment);
            } finally {
                latch.countDown();
            }
        });
    }

    latch.await();
    executor.shutdown();

    ReservationSlot updatedSlot = reservationSlotRepository.findById(slotId).orElse(null);
    System.out.println("With Lock - Final Capacity: " + updatedSlot.getCurrentCapacity());
    assertEquals(0, updatedSlot.getCurrentCapacity());
}

```
</details>


<details>
<summary>테스트 결과</summary>

- 쓰레드 수 : 50개, 증가 값: 1
- 락 키 획득 및 해제 로그
     
   <img width="1219" alt="테스트1" src="https://github.com/user-attachments/assets/10d62324-ad72-4cae-a2c8-73244b4009ab" />
   <img width="996" alt="테스트2" src="https://github.com/user-attachments/assets/06600f7f-dc61-488d-9ce6-1364bc46d654" />

        
- `예약 인원 증가`
   - 현재 예약 인원 : 0명
       - 분산락 미적용: 처리속도 516ms
                    
         <img width="1230" alt="동시성 제어5" src="https://github.com/user-attachments/assets/3adb016e-5ced-45e6-bbbd-841dcb975088" />
                    
         → 예약 인원 4명으로 증가 실패
                    
       - 분산락 적용: 처리속도 853ms
                    
          <img width="1103" alt="Image" src="https://github.com/user-attachments/assets/a10c8fe6-1da9-428d-a428-098fe11fb2b3" />

                    
          → 예약 인원 50명으로 증가 성공!
                    
                
- `예약 인원 복구`
   - 현재 예약 인원 50명
       - 분산락 미적용: 처리속도 645ms
                     
         <img width="981" alt="동시성 제어7" src="https://github.com/user-attachments/assets/ea90b8d7-15d8-4d0e-ab7b-c7200e720544" />
                    
         → 예약 인원 45명으로 복구 실패
                    
       - 분산락 적용: 처리속도 905ms
  
         <img width="1128" alt="Image" src="https://github.com/user-attachments/assets/4d7ee771-66b1-4c63-815d-52f6f7e8d971" />

         → 예약 인원 0명으로 복구 성공!
</details>

**전후 데이터 비교**

- **일관성**: 분산락 미적용 시 데이터 경합으로 인해 결과가 부정확했으나 분산락 적용 후 데이터 일관성이 보장됨.
- **처리 속도**: 분산락 적용으로 인해 처리 속도가 각 **65.31% 증가** (516ms → 853ms), **40.31% 증가** (645ms → 905ms) 되었으나, 
절대 시간(500~900ms)이 예약 시스템의 허용 가능한 응답 시간(일반적으로 1초 이내)에 들어 데이터 일관성을 확보하는 데 있어 허용 가능한 수준으로 제약 조건을 준수함.

