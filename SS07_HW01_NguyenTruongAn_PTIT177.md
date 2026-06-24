# BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

### Đáp án: Phương án B

---

### 1. Phân tích lý do lựa chọn Phương án B
Phương án B là một prompt được thiết kế theo kỹ thuật **Prompt Engineering** chuyên sâu, đảm bảo tính chính xác và an toàn của mã nguồn nhờ các yếu tố sau:

*   **Cấu trúc 4 cấu phần kỹ thuật rõ ràng:**
    *   **Input (Đầu vào):** Xác định rõ định dạng XML và các thẻ cần thiết (`id`, `amount`, `status`).
    *   **Processing (Xử lý):** Chỉ định công nghệ (Java 17, DOM/SAX), liệt kê các ràng buộc logic (amount > 0, id non-empty) và cách xử lý lỗi (ném ngoại lệ cụ thể).
    *   **Output (Đầu ra):** Xác định kiểu trả về (`List<TransactionDTO>`) và cấu trúc dữ liệu (`Java record`).
    *   **Language/Role:** Thiết lập vai trò "Java Tech Lead" giúp AI áp dụng các best practices và tiêu chuẩn code công nghiệp.
*   **Kỹ thuật Dry-run CoT (Chain of Thought):** Đây là điểm mấu chốt. Yêu cầu AI không viết code ngay mà phải phác thảo thuật toán và chạy thử bằng tay (dry-run) với dữ liệu lỗi. Điều này buộc AI phải tự kiểm chứng logic xử lý XML trước khi viết code, giúp triệt tiêu các lỗi phổ biến như quên đóng tài nguyên (Resource leak) hoặc xử lý thiếu các trường hợp XML không hợp lệ.

### 2. Phân tích lý do loại trừ các phương án còn lại
*   **Phương án A:**
    *   **Nhược điểm:** Quá sơ sài (Underspecified). AI sẽ tự giả định thư viện xử lý, cấu trúc DTO và các loại lỗi.
    *   **Nguy cơ:** Kết quả trả về thường không tuân thủ Java 17, thiếu kiểm tra điều kiện biên chặt chẽ (như `null` check) và không có ngoại lệ tùy chỉnh `InvalidTransactionException`.
*   **Phương án C:**
    *   **Nhược điểm:** Áp dụng sai công nghệ (Over-engineering). Sử dụng Stream song song cho việc parse XML nhỏ có thể làm giảm hiệu năng do overhead. "Spring XML Reader" không phải là lựa chọn chuẩn cho việc parse chuỗi XML thô trong một hàm tiện ích.
    *   **Nguy cơ:** Việc "bỏ qua các dòng lỗi và lưu thẳng vào database" vi phạm yêu cầu nghiệp vụ của đề bài (phải ném ngoại lệ khi giao dịch không hợp lệ). Điều này cực kỳ nguy hiểm trong hệ thống tài chính như QuickPay.

---

### 3. Mã nguồn Java hoàn chỉnh (Dựa trên Prompt B)

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import java.io.ByteArrayInputStream;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;

/**
 * DTO đại diện cho giao dịch sử dụng Java Record (Java 17+)
 */
record TransactionDTO(String id, double amount, String status) {}

/**
 * Ngoại lệ tùy chỉnh cho các giao dịch không hợp lệ
 */
class InvalidTransactionException extends RuntimeException {
    public InvalidTransactionException(String message) {
        super(message);
    }
}

public class TransactionParser {

    /**
     * Chuyển đổi chuỗi XML thành danh sách TransactionDTO
     * @param xmlInput Chuỗi XML chứa danh sách giao dịch
     * @return List<TransactionDTO>
     * @throws InvalidTransactionException khi dữ liệu vi phạm ràng buộc
     */
    public List<TransactionDTO> parseTransactions(String xmlInput) {
        List<TransactionDTO> transactions = new ArrayList<>();

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            
            // Cấu hình an toàn để tránh lỗi XXE (XML External Entity)
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            
            DocumentBuilder builder = factory.newDocumentBuilder();
            ByteArrayInputStream input = new ByteArrayInputStream(xmlInput.getBytes(StandardCharsets.UTF_8));
            Document doc = builder.parse(input);
            doc.getDocumentElement().normalize();

            // Giả sử các nút giao dịch nằm trong thẻ <transaction>
            NodeList nodeList = doc.getElementsByTagName("transaction");

            for (int i = 0; i < nodeList.getLength(); i++) {
                Node node = nodeList.item(i);

                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element element = (Element) node;

                    String id = getTagValue("id", element);
                    String amountStr = getTagValue("amount", element);
                    String status = getTagValue("status", element);

                    // 1. Kiểm duyệt mã giao dịch (id)
                    if (id == null || id.isBlank()) {
                        throw new InvalidTransactionException("Transaction ID cannot be null or empty");
                    }

                    // 2. Kiểm duyệt số tiền (amount)
                    double amount;
                    try {
                        amount = Double.parseDouble(amountStr);
                    } catch (NumberFormatException | NullPointerException e) {
                        throw new InvalidTransactionException("Invalid amount format for transaction: " + id);
                    }

                    if (amount <= 0) {
                        throw new InvalidTransactionException("Amount must be greater than 0 for transaction: " + id);
                    }

                    transactions.add(new TransactionDTO(id, amount, status));
                }
            }
        } catch (Exception e) {
            if (e instanceof InvalidTransactionException) {
                throw (InvalidTransactionException) e;
            }
            // Bắt các lỗi XML parsing (ParserConfigurationException, SAXException, IOException)
            throw new RuntimeException("Error parsing XML transaction data: " + e.getMessage(), e);
        }

        return transactions;
    }

    private String getTagValue(String tag, Element element) {
        NodeList nodeList = element.getElementsByTagName(tag);
        if (nodeList.getLength() > 0 && nodeList.item(0).hasChildNodes()) {
            return nodeList.item(0).getFirstChild().getNodeValue();
        }
        return null;
    }
}
```
