# BÁO CÁO BÀI TẬP: TỐI ƯU PROMPT & BẢO MẬT THÔNG TIN NHẠY CẢM

- **Môn học:** Năng suất lập trình với AI (Lesson 4)
- **Bài tập:** Bài 2 - Tối ưu Prompt bảo mật trong tích hợp VNPay
- **Học viên:** Nguyễn Việt Nam
- **Mã số sinh viên:** B24DTCN254

---

## 1. NỘI DUNG PROMPT SAU KHI TỐI ƯU

> **Prompt tối ưu hóa bảo mật:**
> 
> "Tôi đang phát triển tính năng thanh toán trực tuyến qua cổng VNPay bằng ngôn ngữ Java. Hãy viết giúp tôi lớp `VNPayPaymentService` hoàn chỉnh để xử lý giao dịch.
> 
> **Yêu cầu kỹ thuật và Bảo mật nghiêm ngặt:**
> 1. **Tuyệt đối không hardcode** API Key, Hash Secret, URL cấu hình hoặc bất kỳ thông tin nhạy cảm nào vào bên trong mã nguồn. 
> 2. Hãy sử dụng cơ chế nạp cấu hình bảo mật từ biến môi trường (Environment Variables) thông qua hàm `System.getenv()` để lấy các giá trị như `VNPAY_HASH_SECRET` và `VNPAY_URL`.
> 3. Để đảm bảo an toàn hệ thống khi vận hành, hãy viết thêm logic kiểm tra (validation) theo cơ chế **Fail-Fast**: Nếu bất kỳ biến môi trường nào bị thiếu (nhận giá trị `null` hoặc chuỗi rỗng), hệ thống phải lập tức ném ra ngoại lệ `IllegalStateException` kèm thông báo chi tiết để ngăn chặn ứng dụng chạy sai cấu hình.
> 4. Viết một phương thức mẫu `createPaymentUrl(String orderId, long amount)` để mô tả luồng khởi tạo thanh toán cơ bản bằng các tham số truyền vào."

---

## 2. ĐOẠN MÃ NGUỒN JAVA HOÀN CHỈNH & AN TOÀN (AI GENERATED)

```java
package com.library.config;

import java.util.HashMap;
import java.util.Map;

/**
 * Service xử lý tích hợp thanh toán với cổng VNPay.
 * Giải pháp thiết kế tuân thủ nguyên lý bảo mật, nạp thông tin qua Environment Variables.
 * * @author Nguyen Viet Nam (B24DTCN254)
 */
public class VNPayPaymentService {

    // Định nghĩa tên các khóa biến môi trường hệ thống
    private static final String ENV_VNP_HASH_SECRET = "VNPAY_HASH_SECRET";
    private static final String ENV_VNP_URL = "VNPAY_URL";

    private final String hashSecret;
    private final String vnpUrl;

    /**
     * Khởi tạo dịch vụ và tự động kiểm tra cấu hình môi trường.
     */
    public VNPayPaymentService() {
        // 1. Nạp cấu hình từ môi trường runtime một cách an toàn
        this.hashSecret = System.getenv(ENV_VNP_HASH_SECRET);
        this.vnpUrl = System.getenv(ENV_VNP_URL);

        // 2. Chốt chặn bảo mật - Kiểm tra tính hợp lệ ngay khi ứng dụng khởi chạy
        validateConfiguration();
    }

    /**
     * Kiểm tra cấu hình hệ thống (Guard Clauses).
     */
    private void validateConfiguration() {
        if (this.hashSecret == null || this.hashSecret.trim().isEmpty()) {
            throw new IllegalStateException("CRITICAL SECURITY ERROR: Biến môi trường '" 
                    + ENV_VNP_HASH_SECRET + "' chưa được cấu hình trên hệ thống!");
        }
        if (this.vnpUrl == null || this.vnpUrl.trim().isEmpty()) {
            throw new IllegalStateException("CRITICAL CONFIGURATION ERROR: Biến môi trường '" 
                    + ENV_VNP_URL + "' chưa được cấu hình trên hệ thống!");
        }
    }

    /**
     * Khởi tạo URL thanh toán gửi sang phía VNPay Gateway.
     */
    public String createPaymentUrl(String orderId, long amount) {
        Map<String, String> vnpParams = new HashMap<>();
        vnpParams.put("vnp_Version", "2.1.0");
        vnpParams.put("vnp_Command", "pay");
        vnpParams.put("vnp_TxnRef", orderId);
        vnpParams.put("vnp_Amount", String.valueOf(amount * 100)); // Cần nhân 100 theo cấu trúc VNPay
        vnpParams.put("vnp_OrderInfo", "Thanh toan phi phat/muon sach - Don hang #" + orderId);
        
        StringBuilder urlBuilder = new StringBuilder(this.vnpUrl);
        urlBuilder.append("?").append("vnp_TxnRef=").append(orderId);
        urlBuilder.append("&amount=").append(amount * 100);
        urlBuilder.append("&secureHash=[COMPUTED_HMAC_SHA512_WITH_SECRET_FROM_RAM]"); 

        return urlBuilder.toString();
    }
}