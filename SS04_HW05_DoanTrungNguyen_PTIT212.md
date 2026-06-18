# **1\. Ý đồ thiết kế quy trình 2 bước**

Mục tiêu của quy trình là không chỉ yêu cầu AI sinh code mà còn kiểm chứng chất lượng thuật toán bằng một vòng đánh giá độc lập.

* **Bước 1 (Code Generation):** Yêu cầu AI sinh mã nguồn Java đúng nghiệp vụ Fraud Detection, ưu tiên tính đúng đắn của chức năng.  
* **Bước 2 (Performance Audit):** Đóng vai chuyên gia tối ưu thuật toán để rà soát code ở Bước 1, tìm điểm nghẽn hiệu năng và đề xuất phiên bản tối ưu hơn.

Quy trình này mô phỏng đúng cách làm việc thực tế:

Code Generation

       ↓

Code Review

       ↓

Performance Audit

       ↓

Refactor & Optimize

# **2\. Prompt sinh mã nguồn (Bước 1\)**

Hãy đóng vai một Java Backend Developer có kinh nghiệm trong lĩnh vực FinTech.

Nhiệm vụ:

Xây dựng lớp FraudDetector với phương thức:

public Set detectFraud(List transactions)

Mục tiêu:

Phát hiện các giao dịch đáng ngờ theo các quy tắc:

1. Giao dịch có số tiền lớn hơn 100,000,000 VND phải bị đánh dấu đáng ngờ.  
2. Nếu tồn tại hai giao dịch liên tiếp trên cùng cardId:  
   * Khác location  
   * Khoảng cách thời gian dưới 10 phút

thì cả hai giao dịch đều bị đánh dấu đáng ngờ.

Bối cảnh:

Entity Transaction gồm:

* String transactionId  
* String cardId  
* double amount  
* String location  
* LocalDateTime transactionTime

Ràng buộc:

* Sử dụng Java 8+  
* Sử dụng LocalDateTime và Duration  
* Xử lý:  
  * transactions \== null  
  * transactions rỗng  
  * location bị null hoặc rỗng  
  * transactionTime bị null  
* Không làm thay đổi dữ liệu đầu vào  
* Trả về Set chứa các giao dịch đáng ngờ

Định dạng đầu ra:

1. Giải thích ngắn thuật toán.  
2. Mã nguồn Java hoàn chỉnh.  
3. Phân tích độ phức tạp thời gian và bộ nhớ.

# **3\. Prompt kiểm chứng chéo hiệu năng (Bước 2\)**

Hãy đóng vai Chuyên gia Tối ưu Thuật toán Java (Java Performance Auditor).

Tôi sẽ cung cấp mã nguồn FraudDetector đã được sinh ở bước trước.

Nhiệm vụ:

1. Phân tích độ phức tạp thời gian hiện tại.  
2. Xác định các đoạn code gây ra O(N²).  
3. Đánh giá tác động khi dữ liệu tăng lên 10,000 giao dịch.  
4. Đề xuất giải pháp tối ưu.

Yêu cầu tối ưu:

* Gom nhóm giao dịch theo cardId.  
* Sắp xếp giao dịch của từng card theo transactionTime.  
* Chỉ so sánh các giao dịch lân cận thay vì duyệt toàn bộ.  
* Giảm độ phức tạp từ O(N²) xuống O(N log N).  
* Giữ nguyên nghiệp vụ Fraud Detection.  
* Không thay đổi chữ ký hàm detectFraud().

Định dạng đầu ra:

1. Phân tích điểm nghẽn hiệu năng.  
2. So sánh Big-O trước và sau tối ưu.  
3. Mã nguồn Java đã tối ưu hoàn chỉnh.  
4. Giải thích vì sao thuật toán mới tốt hơn.

# **4\. Minh chứng thực tế \- Log Chat Bước 1**

### **User**

\[Prompt Code Generation ở trên\]

### **AI**

Thuật toán:

\- Kiểm tra giao dịch lớn hơn 100 triệu.

\- Duyệt từng giao dịch.

\- So sánh với tất cả giao dịch khác cùng cardId.

\- Nếu khác location và cách nhau dưới 10 phút thì đánh dấu đáng ngờ.

Độ phức tạp:

O(N²)

public class FraudDetector {

    public Set\<Transaction\> detectFraud(List\<Transaction\> transactions) {

        Set\<Transaction\> result \= new HashSet\<\>();

        if (transactions \== null || transactions.isEmpty()) {

            return result;

        }

        for (Transaction tx : transactions) {

            if (tx.getAmount() \> 100\_000\_000) {

                result.add(tx);

            }

        }

        for (int i \= 0; i \< transactions.size(); i++) {

            Transaction t1 \= transactions.get(i);

            for (int j \= i \+ 1; j \< transactions.size(); j++) {

                Transaction t2 \= transactions.get(j);

                if (\!t1.getCardId().equals(t2.getCardId())) {

                    continue;

                }

                if (t1.getLocation() \== null ||

                    t2.getLocation() \== null) {

                    continue;

                }

                long minutes \=

                    Math.abs(

                        Duration.between(

                            t1.getTransactionTime(),

                            t2.getTransactionTime()

                        ).toMinutes()

                    );

                if (minutes \< 10 &&

                    \!t1.getLocation().equals(t2.getLocation())) {

                    result.add(t1);

                    result.add(t2);

                }

            }

        }

        return result;

    }

}

# **5\. Minh chứng thực tế \- Log Chat Bước 2**

### **User**

\[Prompt Performance Audit ở trên\]

Đây là code FraudDetector hiện tại:

(dán code ở Bước 1\)

### **AI**

Phân tích hiệu năng:

Điểm nghẽn:

for (i \= 0 ...)

    for (j \= i \+ 1 ...)

Đây là thuật toán O(N²).

Khi N \= 10.000:

≈ 50.000.000 phép so sánh

Điều này làm hệ thống chậm đáng kể.

Đề xuất:

\- Nhóm theo cardId.

\- Sort theo transactionTime.

\- Chỉ so sánh các giao dịch liền kề.

Độ phức tạp mới:

Grouping: O(N)

Sorting: O(N log N)

Tổng thể: O(N log N)

### **Mã nguồn tối ưu AI sinh ra**

import java.time.Duration;

import java.util.\*;

import java.util.stream.Collectors;

public class FraudDetector {

    public Set\<Transaction\> detectFraud(List\<Transaction\> transactions) {

        Set\<Transaction\> result \= new HashSet\<\>();

        if (transactions \== null || transactions.isEmpty()) {

            return result;

        }

        for (Transaction tx : transactions) {

            if (tx \== null) {

                continue;

            }

            if (tx.getAmount() \> 100\_000\_000) {

                result.add(tx);

            }

        }

        Map\<String, List\<Transaction\>\> grouped \=

                transactions.stream()

                        .filter(Objects::nonNull)

                        .filter(t \-\> t.getCardId() \!= null)

                        .collect(Collectors.groupingBy(

                                Transaction::getCardId

                        ));

        for (List\<Transaction\> cardTransactions

                : grouped.values()) {

            cardTransactions.sort(

                    Comparator.comparing(

                            Transaction::getTransactionTime

                    )

            );

            for (int i \= 1;

                 i \< cardTransactions.size();

                 i++) {

                Transaction prev \=

                        cardTransactions.get(i \- 1);

                Transaction curr \=

                        cardTransactions.get(i);

                if (prev.getLocation() \== null ||

                    curr.getLocation() \== null) {

                    continue;

                }

                long minutes \=

                        Duration.between(

                                prev.getTransactionTime(),

                                curr.getTransactionTime()

                        ).toMinutes();

                if (minutes \< 10 &&

                    \!prev.getLocation()

                         .equals(curr.getLocation())) {

                    result.add(prev);

                    result.add(curr);

                }

            }

        }

        return result;

    }

}

# **Kết quả cuối cùng**

* **Bước 1:** AI sinh code đúng nghiệp vụ nhưng dùng thuật toán duyệt lồng nhau **O(N²)**.  
* **Bước 2:** AI đóng vai Performance Auditor để phát hiện điểm nghẽn.  
* Sau tối ưu:  
  * Gom nhóm theo `cardId`.  
  * Sắp xếp theo `transactionTime`.  
  * So sánh giao dịch lân cận.  
* Độ phức tạp giảm từ:

O(N²)

↓

O(N log N)

Đây là ví dụ hoàn chỉnh của quy trình **Code Generation → Performance Audit → Optimization** bằng kỹ thuật Prompt Engineering và Iterative Prompting.

