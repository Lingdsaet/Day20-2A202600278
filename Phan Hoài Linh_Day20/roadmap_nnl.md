# roadmap_nnl.md — LoopAI
*Day 20 | Now / Next / Later | Problem-first, no dates*

---

> **Nguyên tắc:** Mỗi ô là **vấn đề cần giải quyết**, không phải tên tính năng.
> Không có ngày tháng. NOW = đang focus. NEXT = đã prioritize. LATER = honest "có thể bỏ".

---

## NOW — Đang giải quyết (1–3 vấn đề, MVP scope)

*Câu hỏi: "Chúng tôi phải giải quyết điều này để product tồn tại không?"*

---

### 🔴 NOW 1 — Nhân viên CSKH không dám "thả tay" cho AI vì không biết AI đang làm gì

**Vấn đề:** Kể cả khi AI tự động reply đúng, nhân viên CSKH vẫn lo ngại và check lại từng tin nhắn. Không có visibility vào trạng thái AI → micro-manage → automation rate thực tế gần 0%. Brand trả tiền cho một tool mà team không dùng.

**Tại sao NOW:** Nếu không giải quyết, pilot data sẽ cho thấy automation rate thấp không phải vì AI kém mà vì nhân viên không trust → PMF signal sai → sẽ ra quyết định product sai.

**Outcome đo được:** Automation rate ≥ 60% sau tuần 2 vận hành (nhân viên để AI chạy ≥ 60% conversations không can thiệp).

---

### 🔴 NOW 2 — Brand chưa thể bắt đầu dùng sản phẩm mà không cần hỗ trợ từ team chúng tôi

**Vấn đề:** Hiện tại, mỗi brand mới cần AI Engineer của LoopAI ngồi cùng để setup FAQ library, brand tone, và kết nối Zalo OA API. Không scale được sang 200 brands — sẽ chết vì operational overhead trước khi chết vì churn.

**Tại sao NOW:** Bottleneck làm chậm acquisition và tăng CAC thực tế lên gấp 3–5x so với model. Nếu không fix, giả định CAC 3 triệu VND trong Day 18 sẽ sai nghiêm trọng.

**Outcome đo được:** ≥ 80% brands hoàn thành onboarding trong < 20 phút mà không mở support ticket trong 7 ngày đầu.

---

### 🔴 NOW 3 — Khách hàng của brand F&B nhận được câu trả lời sai khi menu/giá đã thay đổi

**Vấn đề:** Brand update giá mới hoặc hết món trong thực tế nhưng FAQ library trong LoopAI chưa được cập nhật. AI tự tin trả lời giá cũ (confidence 90% vì match FAQ) → khách đến cửa hàng bị charge giá khác → complaint viral. Đây là "silent failure" nguy hiểm nhất — không bị catch bởi confidence threshold.

**Tại sao NOW:** Một incident như này có thể khiến brand rời dịch vụ ngay lập tức và đăng lên F&B Vietnam Group (200K members) → reputational damage cho cả LoopAI.

**Outcome đo được:** 0 complaints về thông tin sai menu/giá trong 30 ngày đầu vận hành. FAQ về giá và menu có "Last updated" indicator và auto-flag nếu > 7 ngày chưa update.

---

## NEXT — Sẽ giải quyết sau khi NOW validated (2–4 vấn đề)

*Câu hỏi: "Khi NOW đã work, đây là thứ tiếp theo unlock growth?"*

---

### 🟡 NEXT 1 — Brand không biết AI đang thực sự giúp ích hay chỉ trả lời cho có

**Vấn đề:** Brand manager cần bằng chứng định kỳ rằng LoopAI đang tạo ra ROI — không chỉ "bot chạy". Không có data visible → brand khó justify tiếp tục chi 2,5 triệu/tháng khi ngân sách bị review quý. Đây là retention risk sau D30.

**Tại sao NEXT (không phải NOW):** Brand cần dùng đủ 4–6 tuần mới có đủ conversation data để analytics có ý nghĩa. Build trước khi có data = waste. Validate NOW trước, sau đó mới có data để show.

**Outcome đo được:** D90 brand retention ≥ 75% (brand không rời sau khi thấy dashboard báo cáo tháng đầu).

---

### 🟡 NEXT 2 — Complaint của khách hàng bị mất trong inbox khi nhân viên offline

**Vấn đề:** Ngoài giờ hành chính (sau 22h và sáng sớm), nhân viên CSKH không online. Complaint về order sai hoặc giao chậm rơi vào queue "Urgent" nhưng không có ai nhận → escalate thành review 1 sao trên Google Maps / post viral.

**Tại sao NEXT:** Cần tích hợp với kênh thông báo ngoài dashboard (Zalo personal, email) để push urgent alert. Dependency vào Zalo Personal API — cần thời gian đàm phán partnership.

**Outcome đo được:** 100% conversation được tag "Urgent" có nhân viên phản hồi trong < 30 phút, kể cả ngoài giờ hành chính.

---

### 🟡 NEXT 3 — Brand chỉ có thể dùng LoopAI trên Zalo OA, mất khách đang nhắn tin qua Facebook

**Vấn đề:** ~40% brands trong SAM có lượng tin nhắn đáng kể từ Facebook Messenger (target Gen Z). Chỉ có Zalo → brands phải vận hành hai hệ thống song song → LoopAI chỉ giải quyết một nửa vấn đề.

**Tại sao NEXT (không phải NOW):** Facebook Messenger integration cần Facebook App Review (3–4 tuần), architecture hoàn toàn khác Zalo. Đưa vào NOW sẽ phân tán engineering khi core Zalo OA chưa stable. Validate product-market fit trên Zalo trước, mở rộng channel sau.

**Outcome đo được:** Thêm được 30% brands mới từ segment Facebook-heavy sau khi ra mắt Messenger channel.

---

## LATER — Có thể giải quyết, có thể không (honest disclaimer)

*Câu hỏi: "Nếu không bao giờ build cái này, business có chết không?"*
*Disclaimer: Những item này có thể bị drop hoàn toàn nếu NOW + NEXT đã đủ để đạt PMF và raise Series A. Đừng cam kết với stakeholder.*

---

### ⚪ LATER 1 — Brand không thể kết nối dữ liệu order từ POS vào AI để trả lời câu hỏi về order cụ thể của khách

**Vấn đề:** "Order #1234 của tôi đang ở đâu?" — AI hiện tại không có access vào POS system để trả lời. Nhân viên vẫn phải tra tay. Tích hợp POS (KiotViet, MISA, GoPOS) sẽ unlock dạng câu hỏi này.

**Tại sao LATER:** Dependency nặng vào từng POS vendor's API (3+ integrations khác nhau). Engineering cost cao. Nhiều brands F&B SME còn dùng POS trên desktop không có cloud API. Có thể không cần nếu 68% automation rate đã đủ làm hài lòng brands.

---

### ⚪ LATER 2 — AI không thể học tự động từ conversation mới mà không cần brand update FAQ thủ công

**Vấn đề:** Brand phải chủ động update FAQ mỗi khi có menu mới / policy thay đổi. Lý tưởng là AI tự đề xuất FAQ mới dựa trên câu hỏi lặp lại chưa có trong library.

**Tại sao LATER:** Cần labeled conversation data đủ lớn (ít nhất 6 tháng từ 50+ brands) để fine-tune suggestion model. Premature optimization ở giai đoạn này. Chỉ build khi đã có đủ data flywheel.

---

### ⚪ LATER 3 — Không thể mở rộng sang thị trường ngoài Việt Nam

**Vấn đề:** F&B chains ở Thái Lan và Indonesia có similar pain point nhưng khác platform (LINE, WhatsApp Business). Cơ hội ASEAN 3–5x TAM.

**Tại sao LATER:** Mở rộng địa lý khi chưa có PMF tại thị trường gốc = sai thứ tự. "Do things that don't scale" trước. Revisit khi đạt 500 brands Việt Nam và D90 retention ≥ 80%.

*→ Có thể DROP hoàn toàn nếu Việt Nam đủ lớn để reach Series A target ($5M ARR).*

---

## Tóm tắt visual

```
┌─────────────────────────────────────────────────────────────────────┐
│  NOW (Build ngay)          │  NEXT (Sau khi NOW pass)               │
│  ──────────────────────    │  ──────────────────────────────────    │
│  1. Nhân viên không thể    │  1. Brand không thấy ROI của AI        │
│     monitor AI → không     │     → churn sau D30                    │
│     trust → không dùng     │                                        │
│                            │  2. Complaint mất trong inbox          │
│  2. Setup brand mới cần    │     khi nhân viên offline              │
│     team LoopAI → không    │                                        │
│     scale                  │  3. Brand mất 40% khách đang           │
│                            │     chat qua Facebook                  │
│  3. AI trả lời sai giá/    │                                        │
│     menu đã thay đổi →     │                                        │
│     complaint viral        │                                        │
├─────────────────────────────────────────────────────────────────────┤
│  LATER (Có thể không build — honest)                                │
│  ─────────────────────────────────────────────────────────────────  │
│  • POS integration (order tracking) — high complexity, low urgency  │
│  • Auto-learn từ conversation mới — cần 6 tháng data trước         │
│  • ASEAN expansion — chỉ sau khi VN đạt PMF rõ ràng               │
└─────────────────────────────────────────────────────────────────────┘
```
