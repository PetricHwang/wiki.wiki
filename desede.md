## Bouncy Castle源码
  - https://github.com/bcgit/bc-java/tree/master/core/src/test/java/org/bouncycastle/crypto/test
## 参考网址
  - https://www.programcreek.com/java-api-examples/index.php?api=org.bouncycastle.crypto.generators.DESedeKeyGenerator
  - https://www.programcreek.com/java-api-examples/?code=oneops/oneops/oneops-master/cmsdal/src/main/java/com/oneops/cms/crypto/CmsCryptoDES.java#
  - https://www.go4expert.com/articles/bouncy-castle-net-implementation-triple-t24829/
  - https://hk.saowen.com/a/69707b0f2e44b11869c722672979f23a1642cc303958001e04ec5bf923878a8a

## code
```java
import org.apache.commons.codec.DecoderException;
import org.apache.commons.codec.binary.Base64;
import org.apache.commons.codec.binary.Hex;
import org.bouncycastle.crypto.BufferedBlockCipher;
import org.bouncycastle.crypto.InvalidCipherTextException;
import org.bouncycastle.crypto.KeyGenerationParameters;
import org.bouncycastle.crypto.engines.DESedeEngine;
import org.bouncycastle.crypto.generators.DESedeKeyGenerator;
import org.bouncycastle.crypto.paddings.PaddedBufferedBlockCipher;
import org.bouncycastle.crypto.params.DESedeParameters;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.nio.charset.StandardCharsets;
import java.security.SecureRandom;

/**
 * 3DES
 */
public class DESedeUtils {
    private static final Logger logger = LoggerFactory.getLogger(DESedeUtils.class);

    private DESedeUtils() {
    }

    /**
     * 生成密钥
     *
     * @return
     */
    public static byte[] generateKey() {
        DESedeKeyGenerator keyGenerator = new DESedeKeyGenerator();
        KeyGenerationParameters parameters = new KeyGenerationParameters(
                new SecureRandom(),
                DESedeParameters.DES_EDE_KEY_LENGTH * 8);
        keyGenerator.init(parameters);
        return keyGenerator.generateKey();
    }

    /**
     * 加密、解密
     *
     * @param encrypt
     * @param key
     * @param data
     * @return
     */
    public static byte[] cryptECB(boolean encrypt, byte[] key, byte[] data) {

        DESedeEngine engine = new DESedeEngine();
        BufferedBlockCipher cipher = new PaddedBufferedBlockCipher(engine);
        cipher.init(encrypt, new DESedeParameters(key));
        byte[] out = new byte[cipher.getOutputSize(data.length)];
        int len = cipher.processBytes(data, 0, data.length, out, 0);
        try {
            cipher.doFinal(out, len);
        } catch (InvalidCipherTextException e) {
            logger.error("[cryptECB] InvalidCipherTextException, ex={}", e.getMessage());

        }
        return out;
    }

    public static void main(String[] args) throws DecoderException {
        String key = Hex.encodeHexString(DESedeUtils.generateKey());
        System.out.println(Base64.encodeBase64String(Hex.decodeHex(key)));

        byte[] pass = Hex.decodeHex(key);
        byte[] data = "快递单sdfsdfh1213世界sfsdf".getBytes(StandardCharsets.UTF_8);

        byte[] encrypt = cryptECB(true, pass, data);
        System.out.println(Base64.encodeBase64String(encrypt));
        System.out.println(Hex.encodeHexString(encrypt));

        byte[] decrypt = cryptECB(false, pass, encrypt);
        System.out.println(new String(decrypt, StandardCharsets.UTF_8));
    }

}
```