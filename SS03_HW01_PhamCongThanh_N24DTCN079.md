# BÀI TẬP SESSION 03 - BÀI 1: PHÂN TÍCH & LỰA CHỌN (ÁP DỤNG 5 THÀNH PHẦN PROMPT ĐỂ GIẢI QUYẾT NGHIỆP VỤ)

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

## 1. Đáp án lựa chọn

**Đáp án đúng nhất là: Phương án B.**

---

## 2. Phân tích chi tiết tại sao Phương án B tối ưu nhất

Phương án B áp dụng đầy đủ và chuẩn xác mô hình cấu trúc **5 thành phần cốt lõi** của một Prompt kỹ thuật nghiệp vụ chất lượng cao:

1. **Role (Vai trò):** 
   - *Thể hiện trong prompt:* "Hãy đóng vai trò là một Java Developer chuyên nghiệp."
   - *Vai trò:* Định vị tư duy cho AI, giúp mô hình truy xuất và sử dụng đúng văn cảnh chuyên môn, phong cách viết mã nguồn sạch (Clean Code), tuân thủ các quy chuẩn lập trình Java chuẩn mực (OOP, Design Patterns, Naming Conventions).

2. **Goal (Mục tiêu):**
   - *Thể hiện trong prompt:* "Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."
   - *Vai trò:* Xác định rõ ràng đầu ra hành động của AI: cần tạo ra một lớp cụ thể (`UserService`) và một phương thức cụ thể (`registerUser`), giúp AI tập trung thẳng vào nghiệp vụ, tránh sinh code lan man hoặc thừa thãi.

3. **Context (Bối cảnh):**
   - *Thể hiện trong prompt:* "Dự án sử dụng Spring Boot 3.x và Java 17."
   - *Vai trò:* Cung cấp thông tin nền tảng về công nghệ. Java 17 và Spring Boot 3.x có những thay đổi lớn về thư viện (ví dụ chuyển từ `javax` sang `jakarta`). Việc cung cấp bối cảnh này giúp AI sử dụng đúng cú pháp phiên bản mới, tránh import sai thư viện lỗi thời.

4. **Constraint (Ràng buộc):**
   - *Thể hiện trong prompt:* "Ràng buộc nghiệp vụ: Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."
   - *Vai trò:* Đây là phần quan trọng nhất trong nghiệp vụ. Ràng buộc cụ thể về tên hàm kiểm tra, tên ngoại lệ ném ra và việc sử dụng mã hóa giúp mã nguồn sinh ra tương thích 100% với hệ thống sẵn có mà không cần sửa đổi thủ công.

5. **Format (Định dạng đầu ra):**
   - *Thể hiện trong prompt:* "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."
   - *Vai trò:* Chỉ định định dạng phản hồi (markdown code block) và ngôn ngữ chú thích, đảm bảo đầu ra dễ đọc, dễ tích hợp trực tiếp vào dự án.

---

## 3. Phân tích tại sao các phương án còn lại chưa đạt chuẩn

### Phương án A
*Prompt: "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."*
- **Các thành phần bị thiếu:**
  - **Role:** Thiếu thiết lập vai trò lập trình viên chuyên nghiệp.
  - **Context:** Thiếu thông tin phiên bản (Java 17, Spring Boot 3.x).
  - **Constraint:** Rất mơ hồ. Không chỉ định tên phương thức kiểm tra trùng (`existsByEmail`), không chỉ định sử dụng `PasswordEncoder` hay cơ chế mã hóa nào khác, không chỉ định ném ngoại lệ tùy chỉnh `DuplicateEmailException`.
  - **Format:** Không yêu cầu ngôn ngữ hay cách cấu trúc chú thích.
- **Hệ quả tương ứng:** AI sẽ tự động sinh code theo phiên bản mặc định tùy ý của nó (có thể lỗi thời), tự định nghĩa ra các hàm kiểm tra email bằng các cách phi thực tế, tự ném các ngoại lệ có sẵn như `RuntimeException` hoặc `IllegalArgumentException`, và phản hồi có thể thiếu chú thích hoặc chú thích bằng tiếng Anh.

### Phương án C
*Prompt: "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."*
- **Các thành phần bị thiếu:**
  - **Role:** Thiếu thiết lập vai trò của AI.
  - **Context:** Thiếu thông tin phiên bản ngôn ngữ và nền tảng (Java 17, Spring Boot 3.x).
  - **Constraint:** Thiếu chi tiết về cơ chế mã hóa mật khẩu (không nhắc tới `PasswordEncoder`), thiếu phương thức tương tác với database (`existsByEmail`).
  - **Format:** Định dạng chỉ yêu cầu chung chung là "code Java", thiếu chỉ dẫn về chú thích tiếng Việt.
- **Hệ quả tương ứng:** AI có thể quên mã hóa mật khẩu người dùng (vi phạm an toàn thông tin), viết sai logic kiểm tra cơ sở dữ liệu và mã nguồn không có chú thích hướng dẫn bằng tiếng Việt, khiến nhà phát triển mất thời gian đọc hiểu và chỉnh sửa lại.

---

## 4. Đoạn mã Java Spring Boot Service do AI sinh ra dựa trên Prompt B

Dưới đây là mã nguồn Service chuẩn hóa đáp ứng trọn vẹn yêu cầu nghiệp vụ:

```java
package session3.bai1;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/**
 * Lớp dịch vụ UserService xử lý các nghiệp vụ liên quan đến tài khoản người dùng.
 * Đóng vai trò lớp nghiệp vụ (Service Layer) trong mô hình Spring Boot.
 */
@Service
public class UserService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    /**
     * Khởi tạo UserService thông qua Constructor Injection (khuyên dùng trong Spring).
     */
    @Autowired
    public UserService(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    /**
     * Xử lý nghiệp vụ đăng ký người dùng mới.
     * 
     * @param registrationDto Đối tượng chứa thông tin đăng ký của người dùng.
     * @return Đối tượng User đã được lưu thành công vào cơ sở dữ liệu.
     * @throws DuplicateEmailException nếu email đăng ký đã tồn tại trong hệ thống.
     */
    @Transactional
    public User registerUser(UserRegistrationDto registrationDto) {
        // Bước 1: Kiểm tra trùng lặp email thông qua UserRepository
        // Sử dụng phương thức existsByEmail đã được định nghĩa trong repository
        boolean isEmailExists = userRepository.existsByEmail(registrationDto.getEmail());
        
        if (isEmailExists) {
            // Bước 2: Nếu email đã tồn tại, ném ra ngoại lệ DuplicateEmailException tùy chỉnh
            throw new DuplicateEmailException("Đăng ký thất bại: Email " + registrationDto.getEmail() + " đã tồn tại trên hệ thống!");
        }

        // Bước 3: Khởi tạo thực thể User mới để chuẩn bị lưu trữ
        User newUser = new User();
        newUser.setUsername(registrationDto.getUsername());
        newUser.setEmail(registrationDto.getEmail());

        // Bước 4: Mã hóa mật khẩu an toàn sử dụng PasswordEncoder trước khi lưu
        String encodedPassword = passwordEncoder.encode(registrationDto.getPassword());
        newUser.setPassword(encodedPassword);

        // Bước 5: Lưu thông tin người dùng vào Cơ sở dữ liệu và trả về kết quả
        return userRepository.save(newUser);
    }
}
```
