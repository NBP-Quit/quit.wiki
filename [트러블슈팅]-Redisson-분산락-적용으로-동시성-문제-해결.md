## 문제 상황
동시에 여러 사용자가 동일한 시간대에 예약하려고 할때, 데이터 일관성이 보장되지 않는 상태에서 경합이 발생한다.

## 문제 정의
- **동시성 제어 부족**
    - 여러 사용자가 동시에 예약 요청을 보낼 경우, 서버는 각 요청을 처리하는 동안 동일한 자원(예: 특정 시간 슬롯)을 다수의 사용자에게 허용할 수 있다. 이는 데이터 충돌과 일관성의 문제로 이어진다.
- **트래픽 증가 대비 부족**
    - 트래픽이 급격히 증가하면 동시에 처리해야 할 요청의 수가 많아져 요청 처리 속도가 느려진다.
    - 요청 처리 지연은 트랜잭션 경합을 심화시키고, 데이터 불일치가 발생할 가능성을 높인다.
- **예약 가능 인원 체크 로직의 타이밍 이슈**
    - 예약 서비스에서 예약 생성 시 예약 가능 인원을 확인하기 위해 가게 서비스에 Feign Client로 요청을 보내는 구조이다.
    - 가게 서비스에서 단순 조회(SELECT) 쿼리로 반환된 예약 가능 인원 데이터를 예약 서비스가 참조하는 동안, 다른 요청에 예약 가능 인원이 변경될 수 있다. 이로 인해 예약 가능 인원이 초과되는 문제가 발생한다.
    1. **동시성 제어 부족**
        - 서버가 여러 사용자의 예약 요청을 동시에 처리하면서 동일한 자원(예: 특정 시간 슬롯)을 다수에게 허용, 데이터 충돌 및 불일치 발생.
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

## 해결 방안
1. **Redis 분산 락 활용**
    - 예약 생성 시 Lock Key를 **가게 ID + 예약 날짜 + 예약 시간**으로 설정.
    - 예약 상태 변경 시 Lock Key를 **예약 슬롯 ID(예약 스케줄 ID)** 로 설정하여 자원에 대한 동시 접근을 제어.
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
- RedissonConfig
    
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
    
- DistributedLock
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
    
- DistributedLockAop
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
    
- AopForTransaction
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
    
- CustomSpringELParser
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
    
- service에 `@DistributedLock` 적용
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

## 결과
- **예약 관련 동시성 문제 해결**
    - Redisson 분산 락을 통해 예약 생성 및 확정 처리 시 특정 가게의 같은 시간대 예약 작업에 대한 충돌 문제를 방지하고 데이터 정합성을 유지하고 동시성을 제어할 수 있게 되었다.
    - 예약 취소 및 복구 과정에서도 동일한 락을 사용하여 현재 예약 인원의 증가/감소 작업이 원자적으로 처리되도록 보장할 수 있게 되었다.
    - 동시 요청이 많았던 상황에서도 안정적으로 예약 시스템이 작동하여 사용자 경험을 개선할 수 있다.
    - 초과 예약이나 중복 예약과 같은 문제가 사라졌으며, 모든 예약 처리에서 데이터 정합성과 요청 순서가 보장되었다.
    - Redisson 락과 Kafka를 결합하여 고트래픽 환경에서도 안정적인 성능을 유지할 수 있는 기반을 마련하였다.

[분산 락 - 부하 테스트](https://github.com/NBP-Quit/quit/wiki/%5B%ED%85%8C%EC%8A%A4%ED%8A%B8%5D-%EB%B6%84%EC%82%B0-%EB%9D%BD-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)

[분산 락 - 멀티 스레드 환경 테스트](https://github.com/NBP-Quit/quit/wiki/%5B%ED%85%8C%EC%8A%A4%ED%8A%B8%5D-%EB%B6%84%EC%82%B0-%EB%9D%BD-%EB%A9%80%ED%8B%B0-%EC%8A%A4%EB%A0%88%EB%93%9C-%ED%99%98%EA%B2%BD-%ED%85%8C%EC%8A%A4%ED%8A%B8)