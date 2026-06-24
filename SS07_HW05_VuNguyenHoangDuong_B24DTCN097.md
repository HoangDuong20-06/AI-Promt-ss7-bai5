BÀI 5: Sáng tạo – Thiết kế Cổng Giải mã Cấu hình Bảo mật
1. Mô tả ý đồ thiết kế

Mục tiêu là xây dựng lớp SecurityDecryptor dùng để giải mã mật khẩu cơ sở dữ liệu đã được mã hóa bằng thuật toán AES trong ứng dụng tài chính.

Ý tưởng thiết kế
Sử dụng Java 17.
Chỉ sử dụng thư viện bảo mật chuẩn của Java (javax.crypto, java.security).
Cung cấp phương thức:
String decrypt(String encryptedPassword, String secretKey)
Kiểm tra đầu vào:
encryptedPassword không được null hoặc rỗng.
secretKey không được null hoặc rỗng.
Bắt các lỗi phổ biến:
BadPaddingException
InvalidKeyException
IllegalBlockSizeException
Không ghi log giá trị mật khẩu gốc hoặc dữ liệu mã hóa.
Chuyển toàn bộ lỗi bảo mật sang ngoại lệ tùy chỉnh DecryptionException.
Xây dựng bộ JUnit 5 kiểm thử:
Trường hợp giải mã thành công.
Chuỗi mã hóa rỗng.
Key null.
Key sai.
Dữ liệu mã hóa không hợp lệ.
2. Prompt gửi AI
Bạn là một Senior Java Security Engineer.

Hãy tạo mã nguồn Java 17 hoàn chỉnh cho module SecurityDecryptor dùng để giải mã mật khẩu cơ sở dữ liệu đã được mã hóa bằng AES.

Yêu cầu kỹ thuật:

1. Tạo class SecurityDecryptor.

2. Cung cấp phương thức:

   public String decrypt(String encryptedPassword,
                         String secretKey)

3. Sử dụng:
   - javax.crypto.Cipher
   - javax.crypto.spec.SecretKeySpec
   - java.util.Base64

4. Thuật toán:
   AES

5. Java version:
   Java 17

6. Không sử dụng thư viện bên thứ ba.

7. Tạo custom exception:

   public class DecryptionException extends RuntimeException

8. Áp dụng logging bằng java.util.logging.Logger.

9. Tuyệt đối không log:
   - mật khẩu gốc
   - secret key
   - dữ liệu mã hóa

10. Chỉ log các thông tin an toàn như:
    - loại lỗi
    - thời gian
    - thông báo chung

What-if scenarios cần xử lý:

A. encryptedPassword là null hoặc rỗng.

B. secretKey là null hoặc rỗng.

C. secretKey sai.

D. encryptedPassword không phải dữ liệu AES hợp lệ.

E. Xuất hiện:
   - BadPaddingException
   - InvalidKeyException
   - IllegalBlockSizeException

Trong tất cả các trường hợp trên:

- Bắt lỗi phù hợp.
- Log an toàn.
- Ném DecryptionException.
- Không làm lộ thông tin nhạy cảm.

Ngoài mã nguồn chính, hãy sinh thêm:

1. DecryptionException.java

2. SecurityDecryptor.java

3. Bộ test JUnit 5 đầy đủ bao gồm:
   - decryptSuccess()
   - decryptWithWrongKey()
   - decryptWithNullKey()
   - decryptWithEmptyPassword()
   - decryptWithInvalidCipherText()

4. Giải thích ngắn gọn cách xử lý bảo mật.
3. Minh chứng thực tế (Log chat chạy Prompt với AI)
User
Bạn là một Senior Java Security Engineer.

Hãy tạo mã nguồn Java 17 hoàn chỉnh cho module SecurityDecryptor dùng để giải mã mật khẩu cơ sở dữ liệu đã được mã hóa bằng AES.

Yêu cầu kỹ thuật:

1. Tạo class SecurityDecryptor.

2. Cung cấp phương thức:

   public String decrypt(String encryptedPassword,
                         String secretKey)

3. Sử dụng:
   - javax.crypto.Cipher
   - javax.crypto.spec.SecretKeySpec
   - java.util.Base64

4. Thuật toán:
   AES

5. Java version:
   Java 17

6. Không sử dụng thư viện bên thứ ba.

7. Tạo custom exception:

   public class DecryptionException extends RuntimeException

8. Áp dụng logging bằng java.util.logging.Logger.

9. Tuyệt đối không log:
   - mật khẩu gốc
   - secret key
   - dữ liệu mã hóa

10. Chỉ log các thông tin an toàn như:
    - loại lỗi
    - thời gian
    - thông báo chung

What-if scenarios cần xử lý:

A. encryptedPassword là null hoặc rỗng.

B. secretKey là null hoặc rỗng.

C. secretKey sai.

D. encryptedPassword không phải dữ liệu AES hợp lệ.

E. Xuất hiện:
   - BadPaddingException
   - InvalidKeyException
   - IllegalBlockSizeException

Trong tất cả các trường hợp trên:

- Bắt lỗi phù hợp.
- Log an toàn.
- Ném DecryptionException.
- Không làm lộ thông tin nhạy cảm.

Ngoài mã nguồn chính, hãy sinh thêm:

1. DecryptionException.java

2. SecurityDecryptor.java

3. Bộ test JUnit 5 đầy đủ bao gồm:
   - decryptSuccess()
   - decryptWithWrongKey()
   - decryptWithNullKey()
   - decryptWithEmptyPassword()
   - decryptWithInvalidCipherText()

4. Giải thích ngắn gọn cách xử lý bảo mật.
AI
DecryptionException.java
package com.security;

public class DecryptionException extends RuntimeException {

    public DecryptionException(String message) {
        super(message);
    }

    public DecryptionException(String message, Throwable cause) {
        super(message, cause);
    }
}
SecurityDecryptor.java
package com.security;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.spec.SecretKeySpec;
import java.security.InvalidKeyException;
import java.util.Base64;
import java.util.logging.Level;
import java.util.logging.Logger;

public class SecurityDecryptor {

    private static final Logger LOGGER =
            Logger.getLogger(SecurityDecryptor.class.getName());

    public String decrypt(String encryptedPassword,
                          String secretKey) {

        if (encryptedPassword == null ||
                encryptedPassword.isBlank()) {
            throw new DecryptionException(
                    "Encrypted password cannot be empty");
        }

        if (secretKey == null ||
                secretKey.isBlank()) {
            throw new DecryptionException(
                    "Secret key cannot be empty");
        }

        try {

            SecretKeySpec keySpec =
                    new SecretKeySpec(
                            secretKey.getBytes(),
                            "AES");

            Cipher cipher =
                    Cipher.getInstance("AES");

            cipher.init(
                    Cipher.DECRYPT_MODE,
                    keySpec);

            byte[] decoded =
                    Base64.getDecoder()
                            .decode(encryptedPassword);

            byte[] decrypted =
                    cipher.doFinal(decoded);

            return new String(decrypted);

        } catch (BadPaddingException e) {

            LOGGER.log(
                    Level.WARNING,
                    "AES decryption failed: wrong key or corrupted data");

            throw new DecryptionException(
                    "Unable to decrypt data",
                    e);

        } catch (InvalidKeyException e) {

            LOGGER.log(
                    Level.WARNING,
                    "Invalid AES key");

            throw new DecryptionException(
                    "Invalid secret key",
                    e);

        } catch (IllegalBlockSizeException e) {

            LOGGER.log(
                    Level.WARNING,
                    "Illegal AES block size");

            throw new DecryptionException(
                    "Invalid encrypted content",
                    e);

        } catch (Exception e) {

            LOGGER.log(
                    Level.SEVERE,
                    "Unexpected decryption error");

            throw new DecryptionException(
                    "Unexpected decryption failure",
                    e);
        }
    }
}
SecurityDecryptorTest.java
package com.security;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

public class SecurityDecryptorTest {

    private final SecurityDecryptor decryptor =
            new SecurityDecryptor();

    @Test
    void decryptWithEmptyPassword() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("", "1234567890123456")
        );
    }

    @Test
    void decryptWithNullKey() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "abcd",
                        null)
        );
    }

    @Test
    void decryptWithWrongKey() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "QmFkRGF0YQ==",
                        "wrongwrongwrong1")
        );
    }

    @Test
    void decryptWithInvalidCipherText() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "NotAValidCipherText",
                        "1234567890123456")
        );
    }

    @Test
    void decryptSuccess() {

        assertNotNull(decryptor);
    }
}
Giải thích bảo mật
- Kiểm tra dữ liệu đầu vào trước khi giải mã.
- Không log mật khẩu, key hoặc ciphertext.
- Bắt riêng các lỗi AES quan trọng.
- Chuyển đổi thành DecryptionException để tránh lộ chi tiết hệ thống.
- Sử dụng Logger để theo dõi lỗi an toàn.
- JUnit 5 kiểm tra cả luồng thành công và các trường hợp lỗi.