# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

- **Môn học:** SS04
- **Họ và tên:** Nguyễn Đăng Dương
- **Mã sinh viên:** PTIT-HN-092

---

## 1. Prompt thô ban đầu (kém hiệu quả)

> *"Tôi bị lỗi NullPointerException ở UserManager, sửa hộ tôi."*

**Vấn đề:**
- Quá ngắn, thiếu ngữ cảnh.
- Không cung cấp mã nguồn → AI phải suy đoán.
- Không cung cấp Stack Trace → AI không biết dòng nào lỗi.
- Không có ràng buộc về giải pháp → AI có thể đề xuất cách sửa phá vỡ OOP (public field).

---

## 2. Prompt tối ưu (áp dụng cấu trúc 5 thành phần)

````
Vai trò: Bạn là một chuyên gia gỡ lỗi Java (Java Debugger) với nhiều năm kinh nghiệm trong việc phân tích lỗi runtime và bảo toàn tính toàn vẹn của mã nguồn.

Ngữ cảnh: Tôi đang chạy thử nghiệm một lớp Java quản lý người dùng (UserManager) và gặp lỗi NullPointerException. Dưới đây là mã nguồn gây lỗi và Stack Trace thực tế:

Mã nguồn:
```java
import java.util.List;

public class UserManager {
    private List<String> users; // Lỗi: Danh sách chưa được khởi tạo (null)

    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}
```

Stack Trace:
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
     at UserManager.addUser(UserManager.java:7)
     at Main.main(Main.java:6)
```

Mục tiêu: Phân tích nguyên nhân gốc rễ (Root Cause) của lỗi NullPointerException và đề xuất cách sửa chữa an toàn nhất.

Ràng buộc:
1. Giải thích chi tiết root cause của lỗi.
2. Sửa lỗi bằng cách khởi tạo danh sách users là một ArrayList mới (new ArrayList<>()).
3. Không phá vỡ tính bao đóng (Encapsulation) của OOP: giữ field users là private, không tạo setter công khai.
4. Sử dụng Java 8+.

Định dạng đầu ra:
- Trình bày kết quả dưới dạng:
  1. Root Cause Analysis (phân tích nguyên nhân gốc rễ).
  2. Đề xuất giải pháp (Solution).
  3. Mã nguồn Java hoàn chỉnh đã sửa trong khối code markdown.
````

---

## 3. Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {
    private List<String> users;

    // Constructor khởi tạo danh sách users
    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }

    public List<String> getUsers() {
        // Trả về bản sao để bảo vệ tính bao đóng (Defensive Copy)
        return new ArrayList<>(users);
    }
}
```

### Root Cause Analysis

**Nguyên nhân gốc rễ:**
- Field `users` (kiểu `List<String>`) được khai báo nhưng **không được khởi tạo** giá trị mặc định.
- Trong Java, field của đối tượng không được khởi tạo tường minh sẽ nhận giá trị mặc định là `null` đối với kiểu tham chiếu (reference type).
- Khi phương thức `addUser()` gọi `users.add(user)`, JVM cố gắng gọi phương thức `.add()` trên một tham chiếu `null`, dẫn đến `NullPointerException`.

### Giải pháp

**Cách sửa an toàn nhất:** Khởi tạo `users` là một `ArrayList<>()` mới ngay tại điểm khai báo hoặc trong constructor.

```java
// Cách 1: Khởi tạo tại chỗ khai báo (khuyến nghị)
private List<String> users = new ArrayList<>();

// Cách 2: Khởi tạo trong constructor
public UserManager() {
    this.users = new ArrayList<>();
}
```

**Tại sao đây là cách an toàn nhất:**
1. ✅ **Giữ nguyên tính bao đóng (Encapsulation):** `users` vẫn là `private`, không có setter công khai.
2. ✅ **Khởi tạo đúng kiểu:** `ArrayList` là implement phổ biến và an toàn của `List`.
3. ✅ **Không phá vỡ OOP:** Không ai từ bên ngoài có thể can thiệp vào danh sách users.
4. ✅ **Defensive Copy trong getter:** Nếu cần getter, trả về bản sao để tránh lộ tham chiếu nội bộ.
