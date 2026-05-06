# okrs.md — LoopAI
*Day 20 | Q3 2026 (3 tháng đầu sau launch) | 1 Objective + 3 Key Results*

---

> **Nguyên tắc OKR:**
> - **Objective:** Định tính, truyền cảm hứng, không có số
> - **Key Results:** Đo được, có số cụ thể, aspirational (~70% sweet spot)
> - **Ngôn ngữ business** — không có tech jargon (không "model accuracy", không "API uptime")
> - 3 KR cover: **Leading indicator** (dự báo tương lai) + **Lagging indicator** (kết quả đã xảy ra) + **Quality guard** (không chạy nhanh bằng cách hy sinh chất lượng)

---

## Objective

### **"Chứng minh rằng chuỗi F&B Việt Nam sẵn sàng trả tiền để AI thay thế công việc lặp lại của đội CSKH — và brand không muốn quay lại làm thủ công"**

*Tại sao objective này:* Q3 là giai đoạn duy nhất quan trọng nhất — không phải để scale, mà để chứng minh product-market fit thực sự. Nếu brands trả tiền tháng 2 và tháng 3 sau khi hết miễn phí → đây là PMF signal rõ nhất. Nếu không → pivot trước khi hết runway.

---

## Key Result 1 — LEADING INDICATOR
### **Đạt 40 brands trả phí trước cuối tháng 3 (từ 0 sau launch)**

**Tại sao Leading:** Brands đang ký = pipeline đang hoạt động, CAC đang trong range, onboarding flow đang work. Đây là chỉ số dự báo revenue 2–3 tháng tới. Nếu đạt trước cuối Q3, LoopAI đang đi đúng hướng.

**Aspirational check:** Target 200 brands trong 12 tháng = ~16–17 brands/tháng. 40 brands trong 3 tháng đầu là đúng pace nhưng khó vì cold start, validation, và onboarding ramp-up. ~70% confidence đạt được — đúng sweet spot.

**Fail signal:** < 15 brands sau tháng 3 → review lại go-to-market channel (direct vs partner vs community).

---

## Key Result 2 — LAGGING INDICATOR
### **D30 brand retention đạt ≥ 75% — 3 trong 4 brands ký tiếp tục trả phí sau tháng đầu**

**Tại sao Lagging:** Retention là kết quả của mọi thứ — onboarding tốt, AI performance tốt, nhân viên trust sản phẩm, brand thấy ROI. Con số này chỉ đo được sau khi đã có brands dùng đủ 30 ngày. Không thể giả mạo.

**Aspirational check:** Benchmark SaaS B2B tốt là 80–90% D30 retention. 75% là conservative và realistic cho F&B SME Vietnam thị trường chưa quen SaaS — nhưng vẫn đòi hỏi product thực sự deliver value.

**Tại sao không chọn D90:** 3 tháng đầu chưa đủ brands để có D90 data reliable. D30 là sớm nhất có thể đo.

**Fail signal:** D30 retention < 50% → brands đang churn ngay tháng đầu → product chưa deliver Aha Moment → review lại onboarding và AI quality trước khi scale acquisition.

---

## Key Result 3 — QUALITY GUARD
### **Tỷ lệ complaint từ khách hàng cuối (end-user complaint rate) dưới 2% tổng conversations được AI xử lý**

**Tại sao Quality Guard:** Nếu chỉ đo retention và acquisition, team có thể vô tình tối ưu automation rate (cho nhiều thứ qua AI hơn) bằng cách hy sinh accuracy — dẫn đến AI trả lời sai, khách phàn nàn với brand, brand rời dịch vụ. KR3 là "guardrail" đảm bảo tốc độ tăng trưởng không đến từ việc hạ thấp quality bar.

**Định nghĩa "complaint":** Conversation được tag là complaint bởi nhân viên CSKH hoặc khách hàng chủ động escalate sau khi nhận được AI reply (ví dụ: "bot trả lời sai", "thông tin không đúng", "không giúp được gì").

**Aspirational check:** 2% trên tổng conversations là thách thức khi volume tăng. Nếu AI xử lý 10.000 conversations/tháng, tối đa 200 complaints được phép. Đòi hỏi FAQ library luôn fresh và confidence threshold được calibrate tốt.

**Tại sao không chọn "model accuracy":** Accuracy là tech metric — không phản ánh business impact. Một AI "accurate 95%" nhưng khách vẫn phàn nàn vì tone sai hoặc context không phù hợp thì vẫn là fail. Complaint rate đo đúng outcome mà brand quan tâm.

**Fail signal:** Complaint rate > 5% → review lại fallback UX và FAQ freshness mechanism → delay scale cho đến khi về dưới 3%.

---

## Bảng tổng hợp OKR

| | Objective | KR1 | KR2 | KR3 |
|---|---|---|---|---|
| **Type** | Qualitative | Leading | Lagging | Quality guard |
| **Statement** | Chứng minh brands sẵn sàng trả tiền để AI thay CSKH thủ công | 40 brands trả phí cuối tháng 3 | D30 retention ≥ 75% | Complaint rate < 2% conversations |
| **Confidence** | — | ~70% | ~65% | ~75% |
| **Measurement** | — | Count brands có invoice tháng 2 | Count brands gia hạn / tổng brands tháng 1 | Count complaints / tổng AI-handled conversations |
| **Review cadence** | Cuối Q3 | Monthly | D30 sau mỗi cohort | Weekly |

---

## Ghi chú — OKR không có trong danh sách

**Tại sao không có KR về MRR:**
MRR = Brands × ARPU. Nếu KR1 (40 brands) và KR2 (D30 retention 75%) đều đạt, MRR tự follow. Đưa MRR vào KR tạo ra double-counting và khuyến khích discount để đạt số, hy sinh unit economics.

**Tại sao không có KR về "số tin nhắn AI xử lý":**
Đây là vanity metric — tăng khi volume tăng, không reflect product quality hay business value. Một brand nhắn nhiều hơn có thể là dấu hiệu AI trả lời sai (cần nhiều lần hỏi lại).

**Tại sao không có KR về NPS/CSAT:**
Quá sớm để đo NPS reliably với < 40 brands. Data sẽ noisy. Focus Q3 vào retention và complaint rate — behavioral metric đáng tin hơn survey metric ở early stage.
