# File_02_SourceCode_TruocRefactor.md

# AccountServiceImpl (Trước Refactor)

```java
@Service
public class AccountServiceImpl implements AccountService {

    @Autowired
    private AccountRepository repository;

    @Override
    public RegisterAccountResponse register(RegisterAccountRequest request) {

        String accountNumber = "9704" + System.currentTimeMillis();

        Account account = new Account();

        account.setFullName(request.getFullName());
        account.setPhone(request.getPhone());
        account.setEmail(request.getEmail());
        account.setCitizenId(request.getCitizenId());

        account.setAccountNumber(accountNumber);

        account.setStatus("PENDING");

        repository.save(account);

        RegisterAccountResponse response = new RegisterAccountResponse();

        response.setAccountId(account.getAccountId());
        response.setAccountNumber(accountNumber);
        response.setStatus(account.getStatus());

        return response;
    }

}
```