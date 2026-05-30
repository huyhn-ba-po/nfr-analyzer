# NFR Analyzer

Skill cho AI agent hỗ trợ kỹ thuật **Non-Functional Requirements Analysis** trong
BABOK v3 (§10.30): đặc tả các non-functional requirement (quality attributes) —
solution phải hoạt động **tốt đến mức nào** — theo các category chuẩn, ở dạng
declarative và định lượng được.

Tài liệu viết bằng tiếng Việt, giữ nguyên thuật ngữ BABOK tiếng Anh (non-functional
requirement, quality attribute, availability, performance efficiency, scalability,
SLA…).

## Purpose

Theo BABOK §10.30.1, NFR analysis xem xét các yêu cầu định nghĩa functional
requirement phải **hoạt động tốt đến mức nào** — tiêu chí để đánh giá vận hành của
hệ thống, không phải hành vi cụ thể. Skill đặc tả NFR theo category chuẩn, định
lượng được.

## Cách dùng

```text
Bạn: Viết NFR cho chức năng tìm kiếm sản phẩm
AI:  [chọn category (performance, availability, scalability…) → phát biểu định lượng]
```

Các cụm từ kích hoạt: "viết NFR", "đặc tả yêu cầu phi chức năng", "quality
attributes", "yêu cầu hiệu năng/bảo mật/usability", "SLA".

## Cấu trúc

```text
nfr-analyzer/
├── SKILL.md     ← kỹ thuật (Purpose / Description / Elements: 15 category +
│                  Measurement / Usage Considerations) + quy trình
└── README.md
```

`SKILL.md` được nạp vào context của agent.

## Phạm vi (theo BABOK)

NFR nói "tốt đến mức nào", không nói "làm gì" (đó là functional requirement / user
story). BABOK nhấn mạnh NFR **phải định lượng** mới verify được, và các NFR có thể
**đánh đổi** nhau (§10.30.4). Cài đặt: clone repo về đường dẫn skill, hoặc cho
agent đọc `SKILL.md`:

```bash
git clone https://github.com/huyhn-ba-po/nfr-analyzer.git
```
