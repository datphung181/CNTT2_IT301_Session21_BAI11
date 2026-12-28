# Phân tích và thiết kế: cước theo vùng và khối lượng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `table_error` | `limits`: `list[int]`, `fees`: `list[int]` | `None` | - Sai số lượng (`len(fees) != len(limits) + 1`): `"số mức cước phải nhiều hơn số ngưỡng một"`<br>- Có ngưỡng $\le 0$ hoặc không tăng ngặt: `"ngưỡng phải dương và tăng dần"` |
| `quote` | `zone`: `str`, `weight`: `int`, `tables`: `dict[str, tuple[list[int], list[int]]]` | `int` (cước tính bằng đồng) | - Vùng lạ: `"Vùng không hợp lệ: <vùng đã chuẩn hóa>"`<br>- Khối lượng $\le 0$: `"Khối lượng không hợp lệ: <weight>"`<br>- Bảng lỗi: `"Bảng cước lỗi (<vùng>): <lý do từ table_error>"` |
| `quote_many` | `orders`: `list[tuple[str, str, int]]`, `tables`: `dict` | `list[str]` gồm từng dòng `"<mã> \| <vùng> \| <gam> g \| <cước>"` và dòng cuối `"Tổng cước: <tổng>"` | - Đơn lỗi (vùng lạ, khối lượng $\le 0$, bảng lỗi): `"<mã> \| lỗi: <thông báo của quote>"`, không cộng vào tổng.<br>- `orders` rỗng `[]`: `["Tổng cước: 0"]`. |

## 2. Chọn bisect_left hay bisect_right

Theo quy tắc **"đến" gồm cả ngưỡng**, kiện có khối lượng đúng bằng một ngưỡng $L_i$ phải nằm ở mức cước $F_i$ (chỉ số $i$), còn kiện có khối lượng $L_i + 1$ phải nhảy sang mức $F_{i+1}$ (chỉ số $i+1$).
- `bisect_left(limits, weight)` trả về chỉ số đầu tiên có giá trị $\ge \text{weight}$, nên khi $\text{weight} = L_i$ nó trả về đúng $i$, và khi $\text{weight} = L_i + 1$ nó trả về $i+1$.
- `bisect_right(limits, weight)` trả về chỉ số đầu tiên có giá trị $> \text{weight}$, nên khi $\text{weight} = L_i$ nó lại trả về $i+1$ (sai mức).

Bảng so sánh ở vùng **liên tỉnh** (`limits = [500, 1000, 2000, 3000, 5000]`, `fees = [32000, 37000, 45000, 52000, 68000, 90000]`):

| Gam (liên tỉnh) | `bisect_left` | `bisect_right` | Cước đúng |
|---|---|---|---|
| 500 | 0 (`32000`) | 1 (`37000`) | `32000` |
| 501 | 1 (`37000`) | 1 (`37000`) | `37000` |
| 3000 | 3 (`52000`) | 4 (`68000`) | `52000` |
| 3001 | 4 (`68000`) | 4 (`68000`) | `68000` |

Vì vậy chọn **`bisect_left`**.

## 3. Bảng lỗi [500, 500, 2000]

Giả sử bảng có `limits = [500, 500, 2000]` và `fees = [22000, 27000, 33000, 45000]`:
- Với **500 g**: `bisect_left([500, 500, 2000], 500)` trả về chỉ số `0` $\rightarrow$ `22000`.
- Với **700 g**: `bisect_left([500, 500, 2000], 700)` trả về chỉ số `2` $\rightarrow$ `33000` (bỏ qua hoàn toàn mức `1` là `27000`).

**Vì sao tra vẫn ra số mà sai ý nghĩa?**  
Thuật toán tìm kiếm nhị phân (`bisect_left`) không kiểm tra tính hợp lệ của mảng mà chỉ tìm vị trí chèn sao cho mảng giữ nguyên thứ tự không giảm. Khi có hai ngưỡng trùng nhau (`500, 500`), khoảng giữa chỉ số `0` và `1` có độ dài bằng `0` (không tồn tại kiện nào có $500 < \text{weight} \le 500$), khiến mức cước `27000` ở chỉ số `1` bị vô hiệu hóa và mọi kiện trên 500 g bị nhảy cóc lên mức `33000`.

## 4. Thiết kế quote và lưu đồ

Các bước của hàm `quote(zone, weight, tables)`:
- **B1**: Chuẩn hóa tên vùng: `norm_zone = normalize(zone)`.
- **B2**: Kiểm tra `norm_zone` có trong `tables` không. Nếu không có, trả về `"Vùng không hợp lệ: {norm_zone}"`.
- **B3**: Kiểm tra `weight <= 0`. Nếu đúng, trả về `"Khối lượng không hợp lệ: {weight}"`.
- **B4**: Lấy `(limits, fees) = tables[norm_zone]` và gọi `table_error(limits, fees)`. Nếu có lỗi `err`, trả về `"Bảng cước lỗi ({norm_zone}): {err}"`.
- **B5**: Tính `idx = bisect_left(limits, weight)` và trả về `fees[idx]`.

```mermaid
flowchart TD
    A["B1: norm_zone = normalize(zone)"] --> B{"B2: norm_zone in tables?"}
    B -- Không --> C["Trả: Vùng không hợp lệ: {norm_zone}"]
    B -- Có --> D{"B3: weight <= 0?"}
    D -- Có --> E["Trả: Khối lượng không hợp lệ: {weight}"]
    D -- Không --> F["B4: err = table_error(limits, fees)"]
    F --> G{"err is not None?"}
    G -- Có --> H["Trả: Bảng cước lỗi ({norm_zone}): {err}"]
    G -- Không --> I["B5: idx = bisect_left(limits, weight)<br/>Trả: fees[idx]"]
```

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `quote("Nội thành", 500, TABLES)` (Bẫy 1: đúng ngưỡng) | `22000` | `22000` |
| `quote("liên tỉnh", 3001, TABLES)` (Bẫy 1: ngưỡng + 1) | `68000` | `68000` |
| `quote(" ngoại thành ", 3000, TABLES)` (Bẫy 2: khác kiểu) | `42000` | `42000` |
| `quote("hải đảo", 800, TABLES)` (Bẫy 2: vùng lạ) | `"Vùng không hợp lệ: hải đảo"` | `"Vùng không hợp lệ: hải đảo"` |
| `quote("nội thành", 700, {"nội thành": ([500, 500, 2000], [22000, 27000, 33000, 45000])})` (Bẫy 3: bảng lỗi) | `"Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần"` | `"Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần"` |
| `quote("nội thành", 0, TABLES)` (Bẫy 4: khối lượng $\le 0$) | `"Khối lượng không hợp lệ: 0"` | `"Khối lượng không hợp lệ: 0"` |
| `quote_many([], TABLES)` (Bẫy 4: list đơn rỗng) | `["Tổng cước: 0"]` | `["Tổng cước: 0"]` |
| `quote_many(100_000_orders, TABLES)` (Bẫy 5: dữ liệu lớn) | Xong < 2s, tổng khớp | Xong ~0.34s (cả suite test), tổng khớp |

## 6. Độ phức tạp và kiểm tra bảng một lần

- Với $m$ đơn hàng và mỗi bảng có tối đa $k$ ngưỡng:
  - `table_error` duyệt qua $k$ ngưỡng nên tốn $O(k)$.
  - `bisect_left` tìm kiếm nhị phân trên $k$ ngưỡng nên tốn $O(\log k)$.
  - Nếu gọi `table_error` trong mỗi lần `quote`, độ phức tạp cho `quote_many` là $O(m \cdot (k + \log k)) = O(m \cdot k)$.
- **Kiểm tra bảng trong mỗi lần `quote` có làm chậm không?**  
  Với $k$ nhỏ (3–5 ngưỡng) và $m = 100.000$ đơn, $m \cdot k$ vẫn chạy dưới 0.5 giây nên chưa vượt ngưỡng 2 giây. Tuy nhiên nếu bảng có nhiều ngưỡng hơn hoặc số đơn lớn hơn nhiều, việc lặp lại kiểm tra bảng là dư thừa.
- **Đề xuất cách kiểm tra mỗi bảng một lần:**  
  Trong `quote_many(orders, tables)`, trước khi duyệt danh sách `orders`, ta tạo một `dict` lưu trạng thái lỗi của từng vùng trong `tables`:
  ```python
  table_errors = {zone: table_error(limits, fees) for zone, (limits, fees) in tables.items()}
  ```
  Khi xử lý từng đơn, chỉ cần tra `table_errors[norm_zone]` trong $O(1)$ thay vì gọi lại `table_error`. Độ phức tạp giảm từ $O(m \cdot k)$ xuống $O(|V| \cdot k + m \log k)$ (với $|V|$ là số vùng).
