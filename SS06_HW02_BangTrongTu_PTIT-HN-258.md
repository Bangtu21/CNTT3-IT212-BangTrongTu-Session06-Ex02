1. Tầm quan trọng của thứ tự ưu tiên tính toán trong các nghiệp vụ kế toán/tài chính
- Trong các hệ thống thương mại điện tử, thứ tự áp dụng khuyến mãi, thuế và phí vận chuyển là yếu tố cực kỳ quan trọng vì:
  + Đảm bảo tính hợp pháp: Thuế VAT thường được tính trên giá trị hàng hóa sau khi đã áp dụng các chương trình giảm giá hợp lệ.
  + Đảm bảo tính nhất quán nghiệp vụ: Mỗi loại khuyến mãi có phạm vi áp dụng khác nhau (sản phẩm, đơn hàng, khách hàng thành viên).
  + Tránh thất thoát doanh thu: Nếu áp dụng sai thứ tự, doanh nghiệp có thể giảm giá nhiều hơn quy định.
  + Tránh khiếu nại khách hàng: Cùng một đơn hàng nhưng tính ra nhiều kết quả khác nhau sẽ làm mất uy tín hệ thống.
  + Dễ kiểm toán và đối soát: Mọi bước tính toán đều có thể giải trình rõ ràng.
2. Promt tự thiết kế:
- Vai trò: Hãy đóng vai trò Chuyên gia Business Analyst và Senior Java Backend Developer có kinh nghiệm thiết kế hệ thống thương mại điện tử quy mô lớn.
- Mục tiêu: Phân tích và xây dựng thuật toán tính tổng tiền thanh toán cuối cùng cho đơn hàng trên hệ thống SpeedyCart. Mục tiêu là xác định chính xác thứ tự thực hiện các quy tắc khuyến mãi, thuế và phí vận chuyển, sau đó sinh ra mã nguồn Java đảm bảo đúng logic nghiệp vụ và không phát sinh sai lệch tài chính.
- Ngữ cảnh: 
  + Tính tổng tiền gốc của giỏ hàng.
  + Áp dụng Product Discount (giảm giá trực tiếp trên sản phẩm).
  + Áp dụng Coupon Code
  + Áp dụng Loyalty Discount
  + Tính VAT 10%
  + Tính phí vận chuyển
- Ràng buộc:
  + Thứ tự áp dụng các bước phải được xác định rõ ràng.
  + Mỗi bước tính toán phải được kiểm tra và xác nhận trước khi chuyển sang bước tiếp theo.
  + Mã nguồn Java phải tuân thủ các nguyên tắc lập trình hướng đối tượng, dễ bảo trì và mở rộng.
  + Cần có các unit test để đảm bảo tính chính xác của từng bước tính toán.
- Định dạng và quy trình:
    + Trình bày phân tích theo từng bước rõ ràng.
    + Sinh sơ đồ ASCII minh họa luồng tính toán.
    + Sinh mã nguồn Java hoàn chỉnh với các lớp, phương thức và unit test.
    + Nêu rõ Best Practice cho hệ thống production quy mô lớn.
3. AI phản hồi:
   import java.math.BigDecimal;
   import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_RATE =
            new BigDecimal("0.05");

    private static final BigDecimal PLATINUM_RATE =
            new BigDecimal("0.10");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal =
                order.calculateOriginalSubtotal();

        BigDecimal productDiscount =
                calculateProductDiscount(order);

        BigDecimal afterProductDiscount =
                subtotal.subtract(productDiscount);

        BigDecimal couponDiscount =
                calculateCouponDiscount(
                        order,
                        afterProductDiscount);

        BigDecimal afterCoupon =
                afterProductDiscount.subtract(couponDiscount);

        BigDecimal loyaltyDiscount =
                calculateLoyaltyDiscount(
                        order,
                        afterCoupon);

        BigDecimal afterLoyalty =
                afterCoupon.subtract(loyaltyDiscount);

        BigDecimal vat =
                calculateVat(afterLoyalty);

        BigDecimal shipping =
                calculateShippingFee(
                        afterLoyalty,
                        order.getDistanceKm());

        return afterLoyalty
                .add(vat)
                .add(shipping)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateProductDiscount(
            Order order) {

        return order.calculateProductDiscount();
    }

    private BigDecimal calculateCouponDiscount(
            Order order,
            BigDecimal amount) {

        BigDecimal minAmount =
                new BigDecimal("500000");

        if (amount.compareTo(minAmount) < 0) {
            return BigDecimal.ZERO;
        }

        return order.getCouponDiscount();
    }

    private BigDecimal calculateLoyaltyDiscount(
            Order order,
            BigDecimal amount) {

        switch (order.getMemberLevel()) {

            case GOLD:
                return amount.multiply(GOLD_RATE);

            case PLATINUM:
                return amount.multiply(PLATINUM_RATE);

            default:
                return BigDecimal.ZERO;
        }
    }

    private BigDecimal calculateVat(
            BigDecimal amount) {

        return amount.multiply(VAT_RATE);
    }

    private BigDecimal calculateShippingFee(
            BigDecimal amountAfterDiscount,
            int distanceKm) {

        if (amountAfterDiscount.compareTo(
                new BigDecimal("1000000")) > 0) {

            return BigDecimal.ZERO;
        }

        BigDecimal fee =
                new BigDecimal("30000");

        if (distanceKm > 10) {

            int extraKm =
                    distanceKm - 10;

            fee = fee.add(
                    new BigDecimal(extraKm * 5000));
        }

        return fee;
    }
}