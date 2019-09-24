```java

import com.ccsa.sdi.containermanager.dto.ResultEnum;
import com.ccsa.sdi.containermanager.exception.AppException;
import com.ccsa.sdi.containermanager.util.crypto.digests.SHAUtils;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.codec.binary.Base64;
import org.apache.commons.lang3.StringUtils;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import javax.servlet.http.HttpServletRequest;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;

@Slf4j
@Component
public class SignatureUtils implements InitializingBean {

    private static final String SIGN_ATTRS = "sign_attrs";

    private static ObjectMapper objectMapper;
    private static HttpServletRequest httpServletRequest;

    @Autowired
    private ObjectMapper om;
    @Autowired
    private HttpServletRequest request;

    @Override
    public void afterPropertiesSet() {
        SignatureUtils.objectMapper = om;
        SignatureUtils.httpServletRequest = request;
    }

    public static String sign(Object obj) {
        Map map;
        try {
            map = objectMapper.readValue(objectMapper.writeValueAsString(obj), Map.class);
        } catch (IOException e) {
            log.warn("[sign] IOException, ex={}", e);
            throw new AppException(ResultEnum.SERVER_INTERNAL_ERROR);
        }
        return sign(map, (Map) httpServletRequest.getAttribute(SIGN_ATTRS));
    }

    public static String sign(Map<String, Object> map, Map<String, Object> signAttrs) {
        map.putAll(signAttrs);
        String signContent = getSignContent(map);
        return Base64.encodeBase64String(SHAUtils.SHA256(signContent.getBytes(StandardCharsets.UTF_8)));
    }

    public static boolean verify(Map<String, Object> params, Map<String, Object> signAttrs, String sign) {
        httpServletRequest.setAttribute(SIGN_ATTRS, signAttrs);

        return StringUtils.equals(sign, sign(params, signAttrs));
    }

    private static String getSignContent(Map<String, Object> sortedParams) {
        if (sortedParams == null) {
            return null;
        }
        StringBuffer content = new StringBuffer();
        List<String> keys = new ArrayList<>(sortedParams.keySet());
        Collections.sort(keys);
        int index = 0;
        for (int i = 0; i < keys.size(); i++) {
            String key = keys.get(i);
            Object value = sortedParams.get(key);
            if (value != null) {
                content.append((index == 0 ? "" : "&") + key + "=" + value);
                index++;
            }
        }
        return content.toString();
    }

    public static void main(String[] args) {
        String a = "2j4k2j342";
        byte[] bytes = SHAUtils.SHA256(a.getBytes());
        System.out.println(Base64.encodeBase64String(bytes).length());
    }

}
```