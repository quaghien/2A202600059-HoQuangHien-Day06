# Vài sai lầm bản build đầu (cá nhân)

Tóm tắt ngắn để nhớ **vì sao** phiên hiện tại có memory, tóm tắt, prompt/query xoay quanh VinFast.

## 1. Không có memory — chỉ có search

- Mỗi lượt gần như coi câu hỏi như **câu đơn độc**. User hỏi tiếp kiểu *“bản đó giá sao?”*, *“pin bao lâu đầy?”* mà **không lặp tên xe** thì pipeline không “biết” đang nói VF mấy.
- Tool search nhận query chung chung → snippet lệch chủ đề hoặc không đủ ngữ cảnh.

**Bài học:** Cần đưa **lịch sử ngắn** (hoặc tóm tắt) vào prompt / state để model **suy ra dòng xe** từ lượt trước rồi mới nặn query đủ “VinFast + dòng xe + ý hỏi”.

## 2. Không tóm tắt — không giữ được nhiều lượt

- Giữ full từng lượt trong cửa sổ dài làm **prompt phình**, tốn token và dễ tràn ngữ cảnh.
- Không có bước **nén** sau vài turn thì khó mở rộng “3 phase” hội thoại (hỏi tổng quan → chi tiết → đặt lịch/feedback) mà vẫn nhất quán.

**Bài học:** Tóm tắt định kỳ (ví dụ sau N lượt) giữ **tên dòng xe + ý chính**, phần còn lại bỏ noise.

## 3. Prompt / query search không ưu tiên VinFast

- Hệ thống search **không ép** từ khóa VinFast vào query; web toàn **xe phổ biến / hãng khác** → Tavily trả snippet **ít liên quan VinFast**.
- LLM tổng hợp theo snippet → câu trả lời **lan sang hãng khác** hoặc **mơ hồ**, trái mục tiêu sản phẩm.

**Bài học:**  
- Prefix hoặc rule query: luôn gắn **VinFast** + tên dòng/chủ đề cục bộ.  
- System prompt **cấm** “không biết đang hỏi xe nào” khi lịch sử đã có tên xe; ưu tiên nguồn / diễn đạt đúng **VinFast**.

---

*Ghi chú cá nhân — minh chứng quá trình iterate, không thay cho SPEC nhóm.*
