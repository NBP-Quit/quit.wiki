## 문제 상황
Kafka를 사용해 Topic으로 전달된 메시지를 Consumer가 수신하는 과정에서 역직렬화에 실패해 아래와 같은 에러 발생

``java.lang.IllegalStateException: This error handler cannot process 'SerializationException's directly; please consider configuring an 'ErrorHandlingDeserializer' in the value and/or key deserializer
Caused by: org.apache.kafka.common.errors.RecordDeserializationException: Error deserializing VALUE for partition payment.create.success-0 at offset 0. If needed, please seek past the record to continue consumption.
Caused by: org.springframework.messaging.converter.MessageConversionException: failed to resolve
Caused by: java.lang.ClassNotFoundException: com.quit.payment.application.dto.PaymentEvent``

## 문제 정의
JsonSerializer로 메시지를 직렬화할 때 메시지 헤더의 클래스 정보를 Consumer가 JsonDeSerializer를 통해 역직렬화 할 때 참조할 수 없기 때문에 역직렬화에 실패해 에러 발생

## 해결 방안
1. Object Mapper를 사용해 Custom Serializer/DeSerializer 구현
   - 장점
     - 특정 요구사항에 맞는 직렬화/역직렬화 로직 구현 가능
     - 직렬화/역직렬화의 시점을 명확하게 알 수 있음
     - JsonDeserializer와 같은 특정 구현에 의존하지 않으므로 유연하게 사용 가능
   - 단점
     - 매번 직렬화 및 역직렬화 호출을 코드에 추가해야 하므로 반복 작업이 많아질 수 있음
     - JSON 변환 오류가 발생할 때 이를 처리하는 로직이 여러 곳에 분산될 가능성이 있음
     - Kafka 메시지 처리 시 헤더나 기타 메타데이터와의 통합이 어려움

2. 직렬화 시 메시지  헤더의 클래스 정보를 참조하지 않도록 설정 및 필요한 메시지 클래스를 Consumer DeSerializer 설정 시 명시적으로 지정
   - 장점
     - JsonDeserializer는 메시지 소비와 동시에 JSON을 특정 클래스에 매핑해 주므로 코드가 간결함
     - 별도의 수동 직렬화/역직렬화 없이 Kafka 설정만으로 JSON 변환을 처리
     - Spring Kafka의 ConcurrentKafkaListenerContainerFactory를 통해 다양한 메시지 타입을 처리할 수 있는 구조를 쉽게 구성 가능
     - 여러 컨슈머에서 동일한 직렬화/역직렬화 설정을 사용할 수 있어 일관성이 높음
   - 단점
     - JsonDeserializer에 의존하므로 특정 변환 요구 사항이 있을 경우 처리가 어려움
     - Kafka 내부에서 직렬화/역직렬화 오류가 발생할 경우, 정확한 원인 추적이 어려움
     - Kafka에 종속적인 코드로 다른 메시지 브로커로 교체할 경우 추가 작업이 필요함

## 해결 과정 및 결과
### 해결 과정
 - 해결 방안 2번 선택 이유
   - Kafka 메시지 처리와 Json 변환 자동화
   - 코드 간결성 및 반복 작업 최소화
   - 설정 파일 및 Spring Kafka 기능을 통해 직렬화/역직렬화 동작 제어
   - 성능 및 유지보수성 향상

### 구현
Consumer Config 파일을 통해 사용하는 메시지 타입을 Consumer에 명시적으로 지정

```
@Configuration
public class KafkaConsumerConfig {

    @Value("${spring.kafka.bootstrap-servers}")
    private String bootstrapServers;

    @Value("${spring.kafka.consumer.auto-offset-reset}")
    private String autoOffsetReset;

    private Map<String, Object> commonKafkaConfig() {
        Map<String, Object> kafkaConfig = new HashMap<>();
        kafkaConfig.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        kafkaConfig.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, autoOffsetReset);
        kafkaConfig.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        kafkaConfig.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        kafkaConfig.put(JsonDeserializer.TRUSTED_PACKAGES, "*");
        kafkaConfig.put(JsonDeserializer.USE_TYPE_INFO_HEADERS, false);
        return kafkaConfig;
    }

    private <T> ConsumerFactory<String, T> createConsumerFactory(Class<T> valueType) {
        Map<String, Object> kafkaConfig = commonKafkaConfig();
        kafkaConfig.put(JsonDeserializer.VALUE_DEFAULT_TYPE, valueType.getName());
        return new DefaultKafkaConsumerFactory<>(kafkaConfig, new StringDeserializer(), new JsonDeserializer<>(valueType));
    }

    @Bean
    public ConsumerFactory<String, PaymentMessage> paymentConsumerFactory() {
        return createConsumerFactory(PaymentMessage.class);
    }

    @Bean
    public ConsumerFactory<String, ReservationMessage> queueConsumerFactory() {
        return createConsumerFactory(ReservationMessage.class);
    }

    private <T> ConcurrentKafkaListenerContainerFactory<String, T> createKafkaListenerContainerFactory(ConsumerFactory<String, T> consumerFactory) {
        ConcurrentKafkaListenerContainerFactory<String, T> factory = new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory);
        factory.setConcurrency(3);
        return factory;
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, PaymentMessage> paymentKafkaListenerContainerFactory() {
        return createKafkaListenerContainerFactory(paymentConsumerFactory());
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, ReservationMessage> queueKafkaListenerContainerFactory() {
        return createKafkaListenerContainerFactory(queueConsumerFactory());
    }
}
```

KafkaListener 어노테이션으로 메시지 타입별 Consumer 설정
```
@KafkaListener(topics = "queue.process.success", groupId = "reservation-groupA",
            containerFactory = "queueKafkaListenerContainerFactory")
```

### 결과
- 각 메시지 타입 별로 들어오는 메시지를 해당 Consumer가 역직렬화해 데이터를 사용할 수 있게 됨
![동시성 제어](https://github.com/user-attachments/assets/7ef19fc9-dc3d-4ba9-bb79-2f2f349a3a46)
![image](https://github.com/user-attachments/assets/f7d71a46-b77f-46d4-8072-d71b7e663b99)

## 회고
- 선택한 해결 방식은 추후 메시지 타입이 계속 추가되는 경우 Consuemr 설정을 추가해야 된다는 단점이 있음
- 프로젝트의 요구사항 및 트레이드 오프를 따져서 적절한 방식을 선택해서 적용해야 된다는 것을 배움