- [Hibernate Validator](http://docs.jboss.org/hibernate/validator-backup/4.3/reference/zh-CN/html/validator-customconstraints.html)

- code

BaseValidator
```java
import javax.validation.ConstraintValidatorContext;

public abstract class BaseValidator {
    protected ResultEnum resultEnum;

    protected void setValidationErrorMessage(ConstraintValidatorContext context, String tpl) {
        context.disableDefaultConstraintViolation();
        context.buildConstraintViolationWithTemplate(tpl).addConstraintViolation();
    }

    protected void setValidationErrorMessage(ConstraintValidatorContext context) {
        setValidationErrorMessage(context, resultEnum.getCode());
    }
}
```
NotNull
```java
@Documented
@Constraint(validatedBy = NotNullValidator.class)
@Target({METHOD, FIELD, ANNOTATION_TYPE, CONSTRUCTOR, PARAMETER})
@Retention(RUNTIME)
public @interface NotNull {

    ResultEnum value() default ResultEnum.ERROR_HTTP_PARSE_BODY;

    String message() default "{error.param.default}";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```
NotNullValidator
```java
public class NotNullValidator extends BaseValidator implements ConstraintValidator<NotNull, Object> {

    @Override
    public void initialize(NotNull constraint) {
        resultEnum = constraint.value();
    }

    @Override
    public boolean isValid(Object value, ConstraintValidatorContext context) {
        if (Objects.isNull(value)) {
            setValidationErrorMessage(context);
            return false;
        }

        return true;
    }
}
```
Msisdn
```java
@Documented
@Constraint(validatedBy = MsisdnValidator.class)
@Target({METHOD, FIELD, ANNOTATION_TYPE, CONSTRUCTOR, PARAMETER})
@Retention(RUNTIME)
public @interface Msisdn {

    ResultEnum value() default ResultEnum.ERROR_PARAM_FORMAT_MSISDN;

    String message() default "{error.param.default}";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```
MsisdnValidator
```java
public class MsisdnValidator extends BaseValidator implements ConstraintValidator<Msisdn, CharSequence> {
    private static final String REGEX
            = "^((13[0-9])|(14[0-9])|(15[0-9])|(16[0-9])|(17[0-9])|(18[0-9])|(19[0-9]))\\d{8}$";
    private static final Pattern PATTERN = Pattern.compile(REGEX);

    @Override
    public void initialize(Msisdn constraint) {
        resultEnum = constraint.value();
    }

    @Override
    public boolean isValid(CharSequence value, ConstraintValidatorContext context) {
        // 根据Bean Validation中所推荐的做法, 我们认为null是合法的值. 如果null对于这个元素来说是不合法的话,那么它应该使用@NotNull来标注.
        if (Objects.isNull(value)) {
            return true;
        }

        if (!PATTERN.matcher(value).matches()) {
            setValidationErrorMessage(context);
            return false;
        }
        return true;
    }
}
```
ResultEnum
```java
public enum ResultEnum {
    SUCCESS("0000000", "ok"),
    ERROR_HTTP_PARSE_BODY("0100400", "error params"),
    ERROR_HTTP_UNAUTHORIZED("0100401", "Unauthorized"),
    ERROR_HTTP_PATH_NOT_FOUND("0100404", "Not Found"),
    ERROR_HTTP_METHOD_NOT_ALLOWED("0100405", "Method Not Allowed"),
    ERROR_HTTP_CONTENT_TYPE("0100415", "Unsupported Media Type"),
    SERVER_INTERNAL_ERROR("0100500", "Internal Server Error"),

    // 0101001 参数空(@code null)
    ERROR_PARAM_NULL_MSISDN("0101001", "参数msisdn为空"),
    // 0102001 参数格式
    ERROR_PARAM_FORMAT_MSISDN("0102001", "参数msisdn格式错误"),

    // 0201001 业务

    // 0202001 xxservice
    ;

    private String code;
    private String message;

    ResultEnum(String code, String message) {
        this.code = code;
        this.message = message;
    }

    public static ResultEnum getResultEnum(String code) {
        for (ResultEnum resultEnum : values()) {
            if (resultEnum.getCode().equals(code)) {
                return resultEnum;
            }
        }
        return null;
    }

    public String getCode() {
        return code;
    }

    public String getMessage() {
        return message;
    }

    @Override
    public String toString() {
        return ToStringBuilder.reflectionToString(this, ToStringStyle.JSON_STYLE);
    }
}
```
TestDTO
```java
public class TestDTO {
    @NotNull(ResultEnum.ERROR_PARAM_NULL_MSISDN)
    @Msisdn
    private String msisdn;

    public String getMsisdn() {
        return msisdn;
    }

    public void setMsisdn(String msisdn) {
        this.msisdn = msisdn;
    }

    @Override
    public String toString() {
        return ToStringBuilder.reflectionToString(this, ToStringStyle.JSON_STYLE);
    }
}
```
TestController
```java
    @PostMapping(value = "/t1")
    public ResultRes t1(@Validated @RequestBody TestDTO testDTO) {
        return ResultUtil.success();
    }
```