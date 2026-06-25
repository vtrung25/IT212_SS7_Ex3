# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Mã nguồn ban đầu của lớp `ReportGenerator` vi phạm nghiêm trọng nhiều tiêu chuẩn thiết kế và phát triển phần mềm chuyên nghiệp:

1. **Vi phạm Nguyên lý Đơn nhiệm (SRP - Single Responsibility Principle):**
   - Phương thức `gen` đảm nhận quá nhiều trách nhiệm khác nhau: đọc file đầu vào, thực hiện phân tích cú pháp dòng dữ liệu, kiểm tra các điều kiện nghiệp vụ (lọc đơn hàng), tính toán tổng tiền, tích lũy dữ liệu và ghi kết quả ra file đầu ra.
   - Bất kỳ sự thay đổi nào về cấu trúc file đầu vào, logic lọc đơn hàng, hoặc định dạng file báo cáo đầu ra đều yêu cầu sửa đổi cùng một phương thức này.

2. **Khả năng chịu lỗi kém (Lack of Robustness):**
   - Không sử dụng cơ chế `try-with-resources`. Việc gọi phương thức `close()` thủ công ở cuối hàm rất nguy hiểm; nếu có bất kỳ ngoại lệ nào xảy ra trước đó, tài nguyên luồng file (`BufferedReader` và `PrintWriter`) sẽ bị rò rỉ (Resource Leak).
   - Việc gọi `p[2]` và `p[0]` mà không kiểm tra độ dài mảng sau khi `split(",")` dễ dẫn đến lỗi `ArrayIndexOutOfBoundsException` nếu file chứa dòng trống hoặc dòng dữ liệu bị thiếu cột.
   - Việc gọi `Double.parseDouble(p[1])` mà không nằm trong khối `try-catch` sẽ lập tức ném ra lỗi `NumberFormatException` và làm sập toàn bộ ứng dụng nếu có một dòng dữ liệu chứa số tiền bị lỗi định dạng (ví dụ: chứa chữ cái hoặc bị trống).
   - Ném ngoại lệ chung chung bằng `throws Exception` làm mờ đi các ngoại lệ thực tế mà các lớp gọi hàm cần bắt và xử lý.

3. **Vi phạm tiêu chuẩn đặt tên (Poor Naming Conventions):**
   - Tên phương thức `gen` viết tắt, không rõ nghĩa.
   - Tên các biến đều viết tắt một ký tự hoặc viết tắt khó hiểu: `f` (file đầu vào), `out` (file đầu ra), `r` (Reader), `l` (Line), `t` (Total amount), `list` (danh sách ID đơn hàng), `p` (parts/mảng sau split), `amt` (amount), `w` (Writer).
   - Tên biến không phản ánh được mục đích nghiệp vụ, khiến lập trình viên khác rất khó bảo trì.

4. **Vòng lặp và rẽ nhánh lồng nhau sâu (Deep Nesting):**
   - Cấu trúc `while` lồng `if` lồng `if` (`while -> if (COMPLETED) -> if (amt > 100)`) làm tăng độ phức tạp thuật toán (Cyclomatic Complexity), làm code trở nên cực kỳ khó đọc và khó hiểu nhanh.

5. **Sử dụng `System.out.println()` để ghi nhật ký:**
   - Không sử dụng thư viện logging chuyên nghiệp. `System.out.println()` ghi đè trực tiếp lên stdout của hệ thống, không thể phân chia các cấp độ log (INFO, WARN, ERROR, DEBUG) và làm giảm hiệu năng hệ thống do thao tác I/O đồng bộ.

6. **Hardcode giá trị nghiệp vụ:**
   - Chuỗi trạng thái `"COMPLETED"` và hạn mức số tiền `100` bị viết cứng trong mã nguồn, khiến chương trình mất đi tính linh hoạt khi cần cấu hình lại các ngưỡng này.

---

## 2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

### Vòng 1 (Robustness): Nâng cao tính bền bỉ và xử lý ngoại lệ an toàn
```text
Hãy đóng vai trò là một Chuyên gia gỡ lỗi và tối ưu hóa mã nguồn Java. Tôi có đoạn code cũ của lớp ReportGenerator (dưới đây). Hãy refactor lại đoạn code này để cải thiện tính bền bỉ (Robustness):
1. Sử dụng cấu trúc try-with-resources để tự động giải phóng tài nguyên I/O an toàn.
2. Xử lý cụ thể ngoại lệ IOException và NumberFormatException. Khi gặp dòng dữ liệu bị lỗi định dạng số tiền hoặc thiếu cột dữ liệu, hãy ghi nhận lỗi đó, bỏ qua dòng lỗi đó và tiếp tục xử lý các dòng tiếp theo chứ không làm sập luồng xử lý chính.
3. Thay thế throws Exception bằng việc bắt và xử lý cụ thể các ngoại lệ.

Mã nguồn chưa tối ưu:
[Dán mã nguồn ReportGenerator gốc vào đây]
```

### Vòng 2 (Clean Code & SRP): Tái cấu trúc cấu trúc lớp và đặt tên rõ nghĩa
```text
Dựa trên mã nguồn đã cải tiến ở Vòng 1, hãy tiếp tục refactor áp dụng nguyên lý Clean Code và Đơn nhiệm (SRP):
1. Tách lớp ReportGenerator thành các lớp hoặc phương thức có trách nhiệm đơn nhất rõ ràng:
   - Đọc và phân tích file đầu vào thành danh sách các đối tượng dữ liệu trung gian (ví dụ: định nghĩa một Java Record hoặc POJO đại diện cho Order).
   - Xử lý tính toán thống kê nghiệp vụ (lọc theo trạng thái và số tiền, tính tổng tiền).
   - Ghi kết quả báo cáo ra file đầu ra.
2. Đổi tên phương thức và toàn bộ các biến viết tắt (f, out, r, l, t, list, p, amt, w) thành các tên tiếng Anh rõ nghĩa theo đúng quy tắc CamelCase (ví dụ: inputFilePath, outputFilePath, totalAmount, completedOrderIds, v.v.).
3. Khử bớt các tầng if-else lồng nhau sâu bằng cách sử dụng kỹ thuật Guard Clauses hoặc Java Stream API để code phẳng hơn, dễ đọc quét hơn.
```

### Vòng 3 (Logging & Context Tuning): Tích hợp thư viện Enterprise và cấu hình động
```text
Dựa trên mã nguồn đã có ở Vòng 2, hãy hoàn thiện mã nguồn chuẩn doanh nghiệp bằng các yêu cầu sau:
1. Tích hợp thư viện Lombok bằng cách sử dụng annotation @Slf4j để thay thế hoàn toàn lệnh System.out.println() bằng logger.info() hoặc logger.warn().
2. Trích xuất các giá trị đang bị hardcode là chuỗi trạng thái lọc ("COMPLETED") và hạn mức số tiền (100) ra thành các trường cấu hình có thể truyền động qua Constructor hoặc tham số phương thức để tăng tính linh hoạt.
3. Đảm bảo đọc ghi file có chỉ định mã hóa ký tự rõ ràng (sử dụng StandardCharsets.UTF_8) để tránh lỗi font chữ trên các hệ điều hành khác nhau.
4. Trả về mã nguồn Java hoàn chỉnh cuối cùng đã áp dụng đầy đủ 3 vòng cải tiến trên.
```

---

## 3. Mã nguồn Java hoàn chỉnh sau tối ưu (Do AI sinh ra sau 3 vòng cải tiến)

Dưới đây là cấu trúc mã nguồn đã được tái cấu trúc thành các lớp chuyên biệt, sử dụng các tính năng hiện đại của Java 17, tích hợp Lombok và tuân thủ tuyệt đối các chuẩn doanh nghiệp.

### Lớp Dữ liệu Trung gian (Record Order)
```java
package com.report.model;

/**
 * Record đại diện cho thông tin đơn hàng được phân tích từ file dữ liệu.
 */
public record Order(String orderId, double amount, String status) {}
```

### Lớp Chứa Kết quả Báo cáo (ReportResult)
```java
package com.report.model;

import java.util.List;

/**
 * Record chứa kết quả tính toán báo cáo đơn hàng.
 */
public record ReportResult(double totalAmount, List<String> filteredOrderIds) {}
```

### Lớp Chuyên Đọc và Phân Tích Dữ Liệu (OrderReader)
```java
package com.report.service;

import com.report.model.Order;
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class OrderReader {

    /**
     * Đọc file CSV và phân tích thành danh sách đối tượng Order.
     * Bỏ qua các dòng bị lỗi cấu trúc hoặc định dạng dữ liệu mà không làm gián đoạn tiến trình.
     */
    public List<Order> readOrders(String inputFilePath) throws IOException {
        List<Order> orders = new ArrayList<>();
        int lineNumber = 0;

        try (BufferedReader reader = Files.newBufferedReader(Paths.get(inputFilePath), StandardCharsets.UTF_8)) {
            String line;
            while ((line = reader.readLine()) != null) {
                lineNumber++;
                if (line.strip().isEmpty()) {
                    continue;
                }

                try {
                    Order order = parseLine(line);
                    orders.add(order);
                } catch (IllegalArgumentException | ArrayIndexOutOfBoundsException e) {
                    log.warn("Bỏ qua dòng số {} do lỗi định dạng dữ liệu: '{}'. Chi tiết: {}", 
                            lineNumber, line, e.getMessage());
                }
            }
        }
        return orders;
    }

    private Order parseLine(String line) {
        String[] parts = line.split(",");
        if (parts.length < 3) {
            throw new IllegalArgumentException("Dòng dữ liệu thiếu cột thông tin (yêu cầu tối thiểu 3 cột)");
        }

        String orderId = parts[0].trim();
        String amountStr = parts[1].trim();
        String status = parts[2].trim();

        if (orderId.isEmpty()) {
            throw new IllegalArgumentException("Mã đơn hàng (Order ID) trống");
        }

        try {
            double amount = Double.parseDouble(amountStr);
            return new Order(orderId, amount, status);
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException("Định dạng số tiền không hợp lệ: " + amountStr, e);
        }
    }
}
```

### Lớp Chuyên Xử Lý Nghiệp Vụ (OrderProcessor)
```java
package com.report.service;

import com.report.model.Order;
import com.report.model.ReportResult;
import lombok.RequiredArgsConstructor;

import java.util.List;

@RequiredArgsConstructor
public class OrderProcessor {

    // Các tham số cấu hình động, truyền vào qua Constructor nhờ Lombok
    private final String targetStatus;
    private final double minAmountThreshold;

    /**
     * Lọc danh sách đơn hàng và tính toán tổng số tiền tích lũy.
     */
    public ReportResult process(List<Order> orders) {
        if (orders == null) {
            return new ReportResult(0.0, List.of());
        }

        List<String> filteredOrderIds = orders.stream()
                .filter(order -> targetStatus.equalsIgnoreCase(order.status()))
                .filter(order -> order.amount() > minAmountThreshold)
                .map(Order::orderId)
                .toList();

        double totalAmount = orders.stream()
                .filter(order -> targetStatus.equalsIgnoreCase(order.status()))
                .filter(order -> order.amount() > minAmountThreshold)
                .mapToDouble(Order::amount)
                .sum();

        return new ReportResult(totalAmount, filteredOrderIds);
    }
}
```

### Lớp Chuyên Ghi Báo Cáo (ReportWriter)
```java
package com.report.service;

import com.report.model.ReportResult;
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Paths;

@Slf4j
public class ReportWriter {

    /**
     * Xuất kết quả báo cáo ra file dạng văn bản.
     */
    public void writeReport(String outputFilePath, ReportResult reportResult) throws IOException {
        try (BufferedWriter writer = Files.newBufferedWriter(Paths.get(outputFilePath), StandardCharsets.UTF_8)) {
            writer.write("Total: " + reportResult.totalAmount());
            writer.newLine();
            
            for (String orderId : reportResult.filteredOrderIds()) {
                writer.write("Order ID: " + orderId);
                writer.newLine();
            }
        }
        log.info("Báo cáo xuất ra file thành công: {}", outputFilePath);
    }
}
```

### Lớp Điều Phối Chính (ReportGenerator - Phiên bản Refactored)
```java
package com.report;

import com.report.model.Order;
import com.report.model.ReportResult;
import com.report.service.OrderProcessor;
import com.report.service.OrderReader;
import com.report.service.ReportWriter;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private final OrderReader reader;
    private final OrderProcessor processor;
    private final ReportWriter writer;

    /**
     * Constructor khởi tạo Generator với cấu hình động cho Processor.
     */
    public ReportGenerator(String targetStatus, double minAmountThreshold) {
        this.reader = new OrderReader();
        this.processor = new OrderProcessor(targetStatus, minAmountThreshold);
        this.writer = new ReportWriter();
    }

    /**
     * Quy trình điều phối xuất báo cáo chính của lớp.
     *
     * @param inputFilePath Đường dẫn file đơn hàng đầu vào
     * @param outputFilePath Đường dẫn file báo cáo đầu ra
     */
    public void generateReport(String inputFilePath, String outputFilePath) {
        log.info("Bắt đầu tiến trình xử lý báo cáo từ file: {}", inputFilePath);

        try {
            // 1. Đọc và phân tích file dữ liệu
            List<Order> orders = reader.readOrders(inputFilePath);
            log.info("Đã đọc thành công {} dòng đơn hàng hợp lệ.", orders.size());

            // 2. Xử lý tính toán thống kê
            ReportResult result = processor.process(orders);

            // 3. Ghi dữ liệu ra file báo cáo
            writer.writeReport(outputFilePath, result);

            log.info("Hoàn tất xử lý báo cáo từ file nguồn: {}", inputFilePath);

        } catch (IOException e) {
            log.error("Lỗi I/O nghiêm trọng khi xử lý báo cáo. File nguồn: '{}', File đích: '{}'. Chi tiết lỗi: ", 
                    inputFilePath, outputFilePath, e);
        }
    }
}
```
