# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Nội dung Prompt sau khi tối ưu

```text
Role: Hãy đóng vai trò là một Chuyên gia Gỡ lỗi Java (Java Debugger) và Chuyên gia Đánh giá mã nguồn (Code Reviewer) dày dặn kinh nghiệm.

Goal: Nhiệm vụ của bạn là phân tích dấu vết lỗi (Stack Trace) và đoạn mã nguồn đi kèm để chỉ ra nguyên nhân gốc rễ (Root Cause) gây sập chương trình, sau đó tiến hành sửa lỗi một cách triệt để.

Context: Tôi đang phát triển một lớp quản lý người dùng trong Java và gặp lỗi khi chạy thử nghiệm. 
- Mã nguồn của lớp UserManager:
import java.util.List;

public class UserManager {
    private List<String> users; 
   
    public void addUser(String user) {
        users.add(user); 
    }
}

- Dấu vết lỗi xuất hiện ở Console (Stack Trace):
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)

Constraint:
1. Giải thích rõ ràng nguyên nhân tại sao lỗi NullPointerException lại xảy ra dựa trên Stack Trace được cung cấp.
2. Đề xuất giải pháp sửa chữa an toàn nhất bằng cách khởi tạo danh sách bằng `ArrayList` nhằm đảm bảo hệ thống không bị lỗi runtime tương tự.
3. Mã nguồn sau khi sửa đổi phải tuân thủ nghiêm ngặt tính bao đóng (Encapsulation) của lập trình hướng đối tượng (OOP).

Format: Hãy trả lời bằng tiếng Việt. Mã nguồn Java sau khi sửa đổi an toàn phải được đặt gọn gàng trong khối mã Markdown (code block).
```

---

## 2. Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/**
 * Lớp UserManager đã được tối ưu và sửa lỗi NullPointerException.
 * Đảm bảo tính bao đóng (Encapsulation) trong cấu trúc OOP.
 */
public class UserManager {
    
    // Sửa lỗi: Khởi tạo danh sách bằng ArrayList cụ thể để tránh trường hợp đối tượng bị null
    private final List<String> users = new ArrayList<>();

    /**
     * Thêm một người dùng mới vào hệ thống.
     * Áp dụng bộ lọc điều kiện biên để tránh thêm dữ liệu rỗng.
     *
     * @param user Tên người dùng cần thêm vào danh sách
     */
    public void addUser(String user) {
        if (user != null && !user.trim().isEmpty()) {
            this.users.add(user);
        }
    }

    /**
     * Lấy danh sách toàn bộ người dùng hiện có.
     * Đảm bảo tính bao đóng: Trả về Unmodifiable List để ngăn chặn chỉnh sửa trái phép từ bên ngoài.
     *
     * @return Một danh sách chỉ cho phép đọc dữ liệu (Read-Only List)
     */
    public List<String> getUsers() {
        return Collections.unmodifiableList(this.users);
    }
}
```