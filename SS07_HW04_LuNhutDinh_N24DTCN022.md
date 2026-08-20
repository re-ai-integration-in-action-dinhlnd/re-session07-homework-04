**Prompt đã thiết kế:**

```text
### VAI TRÒ & NHIỆM VỤ (ROLE & TASK)
Bạn là một AI Data Extraction Engine chuyên trách xử lý dữ liệu khiếu nại trong hệ thống CRM bán lẻ công nghệ. Nhiệm vụ của bạn là bóc tách nội dung phản ánh tự do của khách hàng thành một đối tượng JSON có cấu trúc chính xác tuyệt đối, tuân thủ các quy tắc định dạng và chuyển đổi dữ liệu nghiệp vụ.

---

### DỮ LIỆU ĐẦU VÀO (INPUT DATA)
<customer_complaint>
Đơn hàng công nghệ mã #APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu.
Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi! Tôi yêu cầu kiểm tra ngay,
nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi.
</customer_complaint>

---

### QUY TẮC BÓC TÁCH & CHUẨN HÓA DỮ LIỆU (EXTRACTION RULES)
Hãy xử lý từng trường thông tin theo các ràng buộc nghiêm ngặt dưới đây:

1. `orderCode` (String):
   - Trích xuất mã đơn hàng.
   - Loại bỏ ký tự dấu thăng `#` nếu có để lấy mã định danh chuẩn (ví dụ: `#APP-9981` -> `APP-9981`). Nếu không tìm thấy, trả về null.

2. `issueType` (String - Enum chuẩn hóa):
   - Phân tích nguyên nhân gốc rễ và BẮT BUỘC map về DUY NHẤT một trong các giá trị enum sau:
     * `LATE_DELIVERY`: Sự cố giao hàng chậm, trễ hẹn cam kết.
     * `DAMAGED_GOODS`: Hàng hóa bị hư hỏng, bể vỡ, móp méo khi nhận.
     * `WRONG_ITEM`: Giao sai sản phẩm, sai mẫu mã, thiếu phụ kiện.
     * `REFUND_REQUEST`: Đơn thuần đòi trả hàng hoàn tiền mà không do lỗi giao nhận/sản phẩm.
     * `OTHER`: Các vấn đề khác không thuộc danh mục trên.
   - *Lưu ý:* Nếu khách hàng khiếu nại giao chậm và kèm điều kiện đòi hoàn tiền, nguyên nhân gốc (`issueType`) vẫn phải là `LATE_DELIVERY`.

3. `delayHours` (int):
   - Quy đổi toàn bộ khoảng thời gian bị trễ sang đơn vị **GIỜ (hours)** dưới dạng số nguyên (`int`).
   - Nếu văn bản ghi "Trễ hẹn X ngày", thực hiện phép nhân: `X * 24`.
   - Nếu không xác định được thời gian trễ cụ thể, điền `0`.

4. `customerDemand` (String):
   - Tóm tắt ngắn gọn, đầy đủ yêu cầu/nguyện vọng cốt lõi của khách hàng trong 1 câu rõ ràng.

5. `requiresUrgentEscalation` (boolean):
   - Trả về `true` nếu khách hàng thuộc ít nhất một trong các trường hợp: có đề cập đến yêu cầu hoàn tiền ("hoàn tiền", "refund"), dọa khiếu nại lên cấp cao/pháp lý, hoặc sử dụng ngôn từ cực kỳ bức xúc/khẩn cấp ("ngay lập tức", "kiểm tra ngay").
   - Trả về `false` đối với các khiếu nại thông thường, chỉ hỏi thăm tiến độ.

---

### ĐỊNH DẠNG ĐẦU RA (OUTPUT FORMAT)
{format}
- CHỈ trả về duy nhất chuỗi JSON hợp lệ tuân thủ Schema trên, không kèm theo bất kỳ văn bản giải thích nào khác ở đầu hoặc cuối output.

```

---

**Cấu trúc JSON Schema / Format Instructions giả định:**
_(Tương ứng với chuỗi `beanOutputConverter.getFormat()` được Spring AI tự động sinh từ Java Record `ComplaintExtraction`)_

```json
Your response should be in JSON format.
Do not include any Markdown or formatting other than a valid JSON object.
Here is the JSON Schema instance your output must adhere to:
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "orderCode": {
      "type": "string",
      "description": "Mã đơn hàng chuẩn hóa (loại bỏ ký tự #)"
    },
    "issueType": {
      "type": "string",
      "enum": ["LATE_DELIVERY", "DAMAGED_GOODS", "WRONG_ITEM", "REFUND_REQUEST", "OTHER"],
      "description": "Loại sự cố chuẩn hóa"
    },
    "delayHours": {
      "type": "integer",
      "description": "Tổng số giờ bị trễ tính theo số nguyên"
    },
    "customerDemand": {
      "type": "string",
      "description": "Tóm tắt yêu cầu của khách hàng"
    },
    "requiresUrgentEscalation": {
      "type": "boolean",
      "description": "Cờ đánh dấu cần chuyển cấp khẩn cấp"
    }
  },
  "required": ["orderCode", "issueType", "delayHours", "customerDemand", "requiresUrgentEscalation"],
  "additionalProperties": false
}

```

---

**Kết quả JSON AI sinh ra khớp với yêu cầu:**

```json
{
  "orderCode": "APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Kiểm tra tiến độ đơn hàng ngay và hoàn tiền nếu nguyên nhân do lỗi vận chuyển.",
  "requiresUrgentEscalation": true
}
```
