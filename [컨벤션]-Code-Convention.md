## application.yml 사용

<br>

## 네이밍 규칙
* Java와 Json 모두 카멜 케이스
* 응답, 요청 관련 클래스는 ResponseDto, RequestDto가 아니라 맨 뒤 Dto를 제외해 ~Response, ~Request로 작성

<br>

## 패키지 구조
```
com.example.myapp
├── common
│   ├── dto
│   │   └── ApiResponse.java
│   └── model
│       └── BaseEntity.java
├── application
│   ├── service
│   │   └── OrderService.java
│   └── dto
│       ├── res
│       │   └── OrderResponse.java
│       └── OrderDTO.java
├── domain
│   ├── model
│   │   ├── Order.java
│   │   ├── Product.java
│   │   └── ValueObject.java
│   ├── repository
│   │   └── OrderRepository.java
│   └── service
│       └── OrderDomainService.java
├── infrastructure
│   ├── client
│   │   ├── SlackApiClient.java
│   │   └── UserClient.java // FeignClient
│   ├── repository
│   │   ├── JpaOrderRepository.java
│   │   └── OrderRepositoryImpl.java
│   ├── configuration
│   │   └── DatabaseConfig.java
│   └── messaging
│       └── KafkaMessageProducer.java
└── presentation
    ├── controller
    │   └── OrderController.java
    ├── request
    │   └── OrderRequest.java
    └── exception
        ├── handler
        │   └── GlobalExceptionHandler.java
        └── AuthenticationException.java
```
**BaseEntity와 ApiResponse는 com.quit.도메인명.common 패키지에 포함**

<br>

## BaseEntity
```
@Getter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {
    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @Column(updatable = false)
    private String createdBy;

    @LastModifiedDate
    @Column
    private LocalDateTime updateAt;

    @Column
    private StringupdateBy;

    @Column
    private LocalDateTime deletedAt;

    @Column
    private String deletedBy;

    @Column(nullable = false, columnDefinition = "BOOLEAN DEFAULT FALSE")
    private boolean isDeleted;

		public void markAsCreated(Long createdBy) {
        this.createdBy = createdBy;
    }

    public void markAsUpdated(Long updatedBy) {
        this.updateBy = updatedBy;
    }

    public void markAsDeleted(Long deletedBy) {
        this.deletedAt = LocalDateTime.now();
        this.deletedBy = deletedBy;
        this.isDeleted = true;
    }
}
```

<br>

## ApiResponse
```
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
@JsonInclude(JsonInclude.Include.NON_NULL)
public class ApiResponse<T> {
    private int code;
    private String message;
    private T data;

    public static <T> ApiResponse<T> success(String message) {
        return ApiResponse.<T>builder()
                .code(HttpStatus.OK.value())
                .message(message)
                .build();
    }

    public static <T> ApiResponse<T> success(T data) {
        return ApiResponse.<T>builder()
                .code(HttpStatus.OK.value())
                .data(data)
                .build();
    }

    public static <T> ApiResponse<T> error(int code, String message) {
        return ApiResponse.<T>builder()
                .code(code)
                .message(message)
                .build();
    }
}
```

<br>

## GlobalExceptionHandler
**예시**
```
@RestControllerAdvice
public class GlobalExceptionHandler {
	@ExceptionHandler(AuthenticationException.class)
    public ResponseEntity<ApiResponseDto<String>> HubAuthenticationException(AuthenticationException ex) {
        ApiResponseDto<String> response = ApiResponseDto.<String>builder()
                .statusCode(HttpStatus.BAD_REQUEST.value())
                .statusMessage(HttpStatus.BAD_REQUEST.getReasonPhrase())
                .message(ex.getMessage())
                .data(null)
                .build();
        return new ResponseEntity<>(response, HttpStatus.BAD_REQUEST);
    }
}
```

<br>

## 엔티티
서비스가 아닌 엔티티 클래스 내에 update 메소드와 create Builder(생성자)를 포함