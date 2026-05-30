---
name: nfr-analyzer
description: |
  Hiện thực kỹ thuật Non-Functional Requirements Analysis (BABOK v3 §10.30): đặc tả
  các non-functional requirement (quality attributes) — xác định solution phải hoạt
  động TỐT đến mức nào — theo các category chuẩn (availability, performance,
  security, usability, reliability, scalability, compliance…) ở dạng declarative,
  định lượng được. Dùng khi user nói "viết NFR", "đặc tả yêu cầu phi chức năng",
  "quality attributes", "yêu cầu hiệu năng/bảo mật/usability", "SLA". KHÔNG dùng
  cho: functional requirement / user story (user-story-writer) hay business rule
  (business-rules-analyzer).
---

# NFR Analyzer

Skill này hiện thực kỹ thuật **Non-Functional Requirements Analysis** trong BABOK
v3 (§10.30). Thuật ngữ kỹ thuật giữ nguyên tiếng Anh theo BABOK.

## Purpose (Mục đích)

> *"Non-functional requirements analysis examines the requirements for a solution
> that define how well the functional requirements must perform. It specifies
> criteria that can be used to judge the operation of a system rather than specific
> behaviours."* — BABOK v3, §10.30.1

Skill đặc tả các non-functional requirement (NFR) — định nghĩa solution phải hoạt
động **tốt đến mức nào**, không phải làm gì (đó là functional requirement).

## Description (Mô tả)

Theo BABOK §10.30.2:

- NFR (còn gọi **quality attributes** / **quality of service requirements**)
  thường gắn với system nhưng cũng áp dụng cho process và con người. Chúng
  **augment** functional requirement, nêu **constraint**, hoặc mô tả **quality
  attribute** mà solution phải thể hiện.
- NFR thường viết ở dạng **textual declarative statement** hoặc **matrix**, và
  điển hình có một **constraining factor**. Ví dụ: *"errors must not exceed X per
  use of the process"*, *"transactions must be at least X% processed after S
  seconds"*, *"the system must be available X% of the time"*.

## Elements (Các thành phần)

### .1 Categories of Non-Functional Requirements (§10.30.3 .1)

| Category | Ý nghĩa (BABOK) |
|---|---|
| **Availability** | Mức solution sẵn sàng/truy cập được khi cần (thường % thời gian) |
| **Compatibility** | Mức hoạt động hiệu quả với các thành phần khác trong môi trường |
| **Functionality** | Mức chức năng đáp ứng nhu cầu (suitability, accuracy, interoperability) |
| **Maintainability** | Độ dễ chỉnh sửa để sửa lỗi/cải thiện/thích nghi |
| **Performance Efficiency** | Mức thực hiện chức năng với tài nguyên tối thiểu (theo high/mid/off-peak) |
| **Portability** | Độ dễ chuyển từ môi trường này sang môi trường khác |
| **Reliability** | Khả năng thực hiện chức năng dưới điều kiện nêu trong khoảng thời gian (vd MTTF) |
| **Scalability** | Mức có thể mở rộng để xử lý khối lượng việc tăng |
| **Security** | Bảo vệ nội dung/thành phần khỏi truy cập/sửa/phá huỷ/tiết lộ trái phép |
| **Usability** | Độ dễ học cách dùng solution |
| **Certification** | Ràng buộc để đạt chuẩn/thông lệ ngành |
| **Compliance** | Ràng buộc pháp lý/tài chính/quy định (theo ngữ cảnh, jurisdiction) |
| **Localization** | Ngôn ngữ, luật, tiền tệ, văn hoá, chính tả… theo địa phương |
| **Service Level Agreements** | Ràng buộc được nhà cung cấp và người dùng thống nhất chính thức |
| **Extensibility** | Khả năng bổ sung functionality mới |

### .2 Measurement of Non-Functional Requirements (§10.30.3 .2)

NFR thường mô tả mơ hồ ("dễ học", "phản hồi nhanh"). Để **hữu ích và verify
được**, NFR phải được **định lượng** bất cứ khi nào có thể — kèm một measure of
success để có thể verification.

## Quy trình tạo

1. **Xác định functional requirement/feature** mà NFR sẽ ràng buộc.
2. **Duyệt qua các category** ở trên, chọn category áp dụng.
3. **Viết mỗi NFR** ở dạng declarative kèm **constraining factor + measure**:
   "`<đối tượng>` must `<động từ>` `<measure>` `<điều kiện/ngữ cảnh>`".
   Ví dụ: "Trang danh mục phải tải ≤ 2s với 5.000 người dùng đồng thời".
4. **Định lượng** mọi tiêu chí mơ hồ → con số + đơn vị + ngữ cảnh (peak/off-peak).
5. **Tổ chức** thành danh sách hoặc matrix theo category.

Định dạng output gợi ý:

| NFR ID | Category | Phát biểu (declarative + measure) | Functional req liên quan |
|---|---|---|---|

## Usage Considerations

Theo §10.30.4:

### Strengths
- Nêu rõ các **constraint** áp lên một tập functional requirement.
- Cung cấp **biểu diễn đo được** về việc functional requirement phải hoạt động tốt
  đến đâu — để functional requirement lo "làm gì", NFR lo "tốt đến mức nào".

### Limitations
- NFR mô tả **mơ hồ** nếu không định lượng → không verify được.
- Các NFR có thể **đánh đổi/xung đột** nhau (vd security vs usability, performance
  vs cost) → cần cân nhắc trade-off.

## Ràng buộc khi đặc tả

- Mỗi NFR phải **định lượng** (constraining factor + measure + đơn vị + ngữ cảnh).
- Phân loại theo **category** chuẩn của BABOK.
- Không mô tả hành vi chức năng (đó là functional requirement) — NFR chỉ nói "tốt
  đến mức nào".
- Nêu rõ trade-off khi các NFR xung đột.
