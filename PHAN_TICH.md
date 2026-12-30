# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1. Xem danh mục | Không có | `<stt>. <mã> \| <tên> \| <giá>` từng dòng, cuối cùng `Có <n> phụ kiện` | Danh mục rỗng: `Có 0 phụ kiện` |
| 2. Ghép vừa đúng ngân sách | Ngân sách (`str` số nguyên `1000..50000000`, có thể có dấu `.`) | `<ngân sách>: <cặp>, <s> bước` hoặc `<ngân sách>: không có hai món nào vừa đúng, <s> bước` | Sai số tiền: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000`. Chỉ có 1 món nửa giá / danh mục rỗng: `không có hai món nào vừa đúng, <s> bước` |
| 3. Ghép sát ngân sách nhất | Ngân sách (`str`) | `<ngân sách>: <cặp>, còn dư <số tiền>` | Sai số tiền: `Lỗi: ...`. Ngân sách < tổng 2 món rẻ nhất hoặc danh mục < 2 món: `<ngân sách>: không đủ mua hai món` |
| 4. Thêm phụ kiện | Giá (`str`), mã (`str` `FS` + 3 chữ số), tên (`str` 1..40 ký tự) | `Đã thêm <mã> ở vị trí <i>` (vị trí từ 1) | Sai giá/mã/tên hoặc trùng mã: `Lỗi: ...` và không thêm vào danh mục |
| 5. Thoát | Không có | `Danh mục có <n> phụ kiện. Tạm biệt!` | Chọn menu ngoài `1-5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `catalog = make_catalog()` (đã xếp theo `(giá, mã)`) và `codes = {item[1] for item in catalog}`.
2. Lặp vô hạn:
   - In menu chính (`1..5`) và đọc lựa chọn.
   - Rẽ nhánh thực hiện chức năng; mọi `ValueError` được bắt và in `Lỗi: <thông báo>`, không dừng chương trình.
   - Chọn `5` thì in tổng số phụ kiện và thoát.

## 3. Các bước, lưu đồ của `exact_pair`; chạy tay

**Các bước của `exact_pair(catalog, budget)`:**
- **B1:** Khởi tạo `lo = 0`, `hi = len(catalog) - 1`, `steps = 0`.
- **B2:** Lặp khi `lo < hi`:
  - **B2.1:** Tăng `steps += 1`, tính `total = catalog[lo][0] + catalog[hi][0]`.
  - **B2.2:** Nếu `total == budget`, trả về `((catalog[lo], catalog[hi]), steps)`.
  - **B2.3:** Nếu `total < budget`, tăng `lo += 1`; ngược lại giảm `hi -= 1`.
- **B3:** Khi `lo >= hi`, trả về `(None, steps)`.

```mermaid
flowchart TD
    A["B1: lo = 0, hi = n - 1, steps = 0"] --> B{"lo < hi?"}
    B -- "Không" --> C["B3: Trả về (None, steps)"]
    B -- "Có" --> D["B2.1: steps += 1; total = catalog[lo].price + catalog[hi].price"]
    D --> E{"total == budget?"}
    E -- "Có" --> F["Trả về ((catalog[lo], catalog[hi]), steps)"]
    E -- "Không" --> G{"total < budget?"}
    G -- "Có" --> H["lo += 1"] --> B
    G -- "Không" --> I["hi -= 1"] --> B
```

**Chạy tay ngân sách 800.000đ:**

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 (`90.000`) | 7 (`890.000`) | `980.000` | Lớn hơn | `hi -= 1` |
| 2 | 0 (`90.000`) | 6 (`650.000`) | `740.000` | Nhỏ hơn | `lo += 1` |
| 3 | 1 (`150.000`) | 6 (`650.000`) | `800.000` | Bằng | Dừng, trả `(FS201, FS202), 3 bước` |

**Chạy tay ngân sách 180.000đ:**

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 (`90.000`) | 7 (`890.000`) | `980.000` | Lớn hơn | `hi -= 1` |
| 2 | 0 (`90.000`) | 6 (`650.000`) | `740.000` | Lớn hơn | `hi -= 1` |
| 3 | 0 (`90.000`) | 5 (`490.000`) | `580.000` | Lớn hơn | `hi -= 1` |
| 4 | 0 (`90.000`) | 4 (`390.000`) | `480.000` | Lớn hơn | `hi -= 1` |
| 5 | 0 (`90.000`) | 3 (`250.000`) | `340.000` | Lớn hơn | `hi -= 1` |
| 6 | 0 (`90.000`) | 2 (`250.000`) | `340.000` | Lớn hơn | `hi -= 1` |
| 7 | 0 (`90.000`) | 1 (`150.000`) | `240.000` | Lớn hơn | `hi -= 1` -> `lo == hi == 0`, dừng, trả `(None, 7)` |

## 4. Vì sao bỏ được một món

- Vì danh mục đã **sắp xếp tăng dần theo giá**:
  - Khi `catalog[lo] + catalog[hi] < budget`: món ở `hi` đã là món đắt nhất còn lại, nên `catalog[lo]` ghép với bất kỳ món nào từ `lo + 1` đến `hi` đều có tổng nhỏ hơn `budget`. Do đó có thể loại bỏ `lo` (`lo += 1`).
  - Khi `catalog[lo] + catalog[hi] > budget`: món ở `lo` đã là món rẻ nhất còn lại, nên `catalog[hi]` ghép với bất kỳ món nào từ `lo` đến `hi - 1` đều vượt `budget`. Do đó có thể loại bỏ `hi` (`hi -= 1`).

## 5. Thiết kế `closest_pair`; chạy tay 1.000.000đ

- **Thiết kế:** Dùng hai con trỏ `lo = 0`, `hi = n - 1`, lưu kỷ lục `best_sum = -1`, `best_pair = None`.
  - Nếu `total <= budget`: cập nhật kỷ lục nếu `total > best_sum` (dùng `>` để giữ cặp gặp trước khi bằng tổng). Nếu `total == budget` thì dừng ngay (`break`). Sau đó dịch `lo += 1` để thử tìm tổng lớn hơn nữa mà vẫn $\le$ `budget`.
  - Nếu `total > budget`: dịch `hi -= 1` để giảm tổng.

**Chạy tay ngân sách 1.000.000đ:**

| Bước | lo | hi | Tổng | So với ngân sách | Kỷ lục (`best_sum`) | Dịch |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 (`90.000`) | 7 (`890.000`) | `980.000` | $\le 1.000.000$ | `980.000` (`FS204, FS205`) | `lo += 1` |
| 2 | 1 (`150.000`) | 7 (`890.000`) | `1.040.000` | $> 1.000.000$ | `980.000` | `hi -= 1` |
| 3 | 1 (`150.000`) | 6 (`650.000`) | `800.000` | $\le 1.000.000$ | `980.000` | `lo += 1` |
| 4 | 2 (`250.000`) | 6 (`650.000`) | `900.000` | $\le 1.000.000$ | `980.000` | `lo += 1` |
| 5 | 3 (`250.000`) | 6 (`650.000`) | `900.000` | $\le 1.000.000$ | `980.000` | `lo += 1` |
| 6 | 4 (`390.000`) | 6 (`650.000`) | `1.040.000` | $> 1.000.000$ | `980.000` | `hi -= 1` |
| 7 | 4 (`390.000`) | 5 (`490.000`) | `880.000` | $\le 1.000.000$ | `980.000` | `lo += 1` -> dừng, trả `(FS204, FS205)` |

## 6. Big-O

- **`exact_pair` và `closest_pair`:** Thời gian $O(n)$ (số bước tối đa $n - 1$), bộ nhớ phụ $O(1)$. So với bản thử mọi cặp là $O(n^2)$ thời gian.
- **`add_item`:** Tìm vị trí bằng `bisect_left` mất $O(\log n)$, chèn vào list `catalog.insert(pos, item)` mất $O(n)$ (tổng $O(n)$), giữ danh mục luôn có thứ tự.
