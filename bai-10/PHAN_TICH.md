# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `sort_rooms(rooms)` | `rooms` (`list[tuple[str, int]]`): danh sách `(mã phòng, giá)` | `list[tuple[str, int]]` mới đã xếp tăng dần theo `(giá, mã phòng)` | - **Bẫy 1 (chưa xếp)**: trả về list mới đã xếp.<br>- **Bẫy 2 (giữ list gốc)**: không đổi `rooms` gốc.<br>- **Bẫy 3 (cùng giá)**: mã phòng nhỏ đứng trước.<br>- **Bẫy 4 (rỗng)**: trả `[]`. |
| `find_pair(sorted_rooms, budget)` | `sorted_rooms` (`list[tuple[str, int]]` đã xếp), `budget` (`int`) | `((lo, hi), steps)` với `0 <= lo < hi < len(sorted_rooms)` và tổng giá `== budget`, hoặc `(None, steps)` | - **Bẫy 3 (1 phòng)**: vòng lặp không chạy, trả `(None, 0)`.<br>- **Bẫy 3 (2 phòng cùng giá)**: trả `((0, 1), 1)`.<br>- **Bẫy 4 (không có cặp)**: `(None, n - 1)`; (**rỗng**): `(None, 0)`.<br>- **Bẫy 5 (`n = 20.000`)**: duyệt 1 lượt `O(n)`. |
| `pair_rooms(rooms, budget)` | `rooms` (`list[tuple[str, int]]`), `budget` (`int`) | `"Ngân sách <budget>: <mã_1> (<giá_1>) + <mã_2> (<giá_2>), <steps> bước"` hoặc `"Ngân sách <budget>: không ghép được, <steps> bước"` | - **Bẫy 1, 2**: tự gọi `sort_rooms`, giữ nguyên `rooms` gốc.<br>- **Bẫy 3 (cùng giá)**: mã nhỏ đứng trước (`P501` trước `P502`).<br>- **Bẫy 3, 4 (1 phòng / rỗng)**: `không ghép được, 0 bước`. |
| `pair_many(rooms, budgets)` | `rooms` (`list[tuple[str, int]]`), `budgets` (`list[int]`) | `list[str]` tương ứng từng ngân sách theo đúng thứ tự `budgets` | - **Bẫy 5 (`20.000` phòng, `100` ngân sách)**: chỉ gọi `sort_rooms` **1 lần**, chạy dưới 2 giây. |

## 2. Giải thuật `find_pair` và lưu đồ

### Các bước giải thuật `find_pair(sorted_rooms, budget)`
- **B1:** Khởi tạo `lo = 0`, `hi = len(sorted_rooms) - 1`, `steps = 0`.
- **B2:** Kiểm tra điều kiện `lo < hi`: nếu Sai thì chuyển sang **B6**.
- **B3:** Tăng `steps += 1`, tính `total = sorted_rooms[lo][1] + sorted_rooms[hi][1]`.
- **B4:** Nếu `total == budget` -> trả về `((lo, hi), steps)` và kết thúc.
- **B5:** Nếu `total < budget` -> tăng `lo += 1`; ngược lại (`total > budget`) -> giảm `hi -= 1`. Quay lại **B2**.
- **B6:** Trả về `(None, steps)`.

### Lưu đồ

```mermaid
flowchart TD
    A["Bắt đầu: lo = 0, hi = n - 1, steps = 0"] --> B{"lo < hi ?"}
    B -- "Sai" --> F["Trả về (None, steps)"]
    B -- "Đúng" --> C["steps += 1; total = giá[lo] + giá[hi]"]
    C --> D{"total == budget ?"}
    D -- "Đúng" --> G["Trả về ((lo, hi), steps)"]
    D -- "Sai" --> E{"total < budget ?"}
    E -- "Đúng" --> E1["lo += 1"] --> B
    E -- "Sai" --> E2["hi -= 1"] --> B
```

## 3. Chạy tay ngân sách 1310

Danh sách phòng sau `sort_rooms(rooms)`:
`[0:('P102', 450), 1:('P305', 520), 2:('P204', 610), 3:('P101', 700), 4:('P407', 780), 5:('P306', 890), 6:('P203', 950)]`

| Bước | `lo` | `hi` | Tổng (`giá[lo] + giá[hi]`) | So với ngân sách `1310` | Dịch |
|---|---|---|---|---|---|
| 1 | `0` (`P102`: 450) | `6` (`P203`: 950) | `1400` | `1400 > 1310` (dư) | `hi -= 1` -> `5` |
| 2 | `0` (`P102`: 450) | `5` (`P306`: 890) | `1340` | `1340 > 1310` (dư) | `hi -= 1` -> `4` |
| 3 | `0` (`P102`: 450) | `4` (`P407`: 780) | `1230` | `1230 < 1310` (thiếu) | `lo += 1` -> `1` |
| 4 | `1` (`P305`: 520) | `4` (`P407`: 780) | `1300` | `1300 < 1310` (thiếu) | `lo += 1` -> `2` |
| 5 | `2` (`P204`: 610) | `4` (`P407`: 780) | `1390` | `1390 > 1310` (dư) | `hi -= 1` -> `3` |
| 6 | `2` (`P204`: 610) | `3` (`P101`: 700) | `1310` | `1310 == 1310` (vừa đủ) | Dừng, trả `((2, 3), 6)` |

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

- **Lập luận tính đúng đắn:**
  - Tại mỗi bước, các chỉ số hợp lệ còn lại nằm trong đoạn `[lo, hi]`.
  - Khi `giá[lo] + giá[hi] > budget`: **vì danh sách đã xếp tăng dần theo giá**, `giá[lo]` chính là **phòng rẻ nhất còn lại** trong `[lo, hi]`. Nếu ghép `hi` (phòng đắt nhất còn lại) với bất kỳ phòng `k` nào trong `[lo, hi - 1]` thì `giá[k] >= giá[lo]`, nên `giá[k] + giá[hi] >= giá[lo] + giá[hi] > budget`. Do đó `hi` không thể ghép với bất kỳ phòng nào khác trong đoạn còn lại -> **bỏ hẳn được `hi` (`hi -= 1`)** mà không mất nghiệm.
  - Tương tự, khi `giá[lo] + giá[hi] < budget`: **vì `giá[hi]` là phòng đắt nhất còn lại**, ghép `lo` với bất kỳ phòng nào cũng vẫn nhỏ hơn `budget` -> bỏ hẳn được `lo` (`lo += 1`).
  - *(Câu cần dữ liệu đã xếp: khẳng định `giá[lo]` là nhỏ nhất và `giá[hi]` là lớn nhất trong `[lo, hi]` dựa hoàn toàn vào tính chất dãy đã được sắp tăng dần.)*
- **Ví dụ 3 phòng chưa xếp cho kết quả sai:**
  - Xét `rooms = [("A", 900), ("B", 400), ("C", 500)]` và `budget = 900` (đáp án đúng là `B (400) + C (500)`).
  - Nếu không xếp mà chạy `find_pair(rooms, 900)`:
    - Bước 1: `lo = 0 (900)`, `hi = 2 (500)` -> tổng `1400 > 900` -> giảm `hi` thành `1`.
    - Bước 2: `lo = 0 (900)`, `hi = 1 (400)` -> tổng `1300 > 900` -> giảm `hi` thành `0`.
    - Dừng vì `lo == hi == 0` -> trả về **`(None, 2)` (sai!)**, bỏ lỡ cặp `400 + 500`.

## 5. Bộ dữ liệu thử

| Đầu vào (`rooms`, `budget`) | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|
| `rooms` mẫu (7 phòng chưa xếp), `1310` | `Ngân sách 1310: P204 (610) + P101 (700), 6 bước` | `Ngân sách 1310: P204 (610) + P101 (700), 6 bước` |
| `rooms` mẫu (7 phòng chưa xếp), `1400` | `Ngân sách 1400: P102 (450) + P203 (950), 1 bước` | `Ngân sách 1400: P102 (450) + P203 (950), 1 bước` |
| `[("P502", 700), ("P501", 700)]`, `1400` *(cùng giá)* | `Ngân sách 1400: P501 (700) + P502 (700), 1 bước` | `Ngân sách 1400: P501 (700) + P502 (700), 1 bước` |
| `[("P501", 700)]`, `1400` *(1 phòng)* | `Ngân sách 1400: không ghép được, 0 bước` | `Ngân sách 1400: không ghép được, 0 bước` |
| `rooms` mẫu, `1040` *(không ghép được, tối đa `n-1` bước)* | `Ngân sách 1040: không ghép được, 6 bước` | `Ngân sách 1040: không ghép được, 6 bước` |
| `[]`, `1400` *(danh sách rỗng)* | `Ngân sách 1400: không ghép được, 0 bước` | `Ngân sách 1400: không ghép được, 0 bước` |

## 6. Độ phức tạp

Với $n$ là số phòng và $q$ là số ngân sách trong `pair_many(rooms, budgets)`:

| Cách làm | Độ phức tạp thời gian | Nhận xét |
|---|---|---|
| **`pair_many` (xếp 1 lần + hai con trỏ)** | **$O(n \log n + q \cdot n)$** | Chỉ gọi `sort_rooms` 1 lần ($O(n \log n)$), mỗi ngân sách duyệt hai con trỏ tối đa $n - 1$ bước ($O(n)$). Với $n = 20.000, q = 100$ chạy xong trong vài trăm mili-giây (< 2 giây). |
| **Xếp lại trong từng yêu cầu (`pair_rooms` lặp $q$ lần)** | $O(q \cdot n \log n)$ | Tốn thêm hệ số $\log n$ lần sắp xếp lặp lại không cần thiết cho mỗi ngân sách. |
| **Vét cạn (2 vòng lặp lồng cho từng ngân sách)** | $O(q \cdot n^2)$ | Với $n = 20.000, q = 100$ cần tới $~2 \times 10^{10}$ phép tính, mất hàng chục phút đến hàng giờ. |
