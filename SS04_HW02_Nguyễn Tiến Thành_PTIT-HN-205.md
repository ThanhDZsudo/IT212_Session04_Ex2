## BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

### 1. Ý tưởng/Yêu cầu thiết kế prompt:

Áp dụng bộ khung 5 thành phần (Role - Goal - Context - Constraint - Format) để cấu trúc lại câu lệnh. Chúng ta đưa
nguyên bản Stack Trace và mã nguồn lỗi vào làm Ngữ cảnh, thiết lập Ràng buộc nghiêm ngặt để AI không chỉ sửa lỗi cơ bản
mà còn phải giữ vững nguyên lý Đóng gói (Encapsulation) của Hướng đối tượng (OOP).

* **Nội dung Prompt sau khi tối ưu:**

> "Hãy đóng vai trò là một Chuyên gia gỡ lỗi Java Senior (Java Debugger Expert). Tôi đang chạy thử nghiệm hệ thống và
> gặp lỗi sập chương trình đột ngột. Dưới đây là thông tin chi tiết về mã nguồn và dấu vết lỗi (Stack Trace) 
> thu được từ
> màn hình console:
>
> [Mã nguồn Java]:
> import java.util.List;
> public class UserManager {
> private List<String> users;
> public void addUser(String user) {
> users.add(user);
> }
> }
>
> [Stack Trace Console]:
> Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "
> this.users" is null
> at UserManager.addUser(UserManager.java:7)
> at Main.main(Main.java:6)
>
> Nhiệm vụ của bạn là:
> 1. Phân tích giải nghĩa cụ thể Stack Trace trên để chỉ ra nguyên nhân gốc rễ (Root Cause) dẫn đến lỗi tại dòng số 7.
> 2. Sửa lại mã nguồn trên sao cho an toàn nhất (khởi tạo danh sách bằng cụm triển khai ArrayList phù hợp).
> 3. Ràng buộc nghiêm ngặt: Giải pháp sửa đổi phải tuân thủ và bảo toàn tính bao đóng (Encapsulation) của lập trình
     hướng đối tượng OOP (giữ thuộc tính private, cung cấp phương thức truy xuất danh sách an toàn nếu cần).
>
> Định dạng đầu ra: Hãy trình bày rõ ràng từng phần giải phân tích lỗi và khối code Java hoàn chỉnh đã sửa đổi."

---

### 2. Minh chứng lịch sử trò chuyện (Text Block):

```text
[BẠN]:
(Đã gửi nội dung câu Prompt tối ưu kèm mã nguồn và log lỗi ở trên)

[AI]:
Chào bạn, tôi đã tiếp nhận mã nguồn và phân tích Stack Trace hệ thống cung cấp. Dưới đây là báo cáo phân tích lỗi 
và giải pháp khắc phục an toàn tuân thủ chuẩn OOP:

Phần 1: Giải nghĩa Stack Trace & Nguyên nhân gốc rễ (Root Cause)
- Nhìn vào dòng log: `at UserManager.addUser(UserManager.java:7)`, lỗi xảy ra ngay tại phương thức `addUser` 
ở dòng số 7 trong tệp `UserManager.java`.
- Thông báo lỗi chi tiết: `Cannot invoke "java.util.List.add(Object)" because "this.users" is null`. 
- Nguyên nhân gốc rễ: Trong lớp `UserManager`, bạn mới chỉ khai báo tham chiếu interface `private List<String> users;
` mà chưa hề cấp phát vùng nhớ thực tế (khởi tạo đối tượng cụ thể) cho nó. Do đó, giá trị mặc định của biến `users` 
là `null`. Khi phương thức `addUser()` được gọi và thực thi lệnh `users.add(user)`, chương trình cố gắng truy cập vào 
một vùng nhớ chưa tồn tại, dẫn đến việc JVM ném ra ngoại lệ `NullPointerException` (NPE) làm sập hệ thống.

Phần 2: Mã nguồn Java hoàn chỉnh đã được sửa đổi an toàn chuẩn OOP

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class UserManager {
    // BẢO MẬT & ĐÓNG GÓI: Khởi tạo ngay danh sách bằng ArrayList để tránh lỗi NullPointerException
    private final List<String> users = new ArrayList<>();

    /**
     * Phương thức thêm người dùng mới an toàn
     */
    public void addUser(String user) {
        // Kiểm tra điều kiện biên đầu vào để bảo vệ dữ liệu nội bộ
        if (user == null || user.trim().isEmpty()) {
            throw new IllegalArgumentException("Tên người dùng hợp lệ không được null hoặc rỗng.");
        }
        this.users.add(user);
    }

    /**
     * Phương thức lấy danh sách người dùng bảo toàn tính Đóng gói (Encapsulation)
     * Sử dụng unmodifiableList để ngăn chặn bên ngoài tự ý thay đổi cấu trúc mảng bên trong
     */
    public List<String> getUsers() {
        return Collections.unmodifiableList(this.users);
    }
}

Ưu điểm của giải pháp sửa đổi trên:
1. Triệt tiêu hoàn toàn lỗi NullPointerException nhờ cơ chế gán khởi tạo mặc định bằng `new ArrayList<>()` kèm từ khóa 
`final` để đảm bảo tham chiếu mảng không bị gán lại sang giá trị null ở nơi khác.
2. Bảo toàn tính bao đóng (Encapsulation): Thuộc tính `users` vẫn được giữ ở phạm vi `private`. Đồng thời phương thức 
`getUsers()` trả về một `unmodifiableList`. Điều này ngăn không cho các lớp bên ngoài thực hiện các thao tác phá vỡ 
đóng gói như `userManager.getUsers().clear()`, giữ cho dữ liệu nội bộ của lớp luôn toàn vẹn và an toàn tuyệt đối.