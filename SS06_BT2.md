# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought)

## 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong hệ thống tài chính/kế toán
Trong các hệ thống thương mại điện tử, việc xác định đúng thứ tự tính toán (Order of Operations) đối với giá cả, chiết khấu và thuế không chỉ là vấn đề toán học mà còn là vấn đề sống còn về **pháp lý và lợi nhuận**:
- **Tính thuế sai pháp luật:** Theo quy định, Thuế VAT (Thuế giá trị gia tăng) thường phải được tính trên **giá bán thực tế** mà khách hàng phải trả (sau khi đã trừ các khoản chiết khấu thương mại). Nếu tính thuế trên giá gốc, sau đó mới trừ chiết khấu, công ty sẽ nộp thuế nhiều hơn phần doanh thu thực nhận, dẫn đến lỗ nặng.
- **Thất thoát từ "chiết khấu kép":** Nếu một chiết khấu % được tính dựa trên giá gốc ban đầu thay vì giá sau khi đã áp dụng các chiết khấu trước đó, số tiền giảm cho khách sẽ cao hơn rất nhiều so với ngân sách Marketing cho phép.
- **Điều kiện Freeship bị sai lệch:** Nếu lấy "tổng tiền gốc ban đầu" để xét duyệt điều kiện miễn phí vận chuyển (ví dụ: đơn > 1 triệu), công ty có thể sẽ phải chịu phí ship cho một đơn hàng mà khách chỉ thực trả 500k (do áp dụng quá nhiều mã giảm giá). Điều kiện luôn phải dựa trên giá trị sau chiết khấu.

---

## 2. Nội dung Prompt Chain-of-thought (CoT)

**[Persona]**: Đóng vai trò là một Chuyên gia Tài chính kiêm Senior Java Developer dày dặn kinh nghiệm trong việc xây dựng hệ thống Core Banking và E-commerce.
**[Context]**: Hệ thống SpeedyCart khi thanh toán đơn hàng phải áp dụng rất nhiều quy tắc tính toán chồng chéo: Tính tổng tiền gốc, Giảm giá sản phẩm (Product Discount), Mã giảm giá (Coupon), Chiết khấu thành viên (Loyalty), Phí vận chuyển (Shipping Fee) và Thuế (VAT). Nếu tính sai thứ tự sẽ gây thất thoát tài chính lớn.
**[Task]**: 
Hãy áp dụng tư duy từng bước (Chain-of-thought) bằng cách bắt đầu phân tích với cụm từ "Hãy suy nghĩ từng bước một:" để hoàn thành các yêu cầu:
1. Phân tích logic nghiệp vụ và sắp xếp thứ tự thực hiện đúng của 6 quy tắc trên.
2. Liệt kê công thức tính chi tiết cho từng bước.
3. Thực hiện chạy thử bằng tay (Dry-run) để tính tổng số tiền cuối cùng cho trường hợp sau:
   - Giỏ hàng: 2 sản phẩm A (giá gốc 400,000 VND/sp, giảm giá trực tiếp 10%) và 1 sản phẩm B (giá gốc 300,000 VND, không giảm).
   - Mã giảm giá: Khách nhập coupon giảm 50,000 VND (điều kiện: đơn hàng sau giảm giá sản phẩm phải >= 500,000 VND).
   - Hạng thành viên: Gold (được giảm 5% trên tổng tiền đã trừ coupon).
   - Vận chuyển: Khoảng cách 12km. Quy tắc: Dưới 10km mặc định 30,000 VND, mỗi km tiếp theo cộng 5,000 VND. Miễn phí vận chuyển nếu tổng tiền đơn hàng (sau chiết khấu, trước thuế) > 1,000,000 VND.
   - Thuế VAT: 10% tính trên tổng tiền sau khi đã trừ tất cả chiết khấu.
4. Dựa trên phân tích, viết class Java `OrderCalculator` chứa phương thức `calculateTotal(Order order)` sử dụng kiểu `BigDecimal` và `RoundingMode` chuẩn xác.
**[Format]**: Trình bày rõ ràng từng bước Dry-run (Bước -> Công thức -> Kết quả). Code Java cần có chú thích rõ ràng tại sao phải dùng `BigDecimal.multiply()` thay vì double bình thường.

---

## 3. Minh chứng chạy thực tế (Log phản hồi của AI)

*Chào bạn, hãy suy nghĩ từng bước một để giải quyết bài toán phức tạp này nhé:*

### Bước 1 & 2: Phân tích và Xác định thứ tự tính toán, Công thức

Để đảm bảo tính chính xác về mặt tài chính và thuế, thứ tự tính toán bắt buộc phải diễn ra theo quy trình rẽ nhánh như sau:
1. **Tổng tiền gốc (Subtotal):** Bằng tổng giá gốc của tất cả sản phẩm.
2. **Tổng sau giảm giá sản phẩm (Product Discounted Total):** Trừ đi % giảm giá của từng sản phẩm cụ thể.
3. **Tổng sau Mã giảm giá (Coupon Total):** Kiểm tra điều kiện đơn hàng >= 500k từ số tiền ở Bước 2. Nếu thỏa mãn thì trừ đi 50,000 VND.
4. **Tổng sau chiết khấu thành viên (Final Discounted Total):** Trừ tiếp 5% của hạng Gold trên số tiền nhận được ở Bước 3. Đây là giá trị cơ sở để xét Freeship và tính Thuế.
5. **Tính Phí vận chuyển (Shipping Fee):** Dựa vào số tiền ở Bước 4 để xét xem có > 1,000,000 VND hay không. Nếu không, tính phí dựa trên khoảng cách.
6. **Tính Thuế VAT (Tax):** Lấy giá trị ở Bước 4 nhân với 10%. (Lưu ý: VAT không tính trên phí vận chuyển).
7. **Tổng tiền thanh toán cuối cùng (Grand Total):** Bước 4 + Phí Vận Chuyển + Thuế VAT.

### Bước 3: Thực hiện Dry-run (Chạy thử bằng tay)

**1. Tính tổng tiền sau Giảm giá sản phẩm:**
- Sản phẩm A (2 chiếc): `(400,000 * 2) - 10% = 800,000 - 80,000 = 720,000 VND`.
- Sản phẩm B (1 chiếc): `300,000 VND`.
- Tổng sau giảm giá SP = `720,000 + 300,000 = 1,020,000 VND`.

**2. Áp dụng Mã giảm giá (Coupon):**
- Kiểm tra điều kiện: `1,020,000 >= 500,000` (Hợp lệ).
- Tổng sau Coupon = `1,020,000 - 50,000 = 970,000 VND`.

**3. Áp dụng Chiết khấu thành viên (Gold - 5%):**
- Mức giảm = `970,000 * 5% = 48,500 VND`.
- Tổng sau chiết khấu thành viên = `970,000 - 48,500 = 921,500 VND`.

**4. Xét Phí vận chuyển:**
- Kiểm tra Freeship: Tổng (921,500) > 1,000,000 là **Sai**. Không được Freeship.
- Khoảng cách: 12km.
- Phí 10km đầu = `30,000 VND`.
- Phí 2km tiếp theo = `2 * 5,000 = 10,000 VND`.
- Tổng phí vận chuyển = `30,000 + 10,000 = 40,000 VND`.

**5. Tính Thuế VAT (10%):**
- Thuế VAT = `921,500 * 10% = 92,150 VND`.

**6. Tính Tổng tiền cuối cùng (Grand Total):**
- Grand Total = `Tổng sau chiết khấu + VAT + Shipping` 
- Grand Total = `921,500 + 92,150 + 40,000 = 1,053,650 VND`.

*(Khách hàng sẽ phải thanh toán số tiền là 1,053,650 VND).*

### Bước 4: Mã nguồn Java (Sử dụng BigDecimal)

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class OrderCalculator {

    // Hằng số tính toán
    private static final BigDecimal COUPON_DISCOUNT = new BigDecimal("50000");
    private static final BigDecimal COUPON_MIN_ORDER = new BigDecimal("500000");
    private static final BigDecimal GOLD_DISCOUNT_RATE = new BigDecimal("0.05");
    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");
    private static final BigDecimal FREESHIP_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING = new BigDecimal("30000");
    private static final BigDecimal EXTRA_SHIPPING_PER_KM = new BigDecimal("5000");

    public BigDecimal calculateTotal(Order order) {
        // LUÔN DÙNG BigDecimal(String) VÀ KHÔNG DÙNG double ĐỂ TRÁNH SAI SỐ THẬP PHÂN
        // VÍ DỤ: 0.1 + 0.2 = 0.30000000000000004 TRONG DOUBLE

        BigDecimal productDiscountedTotal = BigDecimal.ZERO;

        // 1. Tính tổng tiền sau khi trừ Product Discount
        for (OrderItem item : order.getItems()) {
            BigDecimal lineTotal = item.getBasePrice().multiply(new BigDecimal(item.getQuantity()));
            BigDecimal discountAmount = lineTotal.multiply(item.getDiscountRate());
            BigDecimal itemTotalAfterDiscount = lineTotal.subtract(discountAmount);
            productDiscountedTotal = productDiscountedTotal.add(itemTotalAfterDiscount);
        }

        // 2. Áp dụng Coupon Code
        BigDecimal totalAfterCoupon = productDiscountedTotal;
        if (order.hasCoupon() && productDiscountedTotal.compareTo(COUPON_MIN_ORDER) >= 0) {
            totalAfterCoupon = totalAfterCoupon.subtract(COUPON_DISCOUNT);
        }

        // Đảm bảo tiền không bị âm
        totalAfterCoupon = totalAfterCoupon.max(BigDecimal.ZERO);

        // 3. Áp dụng Chiết khấu thành viên (Loyalty)
        BigDecimal totalAfterLoyalty = totalAfterCoupon;
        if ("GOLD".equals(order.getCustomerTier())) {
            BigDecimal loyaltyDiscount = totalAfterLoyalty.multiply(GOLD_DISCOUNT_RATE);
            totalAfterLoyalty = totalAfterLoyalty.subtract(loyaltyDiscount);
        }
        
        // Luôn làm tròn số tiền thành viên theo chuẩn ngân hàng HALF_UP
        totalAfterLoyalty = totalAfterLoyalty.setScale(0, RoundingMode.HALF_UP);

        // 4. Tính Phí vận chuyển
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (totalAfterLoyalty.compareTo(FREESHIP_THRESHOLD) <= 0) { // Nếu <= 1,000,000
            int distance = order.getDistance();
            shippingFee = BASE_SHIPPING;
            if (distance > 10) {
                int extraKm = distance - 10;
                shippingFee = shippingFee.add(EXTRA_SHIPPING_PER_KM.multiply(new BigDecimal(extraKm)));
            }
        }

        // 5. Tính Thuế VAT (Tính trên tổng tiền sau chiết khấu)
        BigDecimal vat = totalAfterLoyalty.multiply(VAT_RATE).setScale(0, RoundingMode.HALF_UP);

        // 6. Tính Tổng tiền cuối cùng
        BigDecimal grandTotal = totalAfterLoyalty.add(vat).add(shippingFee);

        return grandTotal;
    }
}

// Dummy classes for Context
class Order {
    private List<OrderItem> items;
    private boolean hasCoupon;
    private String customerTier;
    private int distance;

    // Getters and setters omitted for brevity...
    public List<OrderItem> getItems() { return items; }
    public boolean hasCoupon() { return hasCoupon; }
    public String getCustomerTier() { return customerTier; }
    public int getDistance() { return distance; }
}

class OrderItem {
    private BigDecimal basePrice;
    private int quantity;
    private BigDecimal discountRate;

    // Getters and setters omitted for brevity...
    public BigDecimal getBasePrice() { return basePrice; }
    public int getQuantity() { return quantity; }
    public BigDecimal getDiscountRate() { return discountRate; }
}
```
