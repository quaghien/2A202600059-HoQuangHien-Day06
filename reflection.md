# Individual reflection — Hồ Quang Hiển (AI20K059)

## 1. Role

**AI / Backend engineer + System design** cho VinFast Auto-Agent: thiết kế luồng xử lý sau guardrail, tích hợp LLM với tool search, và tài liệu hóa kiến trúc cho nhóm trình bày.

## 2. Phần phụ trách cụ thể (output rõ)

- **`demo/engine.py`:** LangGraph — node `guardrail` → `reasoning` ⟲ `tools` (Tavily, tối đa 2 lần) → `parse_answer`; state `AgentState`; bind `search_web_tool`; xử lý parse JSON và fallback khi LLM/JSON lỗi; tích hợp tùy chọn LangSmith qua biến môi trường/secrets.
- **`demo/constants.py`:** `SYSTEM_PROMPT`, `GUARDRAIL_PROMPT`, ngưỡng `CONFIDENCE_THRESHOLD`, tên model; định dạng JSON trả lời (kèm `suggest_human` để OR với điểm tin cậy).
- **System design — tài liệu:** `demo/docs/langgraph-workflow.md` (luồng node/điều kiện); đồng bộ với SPEC nhóm trong `Nhom30-403-Day06/spec-final.md` và mô tả prototype `prototype-readme.md` (mục AI Engine).

## 3. SPEC phần nào mạnh nhất, phần nào yếu nhất? Vì sao?

- **Mạnh nhất: Top 3 failure modes + guardrail** — nhóm mô tả rõ trigger (injection, đối thủ, off-topic) và mitigation khớp với code (`SENSITIVE` / `COMPETITOR` / `OFF_TOPIC` / `PASS`), dễ demo và chứng minh “đã nghĩ về rủi ro”.
- **Yếu nhất: ROI 3 kịch bản** — các assumption (user/ngày, % đặt lịch, cost) mang tính ước lượng, chưa gắn số đo thực tế từ log hoặc pilot; khó bảo vệ nếu BTC hỏi sâu về nguồn số liệu.

## 4. Đóng góp khác (ngoài mục 2)

- Review tích hợp `app.invoke` + `final_state` (confidence / `suggest_human`) với UI Streamlit; chỉnh logic OR để card “Gọi tư vấn viên” nhất quán giữa lượt mới và lịch sử.
- Hỗ trợ nhóm chuẩn hóa `confidence` (coerce từ JSON) để tránh lỗi kiểu chuỗi/parse làm lệch UX.
- Tham gia dry run demo: thứ tự show guardrail → câu hợp lệ → tool search → low confidence / suggest human.

## 5. Một điều học được trong hackathon mà trước đó chưa rõ

**“Số điểm confidence của LLM là tín hiệu sản phẩm, không chỉ logging.”** Phải gắn ngưỡng (`CONFIDENCE_THRESHOLD`) và hành vi UI (card CSKH) một cách tường minh; nếu chỉ hiển thị số mà không có hành động, user không được bảo vệ khi model tự tin sai.

## 6. Nếu làm lại, đổi gì?

- **Sớm có `test_cases.md` chạy tay song song khi sửa graph** — vài lượt cuối mới rà hết edge case (JSON lệch, tool hết lượt search, block guardrail), nên tốn thời gian chỉnh lại `parse_answer` và meta lưu trong session.
- **Thêm bước kiểm tra domain / chất lượng snippet Tavily** (hoặc rule đơn giản) trước khi tin `confidence` cao — SPEC đã cảnh báo nguồn không chính thống nhưng code demo chưa enforce.

## 7. AI giúp gì? AI sai hay misleading ở đâu?

- **Giúp:** sinh boilerplate LangGraph/nodes, refactor nhanh; brainstorm failure modes và cách viết prompt JSON; rà soát lỗi type/parse.
- **Sai / misleading:** dễ đề xuất thêm tool/RAG/CRM trong cùng một sprint — phải chủ động cắt scope để còn “1 luồng happy path + 1 luồng low-confidence” chạy ổn trên giờ demo; AI không tự biết deadline và capacity nhóm.

---

*Tôi xác nhận nội dung trên là của cá nhân, không copy nguyên văn từ bạn cùng nhóm.*
