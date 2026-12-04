딜리버리 배치 / 통계 API에서 받는 날짜 입력에 대한 유효성 검사가 중복됨

-> 이를 해결하기 위해 커스텀 validator를 장성해 붙이기로 결정

```java
// Controller
@RestController
@RequestMapping("/api/v1/delivery-batches")
@RequiredArgsConstructor
public class DeliveryBatchesController {

    private final OrderService orderService;

    @GetMapping                                            // A14
    public List<DeliveryBatchResponse> list(
            @RequestParam
            @UrlDate
            @DateTimeFormat(iso = DateTimeFormat.ISO.DATE)
            LocalDate shippingDate
    ) {
        return orderService.findDeliveryBatches(shippingDate);
    }
}


// Validator
class UrlDateValidator implements ConstraintValidator<UrlDate, LocalDate> {

    public static final LocalDate MIN = LocalDate.of(2000, 1, 1);
    public static final LocalDate MAX = LocalDate.of(2099, 12, 31);

    @Override
    public boolean isValid(LocalDate value, ConstraintValidatorContext ctx) {
        if (value == null) return true;   // 누락은 @RequestParam 이, 선택 파라미터는 기본값이 담당
        return !value.isBefore(MIN) && !value.isAfter(MAX);
    }
}

@Constraint(validatedBy = UrlDateValidator.class)
@Target({PARAMETER, FIELD})
@Retention(RUNTIME)
@Documented
public @interface UrlDate {
    String message() default "{com.kdt.coffeprince.validation.UrlDate.message}";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}

```
-> 문제가 발생함

공통 로직을 묶어둔 `HandlerMethodValidationException`로 예외를 발생시켜 공통 로직에서 처리하고 싶었는데, `MethodArgumentTypeMismatchException`로 발생해 별도의 로직을 추가할 필요가 생김

-> 원인은 클라이언트에서 넘어온 date를 `LocalDate`로 받기 떄문에 `HandlerMethodValidationException` 이전에 `MethodArgumentTypeMismatchException`가 발생해 핸들러에 떨어지고 있었음.

-> 이를 해결하기 위해 검증기를 String 대상으로 바꾸고 date를 `String`으로 받도록 함.
```java
// Controller
@RestController
@RequestMapping("/api/v1/delivery-batches")
@RequiredArgsConstructor
public class DeliveryBatchesController {

    private final OrderService orderService;

    @GetMapping                                            // A14
    public List<DeliveryBatchResponse> list(
            @RequestParam
            @UrlDate
            @DateTimeFormat(iso = DateTimeFormat.ISO.DATE)
            String shippingDate
    ) {
        return orderService.findDeliveryBatches(LocalDate.parse(shippingDate));
    }
}

// Validator
@Constraint(validatedBy = UrlDateValidator.class)
@Target({PARAMETER, FIELD})
@Retention(RUNTIME)
@Documented
public @interface UrlDate {
    String message() default "{com.kdt.coffeprince.validation.UrlDate.message}";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}

```
-> 이후 유효성 검사를 통과하면 컨트롤러 내부에서 `LocalDate` 로 캐스팅 후 사용
