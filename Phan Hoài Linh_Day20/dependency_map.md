# dependency_map.md — LoopAI
*Day 20 | 3 Critical Dependencies + Plan B + Critical Path*

---

> **Nguyên tắc:** Mỗi dependency có vendor name cụ thể, Plan B có cost (tiền + thời gian), và deployable trong 7 ngày nếu dependency fail.

---

## Dependency 1 — Zalo OA Business API

**Vendor:** Zalo Business (VNG Corporation)
**Dependency type:** Hard — không có Zalo OA API, không có product
**Risk level:** HIGH

**Mô tả:** Toàn bộ auto-reply engine của LoopAI chạy qua Zalo OA webhook API. Nếu Zalo thay đổi policy, revoke API access, hoặc tăng rate limit đột ngột, sản phẩm ngừng hoạt động ngay lập tức cho 100% brands.

**Cụ thể hơn — 3 scenarios rủi ro:**
1. Zalo ra tính năng "Quick AI Reply" native trong Zalo OA dashboard (tương tự Facebook tích hợp Messenger AI) → brands có thể dùng miễn phí thay vì trả 2,5 triệu/tháng cho LoopAI
2. Zalo thay đổi webhook API structure (đã xảy ra 2 lần trong 2 năm qua) → cần redeploy toàn bộ integration trong 24–48 giờ hoặc brands mất service
3. Zalo tăng enterprise API fee (hiện chưa charge) → COGS tăng đột ngột

**Plan A — Mitigation (trước khi fail):**
- Ký Partner Agreement với Zalo Business (đang đàm phán) — partner có advance notice 30 ngày trước policy change
- Monitor Zalo Developer Blog và Zalo Business Partner newsletter weekly
- Maintain webhook adapter layer tách biệt với core AI logic → API change chỉ cần update adapter, không rebuild core

**Plan B — nếu Zalo revoke access hoặc launch competing feature:**

| | Chi tiết |
|---|---|
| **Platform chuyển sang** | Facebook Messenger Business API (Meta) |
| **Time to deploy** | 5–7 ngày (đã có code base, cần Facebook App Review ≈ 3 ngày) |
| **Cost one-time** | ~20 triệu VND (engineer time 1 tuần + Facebook Business Verification fee) |
| **Cost ongoing** | Facebook không charge webhook API; cost không tăng |
| **Reach coverage** | ~60% brands trong SAM cũng có Facebook OA. 40% brands Zalo-only sẽ bị ảnh hưởng — cần outreach riêng |
| **Deployable trong 7 ngày?** | ✓ YES — nếu Facebook App Review không delay (xác suất 80%) |

**Cascading failure check:** Nếu *cả Zalo lẫn Facebook* fail cùng lúc (unlikely nhưng possible trong scenario regulation siết chat API tại VN), Plan B cuối là: chuyển sang WhatsApp Business API (Meta) cho brands có khách hàng B2B, hoặc pivot sang email-based CSKH automation (giảm reach nhưng vẫn có product viable). Cost: 3 tuần rebuild + 50 triệu VND.

---

## Dependency 2 — Anthropic Claude API (Foundation Model)

**Vendor:** Anthropic (claude-haiku-4-5 cho auto-reply, claude-sonnet-4-6 cho classification)
**Dependency type:** Hard — core AI inference chạy qua Anthropic API
**Risk level:** MEDIUM

**Mô tả:** Mọi auto-reply đều gọi Claude API. Nếu Anthropic có downtime, tăng price đột ngột, thay đổi Terms of Service (ví dụ cấm use case commercial CSKH automation), hoặc khóa account vì vi phạm ToS, toàn bộ AI functionality ngừng.

**Cụ thể hơn — 3 scenarios rủi ro:**
1. Anthropic pricing tăng 5x (đã xảy ra với OpenAI GPT-4 trong 2023) → COGS tăng từ 120.000 lên 600.000 VND/brand/tháng → Gross Margin giảm từ 90% xuống ~60%
2. API downtime > 4 giờ trong giờ cao điểm → brands mất service, trust giảm
3. Anthropic thay đổi ToS cấm "autonomous customer-facing responses" (đang xảy ra với nhiều vendors)

**Plan A — Mitigation:**
- Implement circuit breaker: nếu Claude API response time > 3s hoặc error rate > 5% trong 5 phút → tự động switch sang fallback (xem Plan B)
- Cache common FAQ responses (câu hỏi giờ mở cửa, địa chỉ, giá) — ~40% volume không cần real-time inference → reduce API dependency
- Monitor Anthropic status page + set PagerDuty alert cho downtime

**Plan B — nếu Anthropic API fail hoặc ToS conflict:**

| | Chi tiết |
|---|---|
| **Model chuyển sang** | Google Gemini Flash 1.5 (tương đương Haiku về latency + cost) |
| **Time to deploy** | 2–3 ngày (swap API client, test prompt compatibility) |
| **Cost one-time** | ~5 triệu VND (engineer time 3 ngày) |
| **Cost ongoing** | Gemini Flash pricing tương đương Haiku — COGS không đổi đáng kể |
| **Quality delta** | Vietnamese language performance tương đương. Intent classification có thể cần re-calibrate threshold (1 ngày work) |
| **Deployable trong 7 ngày?** | ✓ YES — 3 ngày là đủ với pre-built adapter pattern |

**Secondary fallback:** OpenAI GPT-4o-mini nếu cả Anthropic lẫn Google có vấn đề. Cost ~10% cao hơn nhưng viable. Deploy thêm 1 ngày.

---

## Dependency 3 — Legal Compliance (Data Processing Agreement + PDPA Vietnam)

**Vendor/Authority:** Bộ Công an (Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân), Anthropic (Data Processing Agreement), Zalo (Business Partner Data Agreement)
**Dependency type:** Legal gate — không có DPA và compliance framework, không thể ký hợp đồng với enterprise brands
**Risk level:** HIGH (và ít được founder AI quan tâm nhất)

**Mô tả:** LoopAI xử lý conversation data của khách hàng cuối (tên, nội dung tin nhắn, yêu cầu của khách) thay mặt brands F&B. Nghị định 13/2023 yêu cầu: (1) phải có Data Processing Agreement (DPA) với brands trước khi xử lý data của họ, (2) phải có Privacy Policy rõ ràng về data retention và third-party sharing, (3) phải có cơ chế cho người dùng cuối yêu cầu xóa data.

**Cụ thể hơn — 3 scenarios rủi ro:**
1. Một brand bị kiểm tra và phát hiện không có DPA với vendor (LoopAI) → brand bị phạt, đổ lỗi cho LoopAI → reputational damage + legal liability
2. Anthropic thay đổi data usage policy (đã xảy ra năm 2023: Anthropic mặc định có thể dùng API data để train) → vi phạm cam kết với brands về data privacy
3. Cơ quan pháp lý VN ra quy định mới yêu cầu AI CSKH phải "gắn nhãn rõ ràng là AI" trong mọi tin nhắn — thay đổi UX fundamental

**Plan A — Mitigation:**
- Hire luật sư tư vấn chuyên PDPA trước launch (Tilleke & Gibbins hoặc VILAF, ~30 triệu VND one-time)
- Chuẩn bị DPA template cho brands ký trước onboarding — bắt buộc, không optional
- Cấu hình Anthropic API với "do not use for training" flag + Zero Data Retention option
- Thêm "Tin nhắn này được hỗ trợ bởi AI assistant của [Brand]" vào footer mọi conversation — vừa compliance-ready, vừa honest với khách

**Plan B — nếu có regulatory action hoặc compliance gap phát hiện muộn:**

| | Chi tiết |
|---|---|
| **Action ngay lập tức** | Pause onboarding brands mới. Không mở rộng khi chưa rõ scope vi phạm. |
| **Time to remediate** | 7–14 ngày để có legal opinion + update DPA + notify affected brands |
| **Cost one-time** | ~50–80 triệu VND (legal fee khẩn cấp + engineering time update data flow) |
| **Cost ongoing** | ~5 triệu VND/tháng cho legal retainer giám sát regulatory change |
| **Business impact** | Delay acquisition 2–4 tuần. Không mất brands đang active nếu xử lý minh bạch. |
| **Deployable trong 7 ngày?** | ✓ YES — legal opinion có thể có trong 3 ngày; DPA update deploy trong 1 ngày |

---

## Critical Path — Trình tự phụ thuộc cần đúng thứ tự

```
TRƯỚC LAUNCH (phải xong trước khi brand đầu tiên trả tiền):
──────────────────────────────────────────────────────────

  [1] Legal Compliance          [2] Data Pipeline Setup
  ─────────────────             ──────────────────────
  • DPA template draft          • Zalo OA webhook ↔ LoopAI
  • Privacy Policy live         • Anthropic API adapter
  • PDPA review                 • Conversation log storage
  • Zalo Partner Agreement      • Confidence scoring pipeline
         │                             │
         └──────────┬─────────────────┘
                    ▼
        [3] Core AI Model Integration
        ─────────────────────────────
        • FAQ library ingestion
        • Intent classification
        • Confidence threshold (75%)
        • Fallback routing logic
                    │
                    ▼
        [4] Brand Onboarding Flow
        ─────────────────────────
        • Self-serve setup (15 phút)
        • Brand voice config
        • Shadow mode (3 ngày)
        • Go-live toggle
                    │
                    ▼
        [5] Launch — First Brand Paid
        ─────────────────────────────
        • Monitor complaint rate
        • Automation rate tracking
        • Human handover dashboard live

KHÔNG nằm trên Critical Path (có thể parallel hoặc delay):
───────────────────────────────────────────────────────────
  • UI polish và brand dashboard visual  → parallel với [4]
  • Analytics dashboard                 → NEXT phase
  • Marketing website                   → parallel với [3]
  • Facebook Messenger integration       → LATER phase
  • POS integration                     → LATER phase
```

**Cascading failure worst case:**
> Nếu Zalo API fail (Dep.1) **VÀ** Legal issue phát sinh cùng lúc (Dep.3):
> - Day 1–2: Switch auto-reply sang "AI drafts, nhân viên sends" mode — zero downtime cho brands, nhân viên back to semi-manual nhưng vẫn có AI support
> - Day 3–5: Deploy Facebook Messenger Plan B cho brands có FB OA
> - Day 5–14: Resolve legal issue, update DPA
> - Day 14+: Re-enable full auto-reply trên Messenger, negotiate Zalo re-access
>
> **Business impact:** ~2 tuần giảm automation rate → có thể ảnh hưởng D30 retention của cohort bị ảnh hưởng. Cần proactive communication với brands trong 24 giờ đầu.
