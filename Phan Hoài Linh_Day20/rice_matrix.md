# rice_matrix.md — LoopAI
*Day 20 | Prioritization Framework | 5 features từ PRD Day 17*

---

## Công thức RICE

```
RICE Score = (Reach × Impact × Confidence) / Effort
```

**Quy ước:**
- **Reach:** Số brands bị ảnh hưởng mỗi tháng (trong 200 brands target)
- **Impact:** 0.25 / 0.5 / 1 / 2 / 3 (massive)
- **Confidence:** % chắc chắn về estimate (chưa test = ≤ 50%)
- **Effort:** Person-weeks × 1.5x buffer (Hofstadter's Law)

---

## Bảng RICE — 5 Features

| # | Feature | Reach | Impact | Confidence | Effort (adjusted) | RICE Score | Quadrant |
|---|---|---|---|---|---|---|---|
| 1 | **Auto-reply engine Zalo OA** (FAQ phổ biến, confidence threshold 75%) | 200 | 3 | 80% | 4,5 | **106,7** | Strategic Bet |
| 2 | **Brand voice onboarding flow** (self-serve 15 phút, không cần support) | 200 | 2 | 70% | 3,0 | **93,3** | Quick Win |
| 3 | **Human handover dashboard** (3 cột: AI handling / Needs review / Urgent) | 200 | 2 | 85% | 1,5 | **226,7** | Quick Win |
| 4 | **Sentiment & conversation analytics** (dashboard VOC, top FAQs/tuần) | 120 | 1 | 40% | 6,0 | **8,0** | Non-starter |
| 5 | **Facebook Messenger integration** (second channel sau Zalo OA) | 80 | 1 | 35% | 9,0 | **3,1** | Non-starter |

---

## Chi tiết tính toán

### Feature 1 — Auto-reply engine Zalo OA
- **Reach = 200:** Đây là core product — ảnh hưởng 100% brands
- **Impact = 3 (massive):** Giải quyết riskiest assumption #1 — response time <2 phút. Trực tiếp tác động doanh thu của brand.
- **Confidence = 80%:** Pilot 5 brands đã validate (response time −84%). Còn 20% uncertainty về scale behavior khi >50 brands.
- **Effort = 4,5 weeks:** Estimate raw 3 tuần × 1,5x buffer = 4,5. Bao gồm: Zalo OA webhook, intent classifier, confidence scoring, fallback routing.
- **RICE = (200 × 3 × 0,8) / 4,5 = 106,7**

### Feature 2 — Brand voice onboarding flow
- **Reach = 200:** Mọi brand mới đều phải onboard — 100% reach.
- **Impact = 2:** Quyết định time-to-first-value. Onboarding mượt → ít churn M1. Không phải revenue trực tiếp.
- **Confidence = 70%:** Đã validate concept bằng Google Form manual với 3 brands. Chưa test full self-serve flow.
- **Effort = 3,0 weeks:** Raw 2 tuần × 1,5x = 3,0. Bao gồm: guided FAQ input UI, brand tone config, preview mode.
- **RICE = (200 × 2 × 0,7) / 3,0 = 93,3**

### Feature 3 — Human handover dashboard
- **Reach = 200:** Mọi brand đều cần nhân viên CSKH có interface để monitor và take over.
- **Impact = 2:** Critical cho brand trust — không có dashboard, nhân viên không biết AI đang làm gì → micro-manage mọi conversation → automation rate = 0%.
- **Confidence = 85%:** Design pattern rõ ràng (3-column Kanban). Đã show mockup cho 3 nhân viên CSKH, phản hồi tích cực.
- **Effort = 1,5 weeks:** Raw 1 tuần × 1,5x = 1,5. UI đơn giản, logic routing đã có từ auto-reply engine.
- **RICE = (200 × 2 × 0,85) / 1,5 = 226,7** ← **Highest priority**

### Feature 4 — Sentiment & conversation analytics
- **Reach = 120:** ~60% brands sẽ quan tâm analytics sau tháng đầu. Brands mới tập trung vào operations trước.
- **Impact = 1:** Giá trị retention (giữ brand ở lại) chứ không phải acquisition. Quan trọng nhưng không urgent trong MVP.
- **Confidence = 40%:** *Chưa test.* Không rõ brands sẵn sàng spend time đọc dashboard hay chỉ muốn "bot chạy tự động". Risk cao.
- **Effort = 6,0 weeks:** Raw 4 tuần × 1,5x = 6,0. Bao gồm: data pipeline, NLP intent clustering, Zalo conversation export, chart UI.
- **RICE = (120 × 1 × 0,4) / 6,0 = 8,0**

### Feature 5 — Facebook Messenger integration
- **Reach = 80:** Chỉ ~40% brands cần Messenger (F&B targeting younger demographic). Phần lớn SAM là Zalo OA first.
- **Impact = 1:** Mở rộng channel, không cải thiện core value proposition. Good-to-have.
- **Confidence = 35%:** *Chưa test.* Facebook Messenger API khác architecture hoàn toàn với Zalo. Risk kỹ thuật cao.
- **Effort = 9,0 weeks:** Raw 6 tuần × 1,5x = 9,0. Bao gồm: Facebook App Review process (3-4 tuần riêng), new webhook architecture, testing.
- **RICE = (80 × 1 × 0,35) / 9,0 = 3,1**

---

## 2×2 Matrix

```
                    IMPACT
                Low              High
            ┌──────────────┬──────────────────────────┐
       High │  Non-starter  │    Strategic Bet         │
  EFFORT    │               │  • Auto-reply engine     │
            │ • FB Messenger│    (F1, RICE 106.7)      │
            │   (F5, 3.1)   │                          │
            ├──────────────┼──────────────────────────┤
        Low │  Consider     │    Quick Win ← DO FIRST  │
            │               │  • Human handover dash   │
            │ • Analytics   │    (F3, RICE 226.7) ★    │
            │   (F4, 8.0)   │  • Onboarding flow       │
            │               │    (F2, RICE 93.3)       │
            └──────────────┴──────────────────────────┘
```

**Ghi chú quadrant:**
- ★ **Human Handover Dashboard** = Quick Win cao nhất: effort thấp, impact cao, confidence cao. **Build trước.**
- **Auto-reply engine** = Strategic Bet: effort cao nhưng là core của toàn bộ sản phẩm. Build song song với Dashboard.
- **Onboarding flow** = Quick Win: effort medium, impact rõ ràng. Build ngay sau Dashboard.
- **Analytics dashboard** = Non-starter trong MVP: confidence 40%, effort 6 tuần. Defer đến Next phase.
- **FB Messenger** = Non-starter: confidence 35%, effort 9 tuần, reach thấp. Defer đến Later.

---

## Priority Order (MVP)

| Thứ tự | Feature | Lý do |
|---|---|---|
| **1st** | Human Handover Dashboard | RICE cao nhất (226.7), unlock trust của nhân viên CSKH — không có cái này, brand sẽ không bật auto-send |
| **2nd** | Auto-reply engine Zalo OA | Core product, test riskiest assumption về customer acceptance |
| **3rd** | Brand voice onboarding flow | Gate to everything else — không onboard được brand thì không có gì để test |
| **Defer** | Analytics + FB Messenger | Next/Later phase |
