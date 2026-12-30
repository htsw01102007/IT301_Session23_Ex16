# Phân tích và thiết kế: đối soát hóa đơn gộp với hai sổ

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `match_brute` | `rooms: list[int]`, `extras: list[int]`, `invoice: int` | `(i, j)` đầu tiên với `rooms[i] + extras[j] == invoice`, hoặc `None` | Một sổ rỗng hoặc không khớp → `None` (Bẫy 1, 3); cùng số tiền khác sổ vẫn hợp lệ (Bẫy 2) |
| `match_two_pointers` | Hai sổ **đã xếp tăng dần**, `invoice: int` | `((i, j), số bước)` hoặc `(None, số bước)` | Sổ rỗng → `(None, 0)` (Bẫy 1); số bước luôn `<= n + m` (Bẫy 3); `200.000` khoản/sổ `< 2s` (Bẫy 5) |
| `match_hash` | Hai sổ (không cần xếp sẵn), `invoice: int` | `(i, j)` hoặc `None` (`j` là vị trí đầu tiên khớp trong `extras`) | Đúng cả khi sổ chưa xếp; `200.000` khoản/sổ `< 2s` (Bẫy 5) |
| `match_line` | Hai sổ đã xếp tăng dần, `invoice: int` | `"Hóa đơn <x>: tiền phòng <a> + phụ thu <b>, <k> bước"` | Không khớp → `"Hóa đơn <x>: không khớp, <k> bước"` |

## 2. Ba giải pháp (ý tưởng, các bước)

1. **Vét cạn (`match_brute`):**
   - Ý tưởng: thử mọi cặp `(i, j)` giữa hai sổ bằng hai vòng lặp lồng nhau.
   - Các bước: B1 duyệt `i` trên `rooms`; B2 duyệt `j` trên `extras`; B3 nếu `rooms[i] + extras[j] == invoice` trả `(i, j)`; B4 hết vòng trả `None`.
2. **Hai con trỏ trên hai list (`match_two_pointers`):**
   - Ý tưởng: đặt `i = 0` ở đầu `rooms` (khoản nhỏ nhất) và `j = len(extras) - 1` ở cuối `extras` (khoản lớn nhất). Mỗi bước loại bỏ đúng một khoản không thể ghép.
   - Các bước: B1 `i = 0, j = len(extras) - 1, steps = 0`; B2 lặp khi `i < len(rooms) and j >= 0`: `steps += 1`, tính `total = rooms[i] + extras[j]`; B3 bằng → trả `((i, j), steps)`, nhỏ hơn → `i += 1`, lớn hơn → `j -= 1`; B4 hết vòng trả `(None, steps)`.
3. **Bảng băm (`match_hash`):**
   - Ý tưởng: ghi toàn bộ `extras` vào từ điển `extra_pos` (`số tiền -> vị trí đầu tiên`), sau đó duyệt `rooms` một lượt để tra phần bù `invoice - room`.
   - Các bước: B1 tạo `extra_pos = {}`; B2 duyệt `extras`, nếu `extra not in extra_pos` gán `extra_pos[extra] = j`; B3 duyệt `rooms`, nếu `invoice - room in extra_pos` trả `(i, extra_pos[need])`; B4 hết vòng trả `None`.

## 3. Lưu đồ và chạy tay hai con trỏ (hóa đơn 1080, 900)

```mermaid
flowchart TD
    S["i = 0, j = len(extras)-1, steps = 0"] --> C{"i < len(rooms) và j >= 0?"}
    C -- "Không" --> N["Trả (None, steps)"]
    C -- "Có" --> T["steps += 1; total = rooms[i] + extras[j]"]
    T --> E{"total so với invoice"}
    E -- "==" --> M["Trả ((i, j), steps)"]
    E -- "<" --> I["i += 1"]
    E -- ">" --> J["j -= 1"]
    I --> C
    J --> C
```

Dữ liệu: `rooms = [300, 450, 450, 700, 900, 1200]`, `extras = [50, 120, 200, 380, 500]`.

**Hóa đơn 1080:**

| Bước | i | j | rooms[i] + extras[j] | So với hóa đơn | Dịch |
|---|---|---|---|---|---|
| 1 | 0 | 4 | `300 + 500 = 800` | `< 1080` | `i += 1` |
| 2 | 1 | 4 | `450 + 500 = 950` | `< 1080` | `i += 1` |
| 3 | 2 | 4 | `450 + 500 = 950` | `< 1080` | `i += 1` |
| 4 | 3 | 4 | `700 + 500 = 1200` | `> 1080` | `j -= 1` |
| 5 | 3 | 3 | `700 + 380 = 1080` | `== 1080` | **Khớp `(3, 3)`** |

**Hóa đơn 900:**

| Bước | i | j | rooms[i] + extras[j] | So với hóa đơn | Dịch |
|---|---|---|---|---|---|
| 1 | 0 | 4 | `300 + 500 = 800` | `< 900` | `i += 1` |
| 2 | 1 | 4 | `450 + 500 = 950` | `> 900` | `j -= 1` |
| 3 | 1 | 3 | `450 + 380 = 830` | `< 900` | `i += 1` |
| 4 | 2 | 3 | `450 + 380 = 830` | `< 900` | `i += 1` |
| 5 | 3 | 3 | `700 + 380 = 1080` | `> 900` | `j -= 1` |
| 6 | 3 | 2 | `700 + 200 = 900` | `== 900` | **Khớp `(3, 2)`** |

## 4. Vì sao bỏ được một khoản; vì sao j đi từ cuối

- **Khi `rooms[i] + extras[j] < invoice`:** Vì `extras[j]` là khoản phụ thu **lớn nhất** còn lại chưa bị loại, nên ghép `rooms[i]` với bất kỳ khoản nào nhỏ hơn `extras[j]` đều cho tổng **càng nhỏ hơn nữa** → chắc chắn bỏ được `rooms[i]` (`i += 1`).
- **Khi `rooms[i] + extras[j] > invoice`:** Vì `rooms[i]` là khoản tiền phòng **nhỏ nhất** còn lại chưa bị loại, nên ghép `extras[j]` với bất kỳ khoản nào lớn hơn `rooms[i]` đều cho tổng **càng lớn hơn nữa** → chắc chắn bỏ được `extras[j]` (`j -= 1`).
- **Vì sao `j` phải bắt đầu từ cuối `extras`?** Nếu cho cả `i` và `j` cùng đi từ đầu (`0, 0`), với hóa đơn `1080`: `300 + 50 = 350 < 1080` thì tăng `i` **hay** tăng `j` đều có thể làm tổng tăng lên — ta không có cơ sở nào để loại một trong hai khoản, có nguy cơ bỏ sót cặp đúng `(3, 3)` (`700 + 380`).

## 5. Bảng so sánh

| Tiêu chí | Vét cạn | Hai con trỏ | Bảng băm |
|---|---|---|---|
| Thời gian | `O(n × m)` | **`O(n + m)`** | **`O(n + m)`** trung bình |
| Bộ nhớ phụ | **`O(1)`** | **`O(1)`** | `O(m)` |
| Điều kiện dữ liệu | Không cần xếp | **Cần hai sổ đã xếp tăng dần** | Không cần xếp |
| Số bước trên kịch bản (1080 / 900 / 2000) | tới `30` phép so | `5` / `6` / `6` bước | duyệt 1 lượt `extras` + tối đa `n` lần tra |
| Phù hợp 200.000 khoản | Không (`4 × 10¹⁰` cặp) | Rất tốt (`< 0,2s`) | Rất tốt (`< 0,2s`) |

**Lựa chọn và lý do:**
- Khi **hai sổ đã xếp sẵn** (bài toán thực tế của iVIVU): chọn **Hai con trỏ (`match_two_pointers`)** vì đạt `O(n + m)` nhưng chỉ tốn **`O(1)` bộ nhớ phụ** (không cần dựng từ điển cho 200.000 khoản phụ thu).
- Khi **sổ chưa xếp**: chọn **Bảng băm (`match_hash`)** vì chạy `O(n + m)` mà không tốn `O(n log n + m log m)` để sắp xếp lại.
- Vẫn giữ **Vét cạn** làm bản đối chiếu (`oracle`) để kiểm thử tự động độ chính xác trên dữ liệu nhỏ.

## 6. Bộ dữ liệu thử

| Đầu vào | Mong đợi | Vét cạn | Hai con trỏ | Bảng băm |
|---|---|---|---|---|
| `(ROOMS, EXTRAS, 1080)` | Khớp `(3, 3)` (`700+380`) | `(3, 3)` | `((3, 3), 5)` | `(3, 3)` |
| `(ROOMS, EXTRAS, 900)` | Khớp `(3, 2)` (`700+200`) | `(3, 2)` | `((3, 2), 6)` | `(3, 2)` |
| `([], EXTRAS, 500)` (Bẫy 1) | Không khớp | `None` | `(None, 0)` | `None` |
| `([400], [400], 800)` (Bẫy 2) | `(0, 0)` | `(0, 0)` | `((0, 0), 1)` | `(0, 0)` |
| `([400, 400], [100], 800)` (Bẫy 2) | Không khớp | `None` | `(None, 2)` | `None` |
| `(ROOMS, EXTRAS, 2000)` (Bẫy 3) | Không khớp | `None` | `(None, 6)` | `None` |
| `([900, 300, 700], [500, 50, 380], 1080)` (chưa xếp) | Bảng băm khớp `(2, 2)` | `(2, 2)` | Không áp dụng (chưa xếp) | `(2, 2)` |
| `200.000` khoản mỗi sổ (Bẫy 5) | `< 2s` | Quá chậm | Đạt (`(None, 200005)`, `< 0,1s`) | Đạt (`None`, `< 0,1s`) |
