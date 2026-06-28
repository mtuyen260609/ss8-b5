# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch

## 1. Ý đồ thiết kế quy trình đối soát giao dịch

Hệ thống đối soát giao dịch (Reconciliation System) có nhiệm vụ so sánh dữ liệu giao dịch giữa Core Banking và đối tác thanh toán quốc tế (Visa/Mastercard) nhằm phát hiện:

- Giao dịch bị lệch số tiền (Amount Discrepancy).
- Giao dịch bị lệch trạng thái (Status Mismatch).
- Giao dịch bị lệch thời gian do khác múi giờ.
- Giao dịch tồn tại ở một hệ thống nhưng không tồn tại ở hệ thống còn lại.

Quy trình thiết kế gồm 3 bước:

1. Đánh giá và lựa chọn kiến trúc đối soát phù hợp.
2. Phân tích các rủi ro về lệch múi giờ và chuẩn hóa dữ liệu thời gian.
3. Sinh mã nguồn dịch vụ đối soát hoàn chỉnh bằng Java Spring Boot.

---

# 2. Prompt Bước 1 - Options & Trade-offs

```text
Hãy đóng vai trò là System Architect chuyên thiết kế hệ thống tài chính và thanh toán.

Bối cảnh:

Mỗi ngày hệ thống SecureBank cần đối soát khoảng 5 triệu giao dịch giữa:

- Core Banking
- Visa/Mastercard

Hãy đề xuất và so sánh 2 phương án:

Phương án 1:
Nạp toàn bộ dữ liệu vào Java Collection rồi thực hiện đối soát trong bộ nhớ.

Phương án 2:
Đưa dữ liệu vào Database và thực hiện đối soát bằng SQL JOIN.

Yêu cầu:

1. Giải thích nguyên lý hoạt động của từng phương án.
2. So sánh:
   - Hiệu năng
   - Mức sử dụng RAM
   - Khả năng mở rộng
   - Độ phức tạp triển khai
   - Khả năng vận hành khi đạt 5 triệu giao dịch/ngày
3. Trình bày dưới dạng bảng.
4. Đưa ra khuyến nghị cuối cùng và giải thích lý do lựa chọn.
```

---

# 3. Prompt Bước 2 - What-if Timezone

```text
Hãy đóng vai trò là Senior Java Architect.

Tình huống What-if:

Core Banking lưu thời gian giao dịch theo GMT+7.

Visa/Mastercard lưu thời gian giao dịch theo GMT+0.

Nếu đối soát trực tiếp ngày giờ giao dịch thì có thể phát sinh sai lệch.

Ví dụ:

Core:
2025-08-01T01:00:00+07:00

Visa:
2025-07-31T18:00:00Z

Thực tế đây là cùng một thời điểm.

Yêu cầu:

1. Phân tích rủi ro khi đối soát sai múi giờ.
2. Giải thích cách sử dụng Java 8 Date Time API.
3. Minh họa bằng ZonedDateTime.
4. Chuẩn hóa toàn bộ thời gian về UTC trước khi đối soát.
5. Cung cấp ví dụ Java minh họa.
6. Giải thích lợi ích của UTC trong hệ thống tài chính.
```

---

# 4. Prompt Bước 3 - Code Generation with CoT

```text
Hãy đóng vai trò là Senior Java Developer và Spring Boot Developer.

Nhiệm vụ:

Thiết kế dịch vụ đối soát giao dịch:

ReconciliationService

public void reconcile(
    List<Transaction> coreTxns,
    List<Transaction> partnerTxns
)

Yêu cầu nghiệp vụ:

1. Chuẩn hóa thời gian về UTC bằng ZonedDateTime.
2. So khớp giao dịch theo transactionId.
3. Nếu không tìm thấy giao dịch tương ứng:
   ghi log cảnh báo.
4. Nếu amount khác nhau:
   tạo bản ghi lỗi đối soát.
5. Nếu status khác nhau:
   tạo bản ghi lỗi đối soát.
6. Sử dụng Lombok @Slf4j.
7. Java 17.
8. Spring Boot.

[CHAIN OF THOUGHT]

Trước khi sinh code:

1. Phân tích bài toán.
2. Mô tả thuật toán từng bước.
3. Viết pseudocode.
4. Dry-run với dữ liệu mẫu.
5. Sau đó mới sinh mã nguồn hoàn chỉnh.

[YÊU CẦU ĐẦU RA]

A. Phân tích

B. Pseudocode

C. Dry-run

D. ReconciliationService.java
```

---

# 5. Minh chứng chạy thực tế

## BƯỚC 1 - Prompt gửi AI

```text
(Sử dụng Prompt Bước 1)
```

### AI Response

Chào bạn, với vai trò là một System Architect trong lĩnh vực tài chính ngân hàng, đối soát (Reconciliation) là một trong những bài toán xương sống, đòi hỏi độ chính xác tuyệt đối, khả năng chịu tải và dễ dàng tra soát (audit).

Dưới đây là phần phân tích chi tiết cho khối lượng 5 triệu giao dịch/ngày giữa Core Banking và tổ chức thẻ (Visa/Mastercard).

### 1. Nguyên lý hoạt động của từng phương án

**Phương án 1: Đối soát trong bộ nhớ bằng Java Collection (In-Memory Reconciliation)**

- **Luồng hoạt động:** Ứng dụng Java sẽ trích xuất (load) dữ liệu từ DB của Core Banking và đọc dữ liệu từ file đối soát của Visa/Mastercard. Toàn bộ dữ liệu này được parse thành các Object (ví dụ: `TransactionDTO`) và đưa vào bộ nhớ RAM, thường dùng cấu trúc dữ liệu như `HashMap` (với key là Retrieval Reference Number - RRN hoặc Trace ID).
- **So khớp:** Duyệt qua tập dữ liệu của Visa, `get()` từ `HashMap` của Core Banking để đối chiếu số tiền (amount), trạng thái (status). Những giao dịch lấy ra thành công là khớp (Matched), những giao dịch dư bên này hoặc bên kia là lệch (Mismatched/Exception).

**Phương án 2: Đối soát bằng cơ sở dữ liệu (SQL JOIN)**

- **Luồng hoạt động:** Dữ liệu file đối soát từ Visa/Mastercard được nạp (import/load) vào một bảng tạm (Staging Table) nằm trong cùng một Database Engine với dữ liệu Core (hoặc tại Data Warehouse/ODS).
- **So khớp:** Sử dụng các câu lệnh SQL (như `FULL OUTER JOIN`, `INNER JOIN`) dựa trên khóa đối soát (RRN, ARN). Cơ sở dữ liệu sẽ tự động sử dụng các thuật toán tối ưu (như Hash Join, Merge Join) để trả về các tập kết quả: Khớp, Thừa bên Core, Thừa bên Visa, Sai lệch số tiền...

---

### 2 & 3. Bảng so sánh hai phương án

| Tiêu chí                           | Phương án 1 (Java Collection - In-Memory)                                                                                                               | Phương án 2 (Database - SQL JOIN)                                                                                                    |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------- |
| **Hiệu năng (Performance)**        | Có thể rất nhanh (vì so sánh trên RAM) **NHƯNG** dễ bị chậm đột biến do Garbage Collection (GC) khi dọn dẹp hàng triệu Object.                          | Ổn định. Phụ thuộc vào Disk I/O và cấu hình Index, nhưng Database Engine có thuật toán Join tối ưu rất tốt.                          |
| **Mức sử dụng RAM (Memory Usage)** | **Cực kỳ cao**. 5 triệu giao dịch tạo ra hàng triệu Object (chưa tính String overhead). Tiêu tốn hàng Gigabyte RAM. Nguy cơ `OutOfMemoryError` cao.     | **Thấp/Kiểm soát được** ở tầng Application. DB tự quản lý bộ đệm (Buffer Pool), ứng dụng Java chỉ cần lấy kết quả (Fetch size).      |
| **Độ phức tạp triển khai**         | **Phức tạp**. Phải tự viết logic thuật toán so khớp, tự xử lý sai số làm tròn, lệch Timezone. Rất dễ có bug logic (đặc biệt khi dữ liệu trùng lặp key). | **Đơn giản**. SQL sinh ra để xử lý tập hợp. Câu lệnh `JOIN` mô tả đúng bản chất đối soát. Thay đổi logic cực kỳ nhanh chóng.         |
| **Khả năng mở rộng (Scalability)** | **Kém**. Khi giao dịch tăng lên 10-20 triệu, bắt buộc phải tăng RAM server (Scale-up) hoặc thiết kế thuật toán chia lô (Batch/Chunking) cực kỳ đau đầu. | **Rất tốt**. Cơ sở dữ liệu giải quyết hàng chục triệu record dễ dàng nhờ Table Partitioning, Indexing, hoặc đẩy sang Data Warehouse. |
| **Vận hành với 5 triệu GD/ngày**   | Rất rủi ro, mong manh. Đòi hỏi cấu hình JVM Tuning cực kỳ chuyên sâu. Khó tra cứu lại nếu đối soát bị chết giữa chừng.                                  | Vận hành nhàn hạ, chuẩn công nghiệp. Dữ liệu đối soát lưu sẵn ở DB, dễ dàng tra soát (Dispute) bằng tay sau khi chạy tool.           |

---

### 4. Khuyến nghị của Kiến trúc sư

Với sản lượng 5 triệu giao dịch/ngày trong hệ thống tài chính, **tôi kiên quyết loại bỏ Phương án 1 và chỉ định sử dụng Phương án 2 (hoặc các biến thể Data Warehouse / ETL Batching)**.

**Lý do cốt lõi:**

1. **Độ an toàn và Không mất mát (Durability):** Hệ thống tài chính cấm kị việc sập vì tràn RAM. Nếu dùng Java Collection, 5 triệu object có thể ngốn 3GB - 6GB RAM. Nếu xử lý chết giữa chừng, toàn bộ công sức parse dữ liệu bay màu. Với Database, transaction được lưu trữ an toàn, tiến trình có thể tạm dừng và chạy tiếp (restartable).
2. **Năng lực cốt lõi của RDBMS:** Đối soát bản chất là bài toán "So sánh giao của hai tập hợp" (Set Theory). Cơ sở dữ liệu quan hệ (RDBMS) đã được các nhà khoa học tối ưu hóa hơn 40 năm qua cho bài toán JOIN. Việc tự viết lại vòng lặp `for / if-else / HashMap` trong Java là một sự lãng phí và "reinvent the wheel" (phát minh lại bánh xe) kém hiệu quả.
3. **Phục vụ Tra soát nghiệp vụ (Dispute Management):** Đối soát không chỉ là code chạy xong báo "Lệch 100 giao dịch". Kế toán viên cần vào xem 100 giao dịch đó là gì, tại sao lệch. Nếu dùng Database, dữ liệu Visa đã nằm trong bảng Staging, Kế toán chỉ cần viết câu Query hoặc dùng tool nội bộ móc vào DB để xem. Nếu dùng In-Memory, dữ liệu file biến mất sau khi ứng dụng chạy xong, kế toán không có chỗ nào để đối chiếu chéo.
4. **Mở rộng trong tương lai:** Các tổ chức tín dụng luôn mong đợi tăng trưởng. 5 triệu có thể lên 10 triệu hoặc 50 triệu. Kiến trúc đẩy vào DB (hoặc đẩy sang Hadoop/Spark/Data Warehouse ở cấp cao hơn) là kiến trúc chịu tải phân tán, trong khi nhồi vào RAM của một Java Application là thiết kế nút thắt cổ chai (monolithic bottleneck).

**Tóm lại:** Hãy nạp file Visa/Mastercard vào bảng staging (ví dụ: `visa_reconciliation_staging`), đánh Index trên RRN/TraceID, và dùng một Stored Procedure hoặc Spring Batch với `JdbcPagingItemReader` chạy luồng SQL JOIN để xử lý. Vừa an toàn, vừa minh bạch, lại ngủ ngon.

---

## BƯỚC 2 - Prompt gửi AI

```text
(Sử dụng Prompt Bước 2)
```

### AI Response

Chào bạn, đây là một tình huống (What-if scenario) cực kỳ kinh điển và thường xuyên gây "đau đầu" nhất trong các dự án làm cổng thanh toán quốc tế (Payment Gateway) và lõi ngân hàng.

Dưới góc nhìn của một Senior Java Architect, tôi sẽ bóc tách vấn đề này từ mức rủi ro nghiệp vụ cho đến chi tiết mã nguồn triển khai.

### 1. Phân tích rủi ro khi đối soát sai múi giờ (Timezone Risk)

Trong hệ thống tài chính, thời điểm (Timestamp) quyết định dòng tiền. Việc đối soát chênh lệch múi giờ gây ra hệ lụy dây chuyền:

- **Lệch "Giả" xuyên ngày (Cross-day Mismatch):** Nếu hệ thống cắt chốt ngày (Cut-off time) vào 23:59:59 mỗi ngày theo Local Time (GMT+7) mà không chuẩn hóa, giao dịch lúc `01:00:00 (GMT+7) ngày 1/8` của Core sẽ nằm trong file đối soát ngày 1/8. Tuy nhiên, tổ chức thẻ (Visa) cắt chốt theo UTC, giao dịch này ghi nhận là `18:00:00 (UTC) ngày 31/7` và bị đẩy vào file đối soát ngày 31/7. Hệ quả là cả hai ngày 31/7 và 1/8 hệ thống đều báo lệch hàng triệu giao dịch, mặc dù thực chất dòng tiền không hề mất.
- **Rủi ro vận hành Kế toán:** Kế toán ngân hàng không thể khớp sổ cái (General Ledger) cuối ngày. Các báo cáo thanh khoản nội bộ và báo cáo gửi Ngân hàng Nhà nước bị sai lệch nghiêm trọng.
- **Gian lận (Fraud/Double Spending):** Kẻ gian có thể lợi dụng khoảng hở chênh lệch múi giờ giữa các cụm máy chủ trong lúc đồng bộ để thực hiện rút tiền hai lần mà hệ thống fraud detection không bắt kịp vì sai lệch tham chiếu thời gian.

### 2. Giải thích cách sử dụng Java 8 Date Time API

Trước Java 8, `java.util.Date` là một thảm họa vì nó không rõ ràng về khái niệm múi giờ (lúc in ra phụ thuộc vào múi giờ của hệ điều hành server) và không an toàn luồng (non thread-safe).

Java 8 giới thiệu gói `java.time` (dựa trên Joda-Time), định hình ranh giới rất rõ ràng:

- **`LocalDateTime`**: Chỉ là "mặt đồng hồ" gắn trên tường (ví dụ: 10 giờ sáng), không gắn với tọa độ địa lý nào. **Cấm kị** dùng `LocalDateTime` để lưu log hoặc đối soát giao dịch quốc tế vì nó thiếu ngữ cảnh múi giờ (Offset/Zone).
- **`Instant`**: Điểm thời gian tuyệt đối trên trục thời gian vũ trụ (tính bằng milli/nanoseconds từ Epoch 1970-01-01T00:00:00Z).
- **`ZonedDateTime`** / **`OffsetDateTime`**: Sự kết hợp giữa "mặt đồng hồ" và "múi giờ/độ lệch", giúp biểu diễn một điểm thời gian tuyệt đối nhưng vẫn thân thiện với con người tại một vị trí địa lý.

### 3 & 4. Minh họa bằng ZonedDateTime và Chuẩn hóa về UTC

Nguyên tắc vàng trong kiến trúc phân tán: **Luôn lưu trữ (Store) và So khớp (Compare) bằng UTC. Chỉ chuyển đổi sang Local Time ở lớp Giao diện (Presentation Layer) khi hiển thị cho người dùng.**

Khi chạy file đối soát ETL, ta cần đọc chuỗi thời gian từ Core và Visa, parse chúng sang `ZonedDateTime` và dùng phương thức `.withZoneSameInstant(ZoneOffset.UTC)` để ép tất cả về chung một hệ quy chiếu là UTC (hoặc chuyển hẳn thành kiểu `Instant`) trước khi ghi vào Database Staging (Bảng tạm) để SQL tiến hành JOIN.

### 5. Code Java minh họa

Dưới đây là mã nguồn minh họa cách chuẩn hóa và so sánh chính xác tuyệt đối điểm thời gian (Absolute Moment).

```java
import java.time.Instant;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

public class TimezoneReconciliation {

    public static void main(String[] args) {

        // Dữ liệu thô từ 2 hệ thống
        String coreTimeRaw = "2025-08-01T01:00:00+07:00"; // Định dạng ISO có offset
        String visaTimeRaw = "2025-07-31T18:00:00Z";       // Hậu tố 'Z' là Zulu time (UTC)

        // 1. Parse sang ZonedDateTime (Lưu ý: Không dùng LocalDateTime)
        ZonedDateTime coreTime = ZonedDateTime.parse(coreTimeRaw);
        ZonedDateTime visaTime = ZonedDateTime.parse(visaTimeRaw);

        // 2. SO SÁNH TRỰC TIẾP TRÊN JAVA
        // Hàm isEqual() so sánh thời điểm tuyệt đối (epoch-second) thay vì so sánh chuỗi
        boolean isExactSameMoment = coreTime.isEqual(visaTime);
        System.out.println("Hai thời điểm này có khớp nhau không? -> " + isExactSameMoment); // Kết quả: true

        // 3. CHUẨN HÓA VỀ UTC TRƯỚC KHI LƯU VÀO DATABASE STAGING
        // Biến Local (GMT+7) thành Absolute (UTC)
        ZonedDateTime coreTimeUtc = coreTime.withZoneSameInstant(ZoneOffset.UTC);
        ZonedDateTime visaTimeUtc = visaTime.withZoneSameInstant(ZoneOffset.UTC);

        // Hoặc cách tối ưu nhất ở tầng Backend: Chuyển về đối tượng Instant (Luôn là UTC)
        Instant coreInstant = coreTime.toInstant();
        Instant visaInstant = visaTime.toInstant();

        // 4. In ra để lưu DB
        System.out.println("-------------------------------------------------");
        System.out.println("Dữ liệu chuẩn hóa lưu DB (ISO_INSTANT):");
        System.out.println("Core normalized: " + DateTimeFormatter.ISO_INSTANT.format(coreInstant));
        System.out.println("Visa normalized: " + DateTimeFormatter.ISO_INSTANT.format(visaInstant));
    }
}
```

### 6. Lợi ích tối hậu của UTC trong hệ thống Tài chính

Việc chuẩn hóa "Every system ticks to UTC" mang lại 3 giá trị kiến trúc sinh tử:

1. **Tránh bẫy Giờ mùa hè (Daylight Saving Time - DST):** Nếu Core Banking liên kết với một ví điện tử châu Âu, họ đổi giờ vào mùa hè. Nếu lưu local time, sẽ có 1 giờ bị lặp lại hoặc biến mất trong cơ sở dữ liệu làm hỏng toàn bộ logic sổ phụ kế toán. UTC không bao giờ có khái niệm thay đổi DST.
2. **Đồng bộ hóa Microservices phân tán (Causality & Ordering):** Khi ngân hàng chuyển dịch lên Cloud (AWS/GCP), các node xử lý giao dịch (pod/container) có thể nằm ở các region khác nhau (VD: 1 cụm ở Singapore, 1 cụm ở Nhật Bản). Nếu đẩy log bằng UTC lên Centralized Logging (ELK/Splunk), đội ngũ vận hành mới ghép nối được đúng trật tự giao dịch (Traceability) từ lúc quẹt thẻ đến lúc core ghi nhận.
3. **Tiêu chuẩn ISO-8583 / ISO-20022:** Các chuẩn giao thức tài chính toàn cầu luôn vận hành xoay quanh trục thời gian GMT/UTC. Thiết kế hệ thống tuân thủ UTC ngay từ ngày đầu giúp ngân hàng dễ dàng hội nhập với SWIFT, Napas, JCB mà không tốn chi phí xây dựng lớp Adapter chuyển đổi múi giờ cồng kềnh.

---

## BƯỚC 3 - Prompt gửi AI

```text
(Sử dụng Prompt Bước 3)
```

### AI Response

Chào bạn, với tư cách là một Senior Java Developer và Spring Boot Developer, tôi sẽ thiết kế Service đối soát này sao cho thuật toán tối ưu nhất (giảm độ phức tạp từ O(N^2) xuống O(N) nhờ cấu trúc dữ liệu `Map`) và tuân thủ chặt chẽ các yêu cầu nghiệp vụ bạn đặt ra.

Dưới đây là phần phân tích chi tiết trước khi sinh code.

---

### A. Phân tích bài toán

- **Mục tiêu**: So khớp 2 danh sách giao dịch (Core và Partner) một cách chính xác và hiệu quả.
- **Vấn đề hiệu năng**: Không dùng 2 vòng lặp lồng nhau (nested loop) vì sẽ làm hiệu năng tuột dốc O(N^2). Cách tốt nhất là nạp `partnerTxns` vào bộ nhớ dưới dạng một `HashMap` với key là `transactionId` giúp tốc độ tra cứu là O(1).
- **So khớp**:
  1. Duyệt qua `coreTxns`. Với mỗi phần tử, tìm nó trong `HashMap` của đối tác.
  2. Nếu không tìm thấy $\rightarrow$ Log cảnh báo (Có ở Core nhưng mất ở Partner).
  3. Nếu tìm thấy $\rightarrow$ Gỡ bỏ nó khỏi `HashMap` (để đánh dấu là đã check). Sau đó tiến hành chuẩn hóa thời gian UTC, so sánh `amount` và `status`.
  4. Sau khi duyệt hết Core, các giao dịch **còn sót lại** trong `HashMap` chính là các giao dịch có ở Partner nhưng Core không có $\rightarrow$ Log cảnh báo.

---

### B. Pseudocode

```text
HÀM reconcile(coreTxns, partnerTxns):
    1. Chuyển partnerTxns thành bảng băm partnerMap <transactionId, Transaction>
    2. Khởi tạo danh sách lỗi errors = []

    3. CHO MỖI coreTxn TRONG coreTxns:
        txId = coreTxn.transactionId
        partnerTxn = lấy giá trị từ partnerMap bằng txId

        NẾU partnerTxn LÀ NULL:
            Ghi log cảnh báo: "Có ở Core nhưng không có ở Partner"
            BỎ QUA vòng lặp này, sang phần tử tiếp theo

        GỠ BỎ (Remove) txId khỏi partnerMap

        // Chuẩn hóa thời gian (Yêu cầu 1)
        coreUtc = chuyển coreTxn.time về UTC
        partnerUtc = chuyển partnerTxn.time về UTC
        // (Tuỳ chọn) So sánh coreUtc và partnerUtc

        // So khớp Số tiền
        NẾU coreTxn.amount KHÁC partnerTxn.amount:
            thêm lỗi (AMOUNT_MISMATCH) vào errors

        // So khớp Trạng thái
        NẾU coreTxn.status KHÁC partnerTxn.status:
            thêm lỗi (STATUS_MISMATCH) vào errors

    4. KẾT THÚC VÒNG LẶP CORE. CHO MỖI partnerTxn CÒN LẠI TRONG partnerMap:
        Ghi log cảnh báo: "Có ở Partner nhưng không có ở Core"

    5. LƯU errors vào Database.
```

---

### C. Dry-run với dữ liệu mẫu

**Đầu vào:**

- Core:
  - T1: Amount 100, SUCCESS, Time (GMT+7)
  - T2: Amount 200, FAILED, Time (GMT+7)
  - T3: Amount 300, SUCCESS, Time (GMT+7)
- Partner:
  - T1: Amount 100, SUCCESS, Time (UTC)
  - T2: Amount 250, SUCCESS, Time (UTC)
  - T4: Amount 400, SUCCESS, Time (UTC)

**Luồng thực thi:**

- `partnerMap` khởi tạo chứa [T1, T2, T4].
- **Duyệt Core [T1]**: Tìm thấy trong `partnerMap`. Gỡ T1. So sánh Amount (100 = 100). Status (SUCCESS = SUCCESS). OK. (Map còn T2, T4).
- **Duyệt Core [T2]**: Tìm thấy trong `partnerMap`. Gỡ T2. So sánh Amount (200 $\neq$ 250) $\rightarrow$ Sinh lỗi `AMOUNT_MISMATCH`. So sánh Status (FAILED $\neq$ SUCCESS) $\rightarrow$ Sinh lỗi `STATUS_MISMATCH`. (Map còn T4).
- **Duyệt Core [T3]**: KHÔNG tìm thấy. $\rightarrow$ Log cảnh báo: "Không tìm thấy T3 ở đối tác".
- **Kết thúc duyệt Core.**
- **Duyệt Map còn lại**: Trong Map sót lại [T4]. $\rightarrow$ Log cảnh báo: "Không tìm thấy T4 trong Core".
- **Kết quả**: Ra được 2 bản ghi Error (của T2) và 2 dòng log cảnh báo.

---

### D. Mã nguồn Hoàn chỉnh (Java 17, Spring Boot, Lombok)

```java
package com.securebank.service;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

/**
 * Các Models được thiết kế dùng Java 17 Record
 * cho sự bất biến (immutability) và gọn gàng.
 */
record Transaction(
        String transactionId,
        double amount,
        String status,
        ZonedDateTime transactionTime
) {}

record ReconciliationError(
        String transactionId,
        String errorType,
        String coreValue,
        String partnerValue
) {}

@Slf4j // Lombok annotation sinh log tự động
@Service // Spring Boot stereotype
public class ReconciliationService {

    public void reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns) {
        log.info("Bắt đầu tiến trình đối soát. Số lượng giao dịch -> Core: {}, Partner: {}",
                 coreTxns.size(), partnerTxns.size());

        // 1. Chuyển list Partner thành Map để truy xuất O(1) theo ID
        Map<String, Transaction> partnerMap = partnerTxns.stream()
                .collect(Collectors.toMap(Transaction::transactionId, Function.identity()));

        List<ReconciliationError> errors = new ArrayList<>();

        // 2. Duyệt qua dữ liệu Core để so khớp
        for (Transaction coreTxn : coreTxns) {
            String txId = coreTxn.transactionId();
            Transaction partnerTxn = partnerMap.get(txId);

            if (partnerTxn == null) {
                // Xử lý Yêu cầu 3: Không tìm thấy giao dịch
                log.warn("[LỆCH 1 CHIỀU] Giao dịch ID [{}] có ở Core nhưng không tồn tại phía Partner.", txId);
                continue;
            }

            // Gỡ bỏ khỏi Map. Những phần tử cuối cùng sót lại trong Map là của riêng Partner.
            partnerMap.remove(txId);

            // 3. Chuẩn hóa thời gian về UTC bằng ZonedDateTime (Yêu cầu 1)
            ZonedDateTime coreUtcTime = normalizeToUtc(coreTxn.transactionTime());
            ZonedDateTime partnerUtcTime = normalizeToUtc(partnerTxn.transactionTime());

            // Logic tùy chọn thêm: Nếu lệch thời điểm (isEqual), có thể sinh cảnh báo.

            // 4. So khớp số tiền (Yêu cầu 4)
            // Lưu ý: So sánh double bằng Double.compare() thay vì dấu ==
            if (Double.compare(coreTxn.amount(), partnerTxn.amount()) != 0) {
                errors.add(new ReconciliationError(
                        txId, "AMOUNT_MISMATCH",
                        String.valueOf(coreTxn.amount()),
                        String.valueOf(partnerTxn.amount())
                ));
            }

            // 5. So khớp trạng thái (Yêu cầu 5)
            if (!coreTxn.status().equalsIgnoreCase(partnerTxn.status())) {
                errors.add(new ReconciliationError(
                        txId, "STATUS_MISMATCH",
                        coreTxn.status(),
                        partnerTxn.status()
                ));
            }
        }

        // 6. Xử lý các giao dịch chỉ có ở Partner
        for (String remainingTxId : partnerMap.keySet()) {
            log.warn("[LỆCH 1 CHIỀU] Giao dịch ID [{}] có ở phía Partner nhưng không tồn tại trong Core.", remainingTxId);
        }

        // 7. Xử lý kết quả lưu lỗi
        if (!errors.isEmpty()) {
            log.error("Phát hiện {} lỗi sai lệch dữ liệu (Status / Amount). Chuẩn bị lưu bản ghi lỗi...", errors.size());
            // TODO: Gọi repository để lưu errors vào DB
            // errorRepository.saveAll(errors);
        } else {
            log.info("Khớp 100%! Không phát hiện sai lệch về tiền hay trạng thái trong tập dữ liệu chung.");
        }
    }

    /**
     * Helper method: Chuẩn hóa mọi ZonedDateTime về chuẩn UTC
     */
    private ZonedDateTime normalizeToUtc(ZonedDateTime originalTime) {
        if (originalTime == null) return null;
        return originalTime.withZoneSameInstant(ZoneOffset.UTC);
    }
}
```

---

# Kết luận

Quy trình 3 bước giúp giải quyết đầy đủ bài toán đối soát giao dịch:

- Chọn kiến trúc phù hợp.
- Xử lý rủi ro lệch múi giờ bằng UTC.
- Sinh mã nguồn dịch vụ đối soát đạt chuẩn doanh nghiệp với Spring Boot, Java 17 và Lombok @Slf4j.