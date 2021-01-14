1. `@RestController`
    - 컨트롤러는 JSON을 반환하는 컨트롤러로 만들어 줍니다.
    - 예전에는 `@ResponseBody`를 각 메소드마다 선언했던 것을 한번에 사용할 수 있게 해준다고 생각하면 됩니다.


2. `@GetMapping`
    - HTTP Method인 `Get`의 요청을 받을 수 있는 API를 만들어줍니다.
    - 예전에는 `@RequestMapping(method = RequestMethod.GET)`으로 사용되었습니다.


3. `@RunWith(SpringRunner.class)`
    - 테스트를 진행할 때 JUnit에 내장된 실행자 외에 다른 실행자를 실행시킵니다.
    - 위와 같으면 `SpringRunner`라는 스프링 실행자를 사용합니다.
    - 즉, 스프링 부트 테스트와 JUnit 사이에 연결자 역할을 합니다.


4. `@WebMvcTest`
    - 여러 스프링 테스트 어노테이션 중, Web(Spring MVC)에 집중할 수 있는 어노테이션입니다.
    - 선언할 경우, `@Controller`, `@ControllerAdvice` 등을 사용할 수 있습니다.
    - 단, `@Service`, `@Component`, `@Repository` 등은 사용할 수 없습니다.
    - ex. 컨트롤러만 사용할 때 선언할 수 있습니다.


5. `@Autowired`
    - 스프링이 관리하는 빈( Bean )을 주입 받습니다.


6. `@RequiredArgsConstructor`
    - 선언된 모든 `final` 필드가 포함된 생성자를 생성해 줍니다.
    - `final`이 없는 필드는 생성자에 포함되지 않습니다.


7. `@Getter`
    - 선언된 모든 필드의 `get` 메소드를 생성해줍니다.