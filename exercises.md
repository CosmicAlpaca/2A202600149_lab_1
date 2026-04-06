# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> *Ở temperature thấp, câu trả lời mang tính sự thật hiển nhiên, ngắn gọn và lặp lại nếu hỏi nhiều lần*
> *Tại mức 1.5, câu trả lời trở nên rất "bay bổng", có thể lạc đề, từ ngữ kì lạ hoặc thậm chí sinh ra thông tin không chính xác (hallucination).*

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Tôi sẽ đặt ở mức thấp, khoảng 0.0 đến 0.5. Vì chatbot hỗ trợ khách hàng cần sự chính xác, nhất quán và tuân thủ chặt chẽ chính sách công ty thay vì sáng tạo.*

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Tổng output token = 10,000 * 3 * 350 = 10,500,000 tokens / ngày.
Chi phí GPT-4o = (10,500,000 / 1000) * $0.010 = $105 / ngày.
Chi phí GPT-4o-mini = (10,500,000 / 1000) * $0.0006 = $6.3 / ngày.
Suy ra, GPT-4o đắt hơn khoảng 16.67 lần so với GPT-4o-mini.*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Nên dùng GPT-4o: Khi xử lý các tác vụ phức tạp yêu cầu logic cao, lập trình, tóm tắt tài liệu khoa học chuyên sâu hoặc sáng tạo nội dung ở mức độ chuyên gia (ví dụ: review code tự động, viết bài phân tích).
Nên dùng GPT-4o-mini: Các tác vụ lặp đi lặp lại khối lượng lớn như phân loại phản hồi khách hàng (routing), rút trích dữ liệu dạng JSON, hoặc chatbot trò chuyện giải trí thông thường*

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Streaming đặc biệt quan trọng trong các ứng dụng hướng người dùng trực tiếp (như chatbot trò chuyện realtime) vì nó giảm thiểu độ trễ cảm nhận (perceived latency); người dùng thấy chữ hiện ra ngay lập tức thay vì phải chờ 5-10 giây để nhận toàn bộ văn bản. Ngược lại, non-streaming phù hợp hơn cho các luồng xử lý nền tự động (background jobs) như tổng hợp báo cáo tự động, trích xuất dữ liệu có cấu trúc (ví dụ: yêu cầu trả ra định dạng chuẩn JSON) vì hệ thống chỉ cần kết quả cuối cùng hoàn chỉnh để chạy tiếp logic của hệ thống*


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
