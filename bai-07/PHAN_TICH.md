# Phân tích và thiết kế: đổi tiền Tết Vietcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Phương án ít tờ nhất** | Chọn `"1"` (`str`), `amount_text` (`str`: số tiền) | `Đổi: <k> tờ <mệnh giá>, ...` (bỏ mệnh giá 0 tờ) và lưu vào lịch sử phiên | Sai số tiền (không nguyên, không chia hết 10.000, ngoài 10.000–3.000.000): `Lỗi: Số tiền phải là bội của 10.000đ, từ 10.000đ đến 3.000.000đ` |
| **2. Số cách đổi** | Chọn `"2"` (`str`), `sub` (`str`: `"1"` hoặc `"2"`), `amount_text` (`str`: số tiền) | `Có <k> cách đổi <tiền>.` | Menu phụ nhập khác `"1"`, `"2"`: `Lựa chọn không hợp lệ.`<br>Sai số tiền: `Lỗi: Số tiền phải là bội của 10.000đ, từ 10.000đ đến 3.000.000đ` |
| **3. Lịch sử đổi trong phiên** | Chọn `"3"` (`str`) | Danh sách các lượt đã đổi ở chức năng 1 | Chưa có lượt đổi nào: `Chưa có lượt đổi nào.` |
| **4. Đo so sánh hai giải pháp** | Chọn `"4"` (`str`) | Bảng số tiền | giải pháp 1 (ms) | giải pháp 2 (ms)` cho 500.000đ, 1.000.000đ, 1.500.000đ | Không có bẫy nhập liệu; xóa cache trước khi đo từng giải pháp |
| **5. Thoát / Nhập sai menu** | Chọn `"5"` hoặc chuỗi bất kỳ (`str`) | `Tạm biệt!` (dừng chương trình) | Nhập ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (hỏi lại, không dừng chương trình) |

## 2. Luồng chương trình

1. Khởi tạo danh sách rỗng `history = []` để lưu các lượt đổi tiền trong phiên.
2. Lặp vô hạn (`while True`): in menu chính (`show_menu()`) và đọc `choice` từ người dùng.
3. Rẽ nhánh theo `choice`:
   - `"1"`: Nhập số tiền rồi kiểm tra bằng `parse_amount()` rồi gọi `fewest_notes()` rồi in kết quả và thêm vào `history` (lỗi thì in `Lỗi: <thông báo>`).
   - `"2"`: In menu phụ (`1. Giải pháp 1  2. Giải pháp 2`), đọc lựa chọn (sai thì in `Lựa chọn không hợp lệ.` và quay lại menu chính) rồi nhập số tiền, kiểm tra `parse_amount()` rồi gọi `count_ways_v1()` hoặc `count_ways_v2()` rồi in `Có <k> cách đổi <tiền>.`.
   - `"3"`: Nếu `history` rỗng thì in `Chưa có lượt đổi nào.`, ngược lại in danh sách các lượt đã đổi.
   - `"4"`: Gọi `benchmark((500000, 1000000, 1500000))` và in bảng thời gian chạy.
   - `"5"`: In `Tạm biệt!` và thoát vòng lặp (`break`).
   - Khác `"1".."5"`: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại.

## 3. Hai giải pháp đếm số cách đổi

### Giải pháp 1 (cây lời gọi với 50.000đ)

- **Ý tưởng:** Đệ quy thuần hai nhánh theo chỉ số mệnh giá `i` (tránh trùng thứ tự tờ): tại `DENOMS[i]`, tổng số cách đổi bằng **số cách dùng ít nhất 1 tờ `DENOMS[i]`** (`count_ways_v1(amount - DENOMS[i], i)`) cộng với **số cách bỏ hẳn `DENOMS[i]`** (`count_ways_v1(amount, i + 1)`). Cơ sở: `amount == 0` trả về `1`; `amount < 0` hoặc `i >= len(DENOMS)` trả về `0`.
- **Vì sao chậm:** Chia đôi nhánh làm các trạng thái con `(amount, i)` bị **gọi lặp lại nhiều lần** ở các nhánh khác nhau (ví dụ `(100.000, 4)`, `(30.000, 5)`...), khiến thời gian tăng nhanh theo hàm đa thức bậc cao `O((N/10000)^5)` khi `N = 3.000.000đ`.
- **Cây lời gọi với `50.000đ`** (ký hiệu `(tiền, chỉ số i)` trên `DENOMS = [500k, 200k, 100k, 50k, 20k, 10k]`):

```text
(50k, 0) -> (50k, 1) -> (50k, 2) -> (50k, 3)
                                    |-- dùng 50k --> (0, 3) => 1
                                    `-- bỏ 50k   --> (50k, 4)
                                                     |-- dùng 20k --> (30k, 4)
                                                     |                |-- dùng 20k --> (10k, 4) -> ... => 1
                                                     |                `-- bỏ 20k   --> (30k, 5) -> ... => 1
                                                     `-- bỏ 20k   --> (50k, 5) -> ... => 1
Tổng cộng = 4 cách (1x50k; 2x20k+1x10k; 1x20k+3x10k; 5x10k)
```

### Giải pháp 2

- **Ý tưởng:** Giữ nguyên công thức truy hồi của Giải pháp 1 nhưng dùng ghi nhớ (`@lru_cache(maxsize=None)`) để lưu kết quả mỗi cặp `(amount, i)`. Mỗi trạng thái chỉ tính đúng 1 lần, các lần gặp lại lấy ngay từ bộ nhớ đệm trong `O(1)`.
- **Mã giả:**

```text
HÀM count_ways_v2(amount, i):
    NẾU (amount, i) đã có trong cache: TRẢ VỀ cache[(amount, i)]
    NẾU amount == 0: kết_quả = 1
    NGƯỢC LẠI NẾU amount < 0 HOẶC i >= 6: kết_quả = 0
    NGƯỢC LẠI: kết_quả = count_ways_v2(amount - DENOMS[i], i) + count_ways_v2(amount, i + 1)
    LƯU cache[(amount, i)] = kết_quả và TRẢ VỀ kết_quả
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (số đo) | Chậm với số tiền lớn (`O((N/10000)^5)`), 1.500.000đ mất ~270 ms, 3.000.000đ mất hàng chục giây | Rất nhanh (`O(N/10000 * 6)`), 1.500.000đ mất ~0.23 ms, 3.000.000đ dưới 1 giây |
| Bộ nhớ phụ | `O(N/10000 + 6)` trên call stack, không tốn bảng lưu kết quả | `O(N/10000 * 6)` cho bảng cache (~1.806 trạng thái với 3.000.000đ) |
| Độ sâu đệ quy | Tối đa `300 + 6 = 306` khung (an toàn dưới giới hạn 1000 của Python) | Tối đa 306 khung (an toàn, không gặp `RecursionError`, không cần tăng limit) |
| Độ dễ đọc | Rất ngắn gọn, bám sát định nghĩa chia nhánh | Ngắn gọn, dễ đọc tương đương Giải pháp 1 (chỉ thêm `@lru_cache`) |
| Phù hợp quầy đổi tiền | Chỉ phù hợp kiểm thử với số tiền nhỏ (≤ 500.000đ) | Rất phù hợp để vận hành thực tế tại quầy với mọi mức tới 3.000.000đ |

**Phiên bản Python, máy đo:** Python 3.14

| Số tiền | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 500.000đ | 1.124 | 0.063 |
| 1.000.000đ | 18.982 | 0.161 |
| 1.500.000đ | 114.649 | 0.166 |

**Lựa chọn và lý do:** Chọn Giải pháp 2 (`count_ways_v2`) vì với mức tối đa 3.000.000đ, độ sâu đệ quy chỉ tối đa 306 (an toàn tuyệt đối trong giới hạn mặc định 1000 của Python), bộ nhớ cache chỉ khoảng 1.806 phần tử nhưng cho tốc độ phản hồi dưới 1 giây (thực tế chỉ vài mili-giây), đáp ứng tốt nghiệp vụ quầy đổi tiền dịp Tết.
