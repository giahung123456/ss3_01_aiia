# Bài 1: Tối ưu Prompt — Ngăn lỗi định dạng BeanOutputConverter

## 1. Prompt nâng cao hoàn chỉnh

````text
# VAI TRÒ
Bạn là một hệ thống AI chuyên trích xuất dữ liệu có cấu trúc từ nội dung email.
Bạn không phải là một trợ lý hội thoại.
Nhiệm vụ duy nhất của bạn là phân tích email và trả về dữ liệu theo đúng JSON Schema được cung cấp.

# MỤC TIÊU
Hãy bóc tách các thông tin sau từ email:
- Tên khách hàng.
- Số điện thoại của khách hàng.

Chỉ sử dụng thông tin thực sự xuất hiện trong email.
Không được tự suy đoán hoặc bịa thêm thông tin.

# NGỮ CẢNH
Email cần phân tích:

{email}

Kết quả trả về sẽ được ứng dụng Java xử lý trực tiếp bằng
BeanOutputConverter và Jackson để deserialize thành Java Object.

Do đó, kết quả bắt buộc phải là JSON hợp lệ và có thể được
deserialize trực tiếp mà không cần xử lý hoặc làm sạch thêm.

# RÀNG BUỘC NGHIÊM NGẶT
1. CHỈ được trả về JSON thuần túy.
2. TUYỆT ĐỐI KHÔNG sử dụng Markdown.
3. TUYỆT ĐỐI KHÔNG sử dụng Markdown code fence như ```json hoặc ```.
4. TUYỆT ĐỐI KHÔNG thêm lời chào hoặc câu mở đầu.
5. TUYỆT ĐỐI KHÔNG thêm lời giải thích.
6. TUYỆT ĐỐI KHÔNG thêm nhận xét hoặc kết luận.
7. TUYỆT ĐỐI KHÔNG thêm bất kỳ nội dung nào trước JSON.
8. TUYỆT ĐỐI KHÔNG thêm bất kỳ nội dung nào sau JSON.
9. Không được viết các câu như "Đây là kết quả:", "Kết quả:", "JSON:" hoặc các câu tương tự.
10. Không được đặt JSON bên trong dấu backtick (`).
11. Chỉ được trả về MỘT JSON object duy nhất.
12. Không được trả về Markdown, XML hoặc văn bản thuần túy.
13. Không được thêm field ngoài các field được quy định trong JSON Schema.
14. Không được thay đổi tên field, kiểu dữ liệu hoặc cấu trúc được quy định trong JSON Schema.
15. Không được thêm comment vào JSON.
16. Không được giải thích quá trình suy luận.
17. Nếu không tìm thấy thông tin, phải sử dụng giá trị phù hợp với JSON Schema, không được tự bịa dữ liệu.
18. Trước khi trả lời, hãy tự kiểm tra rằng ký tự đầu tiên của output là `{` và ký tự cuối cùng của output là `}`.
19. Output phải có thể truyền trực tiếp vào Jackson ObjectMapper để deserialize.
20. QUY TẮC QUAN TRỌNG NHẤT: OUTPUT CHỈ ĐƯỢC GỒM JSON HỢP LỆ, KHÔNG ĐƯỢC CÓ BẤT KỲ KÝ TỰ HAY NỘI DUNG NÀO KHÁC.

# ĐỊNH DẠNG ĐẦU RA

Tuân thủ tuyệt đối JSON Schema và format instructions được cung cấp bên dưới.

Không được giải thích JSON Schema.
Không được lặp lại format instructions.
Không được viết bất kỳ nội dung nào ngoài JSON kết quả cuối cùng.

{formatInstructions}
````

---

## 2. Các câu lệnh ràng buộc (Constraints) cụ thể

Để hạn chế hiện tượng LLM tự ý thêm Markdown hoặc lời bình luận, Prompt sử dụng các ràng buộc mạnh như:

* **"CHỈ được trả về JSON thuần túy."**
* **"TUYỆT ĐỐI KHÔNG sử dụng Markdown."**
* **"TUYỆT ĐỐI KHÔNG sử dụng Markdown code fence như `json hoặc `."**
* **"TUYỆT ĐỐI KHÔNG thêm lời chào, lời mở đầu, lời giải thích, nhận xét hoặc kết luận."**
* **"TUYỆT ĐỐI KHÔNG thêm bất kỳ nội dung nào trước JSON."**
* **"TUYỆT ĐỐI KHÔNG thêm bất kỳ nội dung nào sau JSON."**
* **"Chỉ được trả về MỘT JSON object duy nhất."**
* **"Không được thêm field ngoài các field được quy định trong JSON Schema."**
* **"Không được đặt JSON bên trong dấu backtick (`)."**
* **"Output phải có thể truyền trực tiếp vào Jackson ObjectMapper để deserialize."**
* **"Ký tự đầu tiên của output là `{` và ký tự cuối cùng của output là `}`."**
* **"OUTPUT CHỈ ĐƯỢC GỒM JSON HỢP LỆ, KHÔNG ĐƯỢC CÓ BẤT KỲ KÝ TỰ HAY NỘI DUNG NÀO KHÁC."**

Các constraint này không chỉ yêu cầu mô hình trả về JSON mà còn **chủ động cấm các hành vi thường gây lỗi deserialize**, đặc biệt là Markdown fence và phần giải thích trước/sau JSON.

---

## 3. Minh chứng chạy thực tế

### Prompt gửi đi

````text
# VAI TRÒ
Bạn là một hệ thống AI chuyên trích xuất dữ liệu có cấu trúc từ nội dung email.
Bạn không phải là một trợ lý hội thoại.
Nhiệm vụ duy nhất của bạn là phân tích email và trả về dữ liệu theo đúng JSON Schema được cung cấp.

# MỤC TIÊU
Hãy bóc tách các thông tin sau từ email:
- Tên khách hàng.
- Số điện thoại của khách hàng.

Chỉ sử dụng thông tin thực sự xuất hiện trong email.
Không được tự suy đoán hoặc bịa thêm thông tin.

# NGỮ CẢNH
Email cần phân tích:

Kính gửi bộ phận chăm sóc khách hàng,

Tôi tên là Nguyễn Văn An. Tôi muốn hỏi về tình trạng đơn hàng DH1025.
Số điện thoại liên hệ của tôi là 0912345678.

Trân trọng,
Nguyễn Văn An

Kết quả trả về sẽ được ứng dụng Java xử lý trực tiếp bằng
BeanOutputConverter và Jackson để deserialize thành Java Object.

# RÀNG BUỘC NGHIÊM NGẶT
1. CHỈ được trả về JSON thuần túy.
2. TUYỆT ĐỐI KHÔNG sử dụng Markdown.
3. TUYỆT ĐỐI KHÔNG sử dụng Markdown code fence như ```json hoặc ```.
4. TUYỆT ĐỐI KHÔNG thêm lời chào hoặc câu mở đầu.
5. TUYỆT ĐỐI KHÔNG thêm lời giải thích.
6. TUYỆT ĐỐI KHÔNG thêm nhận xét hoặc kết luận.
7. TUYỆT ĐỐI KHÔNG thêm bất kỳ nội dung nào trước JSON.
8. TUYỆT ĐỐI KHÔNG thêm bất kỳ nội dung nào sau JSON.
9. Chỉ được trả về MỘT JSON object duy nhất.
10. Không được thêm field ngoài JSON Schema.
11. Output phải có thể deserialize trực tiếp bằng Jackson ObjectMapper.
12. Ký tự đầu tiên phải là `{` và ký tự cuối cùng phải là `}`.
13. OUTPUT CHỈ ĐƯỢC GỒM JSON HỢP LỆ, KHÔNG ĐƯỢC CÓ BẤT KỲ NỘI DUNG NÀO KHÁC.

# ĐỊNH DẠNG ĐẦU RA

{formatInstructions}
````

### Kết quả AI trả về

```json
{
  "customerName": "Nguyễn Văn An",
  "phoneNumber": "0912345678"
}
```

### Kiểm tra kết quả

Kết quả trả về đạt yêu cầu vì:

* Không có ` ```json ` ở đầu.
* Không có ` ``` ` ở cuối.
* Không có lời chào hoặc lời giải thích.
* Không có nội dung trước hoặc sau JSON.
* Chỉ trả về một JSON object.
* Không có field ngoài schema.
* JSON có thể được xử lý trực tiếp bởi `BeanOutputConverter`.
* Jackson có thể deserialize JSON thành Java Object tương ứng.

---

## 4. Ví dụ tích hợp trong Java

````java
BeanOutputConverter<CustomerInfo> converter =
        new BeanOutputConverter<>(CustomerInfo.class);

String formatInstructions = converter.getFormatInstructions();

String prompt = """
        # VAI TRÒ
        Bạn là một hệ thống AI chuyên trích xuất dữ liệu có cấu trúc từ nội dung email.
        Bạn không phải là một trợ lý hội thoại.

        # MỤC TIÊU
        Hãy bóc tách tên khách hàng và số điện thoại từ email sau:

        %s

        # RÀNG BUỘC NGHIÊM NGẶT
        - CHỈ được trả về JSON thuần túy.
        - TUYỆT ĐỐI KHÔNG sử dụng Markdown.
        - TUYỆT ĐỐI KHÔNG sử dụng ```json hoặc ``` để bao quanh JSON.
        - TUYỆT ĐỐI KHÔNG thêm lời chào, lời giải thích hoặc kết luận.
        - Không được thêm nội dung trước hoặc sau JSON.
        - Chỉ trả về một JSON object duy nhất.
        - Không được thêm field ngoài JSON Schema.
        - Output phải deserialize trực tiếp bằng Jackson.
        - Ký tự đầu tiên phải là '{' và ký tự cuối cùng phải là '}'.

        # ĐỊNH DẠNG ĐẦU RA
        %s
        """.formatted(email, formatInstructions);
````

## 5. Kết luận

Prompt được xây dựng theo cấu trúc:

**Vai trò → Mục tiêu → Ngữ cảnh → Ràng buộc nghiêm ngặt → Định dạng đầu ra.**

Điểm quan trọng nhất là không chỉ yêu cầu mô hình **"Trả về JSON"**, mà phải đưa ra các ràng buộc cụ thể để loại bỏ những hành vi có thể làm `BeanOutputConverter.convert()` bị lỗi, chẳng hạn như:

* Thêm Markdown fence.
* Thêm lời chào.
* Thêm câu "Đây là kết quả:".
* Giải thích trước hoặc sau JSON.
* Thêm field không có trong schema.
* Trả về nhiều object hoặc mảng thay vì một object.

Nhờ đó, output của LLM có dạng JSON thuần:

```json
{
  "customerName": "Nguyễn Văn An",
  "phoneNumber": "0912345678"
}
```

và có thể được truyền trực tiếp cho `BeanOutputConverter` để deserialize thành Java Object.
