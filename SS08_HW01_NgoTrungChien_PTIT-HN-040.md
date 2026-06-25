# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ

Khi tích hợp dữ liệu từ hệ thống Core Banking cũ, rất nhiều lỗi dữ liệu có thể xuất hiện. Các trường hợp biên cần được xử lý gồm:

### 1.1. Lỗi định dạng JSON

- JSON không đúng cú pháp.
- Thiếu dấu ngoặc `{}` hoặc `[]`.
- Sai dấu phẩy giữa các trường.
- Trường dữ liệu không đúng kiểu.

Ví dụ:

```json
[
  {
    "id":"TX001",
    "amount":100
```

Kết quả mong muốn:

- Ghi log lỗi.
- Trả về danh sách rỗng.
- Không làm sập chương trình.

---

### 1.2. ID giao dịch bị thiếu hoặc rỗng

Ví dụ:

```json
{
  "id": "",
  "amount": 1000,
  "status": "SUCCESS"
}
```

hoặc

```json
{
  "amount": 1000,
  "status": "SUCCESS"
}
```

Kết quả mong muốn:

- Bỏ qua giao dịch.
- Ghi log lỗi.

---

### 1.3. Amount không phải số

Ví dụ:

```json
{
  "id": "TX001",
  "amount": "abc",
  "status": "SUCCESS"
}
```

Kết quả mong muốn:

- Bỏ qua giao dịch.
- Ghi log lỗi.

---

### 1.4. Amount bằng 0 hoặc âm

Ví dụ:

```json
{
  "id": "TX002",
  "amount": 0
}
```

```json
{
  "id": "TX003",
  "amount": -100
}
```

Kết quả mong muốn:

- Bỏ qua giao dịch.
- Ghi log lỗi.

---

### 1.5. Status không hợp lệ

Hệ thống chỉ chấp nhận:

- SUCCESS
- FAILED

Ví dụ:

```json
{
  "status": "PENDING"
}
```

hoặc

```json
{
  "status": "DONE"
}
```

Kết quả mong muốn:

- Bỏ qua giao dịch.
- Ghi log lỗi.

---

### 1.6. TransactionDate sai định dạng

Ví dụ:

```json
{
  "transactionDate": "2025/01/01"
}
```

hoặc

```json
{
  "transactionDate": "abcxyz"
}
```

Kết quả mong muốn:

- Bỏ qua giao dịch.
- Ghi log lỗi.

---

### 1.7. Một dòng dữ liệu lỗi nhưng các dòng khác hợp lệ

Ví dụ:

```json
[
  {
    "id": "TX001",
    "amount": 100,
    "status": "SUCCESS"
  },
  {
    "id": "",
    "amount": -50,
    "status": "DONE"
  }
]
```

Kết quả mong muốn:

- Dòng TX001 vẫn được xử lý.
- Dòng lỗi bị bỏ qua.
- Không dừng toàn bộ tiến trình.

---

## 2. Prompt tối ưu

```text
Bạn là Senior Java Developer có kinh nghiệm về Spring Boot, Jackson và xử lý dữ liệu tích hợp từ hệ thống Legacy.

MỤC TIÊU

Hãy sinh mã nguồn Java 17 cho lớp TransactionParser dùng để đọc dữ liệu giao dịch từ một chuỗi JSON thô và chuyển đổi thành List<TransactionDTO>.

NGỮ CẢNH

Hệ thống SecureBank đang thực hiện migration dữ liệu từ Core Banking cũ.

Input là chuỗi JSON chứa danh sách giao dịch với các trường:

- id
- amount
- status
- transactionDate

Ví dụ dữ liệu:

[
  {
    "id":"TX001",
    "amount":1000,
    "status":"SUCCESS",
    "transactionDate":"2025-06-01T10:15:30"
  }
]

Dữ liệu có thể chứa lỗi:

- id bị thiếu hoặc rỗng
- amount là chuỗi ký tự như "abc"
- amount <= 0
- status không hợp lệ
- transactionDate sai định dạng
- JSON lỗi cú pháp

RÀNG BUỘC

1. Sử dụng Java 17.

2. Sử dụng Jackson ObjectMapper của Spring Boot.

3. Tạo Java record:

public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
)

4. Chỉ chấp nhận:

- amount > 0
- status = SUCCESS hoặc FAILED

5. Nếu một dòng dữ liệu không hợp lệ:

- ghi log lỗi
- bỏ qua dòng đó
- không làm sập chương trình

6. Nếu JSON lỗi hoàn toàn:

- ghi log lỗi
- trả về danh sách rỗng

7. Sử dụng SLF4J Logger.

ĐỊNH DẠNG ĐẦU RA

Bước 1:
Phân tích các trường hợp biên có thể xảy ra.

Bước 2:
Trình bày Dry-run Chain of Thought ở mức thuật toán:
- Đọc JSON
- Duyệt từng phần tử
- Validate dữ liệu
- Mapping sang DTO
- Ghi log lỗi
- Trả về danh sách kết quả

Bước 3:
Viết pseudocode.

Bước 4:
Sinh toàn bộ mã nguồn Java hoàn chỉnh gồm:
- TransactionDTO
- TransactionParser

Bước 5:
Giải thích ngắn gọn cách hoạt động của code.
```

---

## 3. Minh chứng phản hồi của AI

### Bước 1 - Phân tích

Các lỗi cần xử lý:

1. JSON không hợp lệ.
2. Thiếu id.
3. id rỗng.
4. amount không phải số.
5. amount âm.
6. amount bằng 0.
7. status không thuộc SUCCESS hoặc FAILED.
8. transactionDate sai định dạng.
9. Một bản ghi lỗi không được làm ảnh hưởng các bản ghi hợp lệ khác.

---

### Bước 2 - Dry-run thuật toán

```text
1. Nhận chuỗi JSON đầu vào.

2. Dùng ObjectMapper đọc thành JsonNode.

3. Nếu JSON không hợp lệ:
   - Log lỗi.
   - Trả về danh sách rỗng.

4. Tạo List<TransactionDTO> kết quả.

5. Duyệt từng node giao dịch.

6. Lấy các trường:
   - id
   - amount
   - status
   - transactionDate

7. Validate:
   - id không được null hoặc rỗng.
   - amount phải là số.
   - amount > 0.
   - status thuộc SUCCESS hoặc FAILED.
   - transactionDate parse được LocalDateTime.

8. Nếu lỗi:
   - Log lỗi.
   - Continue.

9. Nếu hợp lệ:
   - Tạo TransactionDTO.
   - Thêm vào danh sách.

10. Trả về danh sách kết quả.
```

---

### Bước 3 - Pseudocode

```text
parse(json):

    result = []

    try
        root = objectMapper.readTree(json)

        for each node in root

            read fields

            validate id

            validate amount

            validate status

            validate date

            create DTO

            add result

    catch exception

        log error

    return result
```

---

### Bước 4 - Mã nguồn Java

#### TransactionDTO.java

```java
package com.securebank.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

---

#### TransactionParser.java

```java
package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.dto.TransactionDTO;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

public class TransactionParser {

    private static final Logger log =
            LoggerFactory.getLogger(TransactionParser.class);

    private static final Set<String> VALID_STATUS =
            Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> result = new ArrayList<>();

        try {

            JsonNode root = objectMapper.readTree(rawJson);

            if (!root.isArray()) {
                log.error("Input JSON must be an array");
                return result;
            }

            for (JsonNode node : root) {

                try {

                    String id = node.path("id").asText();

                    if (id == null || id.isBlank()) {
                        log.error("Invalid transaction: missing id");
                        continue;
                    }

                    JsonNode amountNode = node.get("amount");

                    if (amountNode == null || !amountNode.isNumber()) {
                        log.error("Invalid amount for transaction {}", id);
                        continue;
                    }

                    BigDecimal amount =
                            amountNode.decimalValue();

                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        log.error("Amount must be greater than zero: {}", id);
                        continue;
                    }

                    String status =
                            node.path("status").asText();

                    if (!VALID_STATUS.contains(status)) {
                        log.error("Invalid status for transaction {}", id);
                        continue;
                    }

                    String dateText =
                            node.path("transactionDate").asText();

                    LocalDateTime dateTime =
                            LocalDateTime.parse(dateText);

                    result.add(
                            new TransactionDTO(
                                    id,
                                    amount,
                                    status,
                                    dateTime
                            )
                    );

                } catch (Exception ex) {

                    log.error(
                            "Skip invalid transaction record: {}",
                            ex.getMessage()
                    );
                }
            }

        } catch (Exception ex) {

            log.error(
                    "Failed to parse transaction JSON: {}",
                    ex.getMessage()
            );
        }

        return result;
    }
}
```

---

### Bước 5 - Giải thích

- ObjectMapper dùng để đọc chuỗi JSON.
- JsonNode giúp truy cập từng trường dữ liệu.
- Mỗi giao dịch được validate độc lập.
- Nếu một giao dịch lỗi, hệ thống ghi log và bỏ qua.
- Các giao dịch hợp lệ vẫn tiếp tục được xử lý.
- Nếu toàn bộ JSON lỗi, hệ thống trả về danh sách rỗng thay vì ném Exception làm dừng chương trình.
- Thiết kế này phù hợp với yêu cầu migration dữ liệu từ hệ thống Legacy vì có khả năng chịu lỗi cao (Fault Tolerance).
