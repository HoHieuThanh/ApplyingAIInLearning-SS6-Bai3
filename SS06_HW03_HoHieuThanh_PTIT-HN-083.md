1. Phân tích ngắn gọn các lỗ hổng
Vấn đề Robustness
Không kiểm tra order == null.
Không kiểm tra danh sách sản phẩm rỗng.
Có thể gây NullPointerException khi không tìm thấy sản phẩm.
Không kiểm tra tồn kho trước khi trừ.
Không xử lý lỗi từ Payment Gateway.
Vấn đề Transaction
Nếu đã trừ kho nhưng thanh toán thất bại → dữ liệu bị sai lệch.
Không đảm bảo tính Atomicity (ACID).
Vấn đề Maintainability
Không có logging.
Không có custom exception.
Logic xử lý tập trung trong một method lớn.
2. Chuỗi Prompt cải tiến (Refinement Chain)
Vòng 1 – Robustness
Hãy đóng vai Senior Java Developer.

Refactor OrderPlacementService.

Yêu cầu:

1. Kiểm tra order khác null.
2. Kiểm tra danh sách sản phẩm không rỗng.
3. Nếu không tìm thấy sản phẩm thì ném ProductNotFoundException.
4. Nếu tồn kho không đủ thì ném OutOfStockException.
5. Bắt lỗi từ Payment Gateway và ném PaymentFailedException.
6. Không dùng return null.
7. Giải thích các thay đổi.
Vòng 2 – Maintainability & Clean Code
Tiếp tục cải tiến phiên bản trước.

Yêu cầu:

1. Sử dụng Spring Boot @Transactional.
2. Đảm bảo rollback nếu thanh toán thất bại.
3. Sử dụng Lombok:
   - @RequiredArgsConstructor
   - @Slf4j
4. Ghi log INFO:
   - Bắt đầu đặt hàng
   - Trừ kho
   - Thanh toán
   - Lưu đơn hàng
5. Ghi log ERROR khi xảy ra lỗi.
6. Áp dụng Clean Code, tách validation thành method riêng.
Vòng 3 – Context-Specific Tuning
Tiếp tục cải tiến phiên bản trước.

Yêu cầu:

1. Trả về DTO:

public class OrderPlacementResult {
    private boolean success;
    private String message;
    private Long orderId;
}

2. Viết JUnit 5 + Mockito Test.

Kịch bản kiểm thử:

- Tồn kho đủ.
- Payment Gateway ném exception.

Kiểm tra:

- PaymentFailedException được throw.
- orderRepository.save() không được gọi.
- Transaction bị rollback.

Trình bày đầy đủ code Service, DTO và Test.
3. Minh chứng phản hồi cuối cùng của AI
OrderPlacementResult
@Data
@Builder
@AllArgsConstructor
public class OrderPlacementResult {

    private boolean success;
    private String message;
    private Long orderId;
}
OrderPlacementService
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {

        validateOrder(order);

        log.info("Start placing order");

        for (OrderItem item : order.getItems()) {

            Product product = inventoryRepository
                    .findById(item.getProductId())
                    .orElseThrow(ProductNotFoundException::new);

            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException(
                        "Insufficient stock"
                );
            }

            product.setStock(
                    product.getStock() - item.getQuantity()
            );

            inventoryRepository.save(product);
        }

        try {

            paymentGateway.charge(
                    order.getCustomerId(),
                    order.getTotalAmount()
            );

        } catch (Exception ex) {

            log.error("Payment failed", ex);

            throw new PaymentFailedException(
                    "Payment failed"
            );
        }

        orderRepository.save(order);

        log.info("Order placed successfully");

        return OrderPlacementResult.builder()
                .success(true)
                .message("Order placed successfully")
                .orderId(order.getId())
                .build();
    }

    private void validateOrder(Order order) {

        if (order == null) {
            throw new IllegalArgumentException(
                    "Order must not be null"
            );
        }

        if (order.getItems() == null
                || order.getItems().isEmpty()) {
            throw new IllegalArgumentException(
                    "Order items must not be empty"
            );
        }
    }
}
JUnit Test (Mockito)
@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService service;

    @Test
    void shouldRollbackWhenPaymentFails() {

        Product product = new Product();
        product.setStock(10);

        when(inventoryRepository.findById(1L))
                .thenReturn(Optional.of(product));

        doThrow(new RuntimeException())
                .when(paymentGateway)
                .charge(anyLong(), any());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(
                        TestData.order()
                )
        );

        verify(orderRepository, never())
                .save(any());
    }
}