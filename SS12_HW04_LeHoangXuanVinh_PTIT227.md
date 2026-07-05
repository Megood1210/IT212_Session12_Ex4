- AccountServiceTest
```java
@ExtendWith(MockitoExtension.class)
class AccountServiceTest {
    @Mock
    private AccountRepository repository;

    @InjectMocks
    private AccountServiceImpl service;

    @Test
    void register_success() {

        RegisterAccountRequest request = new RegisterAccountRequest(
                "Nguyen Van A",
                "0912345678",
                "a@gmail.com",
                "001234567890"
        );

        when(repository.existsByCitizenId(anyString()))
                .thenReturn(false);

        RegisterAccountResponse response = service.register(request);

        assertNotNull(response);
        assertEquals("PENDING", response.getStatus());

    }

    @Test
    void register_duplicateCitizenId() {

        RegisterAccountRequest request = new RegisterAccountRequest(
                "Nguyen Van A",
                "0912345678",
                "a@gmail.com",
                "001234567890"
        );

        when(repository.existsByCitizenId(anyString()))
                .thenReturn(true);

        assertThrows(RuntimeException.class,
                () -> service.register(request));

    }

}
```
- AccountControllerTest
```java@WebMvcTest(AccountController.class)
class AccountControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private AccountService service;

    @Test
    void register_success() throws Exception {

        mockMvc.perform(post("/api/accounts/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                {
                  "fullName":"Nguyen Van A",
                  "phone":"0912345678",
                  "email":"a@gmail.com",
                  "citizenId":"001234567890"
                }
                """))
                .andExpect(status().isOk());

    }

}
```