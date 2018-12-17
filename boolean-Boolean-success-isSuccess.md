- Summary
  - 在定义一个布尔类型的变量，尤其是一个给外部提供的接口返回值时，要使用`boolean success`来定义：
```java
public class BaseResponse {
    private boolean success;
    private String errorCode;
    private String errorMessage;
}

```