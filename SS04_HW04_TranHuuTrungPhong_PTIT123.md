## BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

### 1. Đáp án lựa chọn
**Phương án B** là phương án phản hồi tối ưu nhất để thực hiện quy trình *Iterative Prompting* (Prompt lặp và tinh chỉnh) nhằm cải tiến thuật toán.

---

### 2. Giải thích lý do lựa chọn dựa trên thông số thuật toán và ràng buộc kỹ thuật
Phương án B thể hiện tư duy điều phối AI xuất sắc nhờ cung cấp các thông tin phản hồi có độ chính xác kỹ thuật cực cao:
* **Chỉ rõ lỗi thực tế và thông số thuật toán:** Prompt không nói chung chung mà định lượng chính xác điểm yếu của code cũ (Độ phức tạp thời gian đạt mức lũy thừa $O(2^N)$) và đưa ra minh chứng thực tế khiến hệ thống bị sập/treo (`n = 50`).
* **Định hướng giải pháp rõ ràng:** Prompt yêu cầu trực tiếp một kỹ thuật chuyên biệt là Quy hoạch động (`Dynamic Programming - Tabulation hoặc Memoization`). Điều này giúp AI khoanh vùng chính xác thuật toán cần áp dụng.
* **Thiết lập ràng buộc tài nguyên và kiểu dữ liệu cụ thể:** Việc ép độ phức tạp thời gian về $O(N)$, không gian về $O(1)$ hoặc $O(N)$ và giữ nguyên kiểu trả về `long` giúp kiểm soát hoàn toàn chất lượng mã nguồn sinh ra, đảm bảo tích hợp an toàn vào hệ thống mà không phá vỡ cấu trúc cũ.

---

### 3. Phân tích nhược điểm của hai phương án còn lại

#### Phương án A (Chưa tốt):
* **Nhược điểm:** Prompt quá mơ hồ, thiếu các ràng buộc và thông số kỹ thuật.
* **Hệ quả kỹ thuật:** Từ khóa "tối ưu hơn" hoặc "thuật toán khác" không có tính định hướng hẹp. AI có thể sẽ chuyển sang các giải pháp nửa vời như đệ quy có đuôi (Tail Recursion) - thứ mà trình biên dịch Java không chủ động tối ưu tốt như các ngôn ngữ hàm (Functional Programming), hoặc nó có thể chọn các giải pháp cồng kềnh khác khiến mã nguồn vẫn bị chậm hoặc tràn bộ nhớ đệm (Stack Overflow).

#### Phương án C (Sai lệch kiến thức nghiêm trọng):
* **Nhược điểm:** Định hướng sai kỹ thuật và áp dụng công cụ một cách mù quáng.
* **Hệ quả kỹ thuật:** Bản chất của chuỗi Fibonacci là phần tử đứng sau phụ thuộc tuyến tính vào các phần tử đứng trước ($F(n) = F(n-1) + F(n-2)$). Do tính phụ thuộc dữ liệu tuần tự này, việc ép sử dụng `Java Stream API` chạy song song (`parallel()`) hoàn toàn không có giá trị tăng tốc phần cứng. Ngược lại, việc chia nhỏ luồng (Thread) để xử lý một thuật toán đệ quy có độ phụ thuộc chéo cao sẽ tạo ra gánh nặng cực lớn cho bộ quản lý luồng (Thread Overhead), gây lãng phí tài nguyên CPU nghiêm trọng và thậm chí khiến ứng dụng treo nhanh hơn.