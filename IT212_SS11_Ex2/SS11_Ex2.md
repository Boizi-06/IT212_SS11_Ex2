**Thông tin sinh viên:**
- Họ và tên: Phùng Quang Tiến
- Mã sinh viên: B24DTCN159
- Lớp: CNTT2

---

# BÀI 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

### 1. Phân tích lỗ hổng của prompt thô sơ hiện tại

Prompt của thực tập sinh (*"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"*) mắc phải các lỗi cơ bản sau, dẫn đến việc AI trả về kết quả kém chất lượng:
* **Thiếu Ngữ cảnh (Context Zero):** AI không biết đoạn code thuộc dự án nào, lĩnh vực gì (E-commerce, Banking, hay Logistics). Do đó, nó sẽ đoán mò ý nghĩa của các biến `a`, `b`, `c` theo hướng toán học khô khan thay vì ngôn ngữ nghiệp vụ.
* **Thiếu Từ điển dữ liệu (Data Mapping):** Không cung cấp quy tắc ánh xạ (b=1 là Silver, b=2 là Gold...), AI sẽ không thể giải thích đúng logic chiết khấu đằng sau các con số Hardcode.
* **Không xác định Vai trò (Role) và Định dạng (Format):** AI không được đóng vai một Senior Developer, dẫn đến văn phong giải thích lủng củng. Hơn nữa, việc không quy định định dạng đầu ra khiến AI có thể viết comment theo kiểu Python (dùng `#`) hoặc viết giải thích tràn lan bên ngoài thay vì đóng gói gọn gàng thành Javadoc chuyên nghiệp.

### 2. Nội dung Prompt tối ưu mới

Dưới đây là Prompt được thiết kế lại, áp dụng cấu trúc 5 thành phần (Role, Goal, Context, Constraints, Format) để bắt ép AI phải dịch ngược code một cách chính xác nhất:

> **[Role]** Hãy đóng vai trò là một Senior Java Tech Lead am hiểu sâu về nghiệp vụ E-commerce.
> **[Context]** Tôi có một đoạn code Java legacy tính toán chiết khấu đơn hàng (hàm `cD`) do người cũ để lại. Các biến bị đặt tên tối nghĩa (`a, b, c`) và không có tài liệu. 
> Từ điển dữ liệu được ánh xạ như sau: 
> - Biến `a`: Tổng giá trị đơn hàng (Original Amount).
> - Biến `b`: Hạng thành viên của khách hàng (Tier). Trong đó: `1` là hạng Silver, `2` là hạng Gold.
> - Biến `c`: Cờ (boolean) xác nhận khách hàng có áp dụng voucher Freeship hay không.
> **[Goal]** Nhiệm vụ của bạn là dịch ngược logic hàm này, giải nghĩa nghiệp vụ và thêm Javadoc/Comment chuẩn để hỗ trợ team duy trì mã nguồn.
> **[Constraints]** > 1. Giữ nguyên cấu trúc code và tên biến gốc (không refactor đổi tên biến) để tránh regression bug.
> 2. Viết Javadoc chuẩn xác ở đầu hàm, giải thích chi tiết ý nghĩa các tham số `a, b, c` dựa trên từ điển dữ liệu đã cho và mô tả giá trị trả về.
> 3. Thêm inline comment (//) vào các dòng lệnh rẽ nhánh (`if-else`) để giải thích cụ thể logic tính tiền (ví dụ: Giảm bao nhiêu % cho hạng Gold, trừ bao nhiêu tiền cho Freeship).
> **[Format]** Trình bày ngắn gọn logic nghiệp vụ bằng một đoạn văn tiếng Việt, sau đó cung cấp đoạn mã Java hoàn chỉnh chứa Javadoc và comments (nằm trong một khối code block).
> 
> **[Mã nguồn đầu vào]**
> ```java
> public double cD(double a, int b, boolean c) {
>     double r = a;
>     if (b == 1) {
>         r = a * 0.95;
>     } else if (b == 2) {
>         r = a * 0.90;
>     }
>     if (c) {
>         r = r - 15000;
>     }
>     return r > 0 ? r : 0;
> }
> ```

### 3. Kết quả đầu ra do AI sinh ra (Chạy thực tế)

*Dưới đây là kết quả AI trả về khi nhận được Prompt tối ưu:*

**Giải thích logic nghiệp vụ:**
Hàm này thực hiện tính toán số tiền cuối cùng khách hàng phải trả dựa trên 2 chính sách ưu đãi: 
1. **Chiết khấu theo hạng thành viên:** Khách hàng hạng Silver (b=1) được giảm 5% tổng đơn, khách hàng hạng Gold (b=2) được giảm 10% tổng đơn.
2. **Khuyến mãi vận chuyển:** Nếu khách có áp dụng voucher Freeship (c=true), đơn hàng sẽ được trừ thẳng 15,000 VNĐ.
Cuối cùng, hệ thống có cơ chế bảo vệ chống số tiền âm (nếu số tiền chiết khấu lớn hơn giá trị đơn hàng, hệ thống sẽ trả về 0).

**Mã nguồn Java (Kèm Javadoc và Inline Comments):**

```java
/**
 * Tính toán số tiền thanh toán cuối cùng của đơn hàng sau khi áp dụng chiết khấu hạng thành viên và voucher miễn phí vận chuyển.
 * * @param a Tổng giá trị đơn hàng ban đầu (Original Amount).
 * @param b Hạng thành viên của khách hàng (1: Hạng Silver, 2: Hạng Gold, Khác: Hạng thường không được chiết khấu).
 * @param c Trạng thái áp dụng voucher Freeship (true: Có áp dụng, false: Không áp dụng).
 * @return Số tiền cuối cùng khách hàng cần thanh toán (Luôn đảm bảo >= 0).
 */
public double cD(double a, int b, boolean c) {
    double r = a; // Khởi tạo số tiền phải thanh toán bằng với giá gốc
    
    // Xử lý chiết khấu dựa trên hạng thành viên
    if (b == 1) {
        // Hạng Silver (b=1): Giảm 5% giá trị đơn hàng (Thanh toán 95%)
        r = a * 0.95;
    } else if (b == 2) {
        // Hạng Gold (b=2): Giảm 10% giá trị đơn hàng (Thanh toán 90%)
        r = a * 0.90;
    }
    
    // Xử lý khuyến mãi miễn phí vận chuyển
    if (c) {
        // Có voucher Freeship (c=true): Trừ thẳng 15,000 VNĐ vào tổng tiền
        r = r - 15000;
    }
    
    // Chống âm tiền: Nếu sau khi trừ chiết khấu mà tổng tiền < 0, trả về 0 để tránh lỗi nghiệp vụ
    return r > 0 ? r : 0;
}