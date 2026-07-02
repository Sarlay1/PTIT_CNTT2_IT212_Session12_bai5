# File_03_SourceCode_SauRefactor.md

# AccountValidationService

```java
@Service
public class AccountValidationService {

    public void validate(RegisterAccountRequest request) {

        if(request.getCitizenId().length()!=12){
            throw new IllegalArgumentException("CCCD không hợp lệ.");
        }

    }

}
```

---

# GlobalExceptionHandler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handle(Exception ex){

        ErrorResponse error = new ErrorResponse();

        error.setMessage(ex.getMessage());

        error.setStatus(HttpStatus.BAD_REQUEST.value());

        return ResponseEntity.badRequest().body(error);

    }

}
```

---

# ErrorResponse

```java
public class ErrorResponse {

    private int status;

    private String message;

    private LocalDateTime timestamp = LocalDateTime.now();

}
```

---

# AccountServiceImpl

```java
@Service
@Slf4j
public class AccountServiceImpl implements AccountService {

    @Autowired
    private AccountRepository repository;

    @Autowired
    private AccountValidationService validationService;

    @Override
    public RegisterAccountResponse register(RegisterAccountRequest request) {

        log.info("Bắt đầu đăng ký tài khoản.");

        validationService.validate(request);

        String accountNumber = "9704" + System.currentTimeMillis();

        Account account = new Account();

        account.setFullName(request.getFullName());
        account.setPhone(request.getPhone());
        account.setEmail(request.getEmail());
        account.setCitizenId(request.getCitizenId());

        account.setStatus("PENDING");

        account.setAccountNumber(accountNumber);

        repository.save(account);

        log.info("Đăng ký thành công.");

        RegisterAccountResponse response = new RegisterAccountResponse();

        response.setAccountId(account.getAccountId());

        response.setAccountNumber(accountNumber);

        response.setStatus(account.getStatus());

        return response;

    }

}
```