# Phân tích và thiết kế: đối soát VNPAY

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tóm tắt hai sổ | Không có (chọn `1` ở menu chính) | `Hệ thống: <n> giao dịch, tổng <tổng>đ` và `Ngân hàng: <m> giao dịch, tổng <tổng>đ` | Sổ rỗng: in `0 giao dịch, tổng 0đ`. |
| 2. Thêm giao dịch | Chọn sổ (`1` hoặc `2`), `code_text` (str), `amount_text` (str) | `Đã thêm <MÃ> <tiền>đ. Sổ có <k> giao dịch.` | Chọn sổ sai: `Lựa chọn không hợp lệ.`<br>Mã sai định dạng: `Lỗi: Mã giao dịch phải gồm VP và 4 chữ số trở lên`<br>Mã trùng trong sổ: `Lỗi: Mã <MÃ> đã có trong sổ`<br>Tiền không nguyên dương: `Lỗi: Số tiền phải là số nguyên dương` |
| 3. Đối soát | Chọn giải pháp (`1` hoặc `2`) | 3 dòng: `Chỉ có ở hệ thống: ...`, `Chỉ có ở ngân hàng: ...`, `Lệch số tiền: ...` (xếp tăng dần theo mã; không đổi thứ tự 2 sổ) | Chọn giải pháp sai: `Lựa chọn không hợp lệ.`<br>Nhóm rỗng / sổ rỗng: in `(không có)` ở nhóm tương ứng. |
| 4. Đo so sánh hai giải pháp | Không có (chọn `4`) | Bảng thời gian (ms) và tỉ lệ tăng của giải pháp 1 và 2 với `n = 1000, 2000, 4000` | Không có bẫy nhập liệu. |
| 5. Thoát | Chọn `5` | `Đã lưu biên bản đối soát. Tạm biệt!` và kết thúc chương trình | Nhập ngoài 1-5 ở menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
Khởi tạo system, bank = make_books()
Lặp vô hạn:
    In menu chính (1..5)
    Đọc choice
    Nếu choice == "1":
        Tính summary(system), summary(bank) và in 2 dòng tóm tắt
    Ngược lại nếu choice == "2":
        In menu phụ chọn sổ (1: hệ thống, 2: ngân hàng)
        Nếu chọn sai -> in "Lựa chọn không hợp lệ." và quay lại menu chính
        Đọc mã giao dịch và số tiền
        Gọi add_tx(sổ_chọn, mã, tiền) trong try/except ValueError:
            Thành công -> in thông báo đã thêm
            Lỗi -> in "Lỗi: <thông báo>" (sổ không đổi)
    Ngược lại nếu choice == "3":
        In menu phụ chọn giải pháp (1 hoặc 2)
        Gọi reconcile_v1 hoặc reconcile_v2, in 3 nhóm kết quả (rỗng in "(không có)")
        Nếu chọn sai -> in "Lựa chọn không hợp lệ."
    Ngược lại nếu choice == "4":
        Gọi benchmark((1000, 2000, 4000)) và in bảng thời gian + hệ số tăng
    Ngược lại nếu choice == "5":
        In "Đã lưu biên bản đối soát. Tạm biệt!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Hai giải pháp đối soát

### Giải pháp 1: Dò tuyến tính lồng nhau (`reconcile_v1`)

- **Ý tưởng:** Với mỗi giao dịch trong sổ hệ thống, duyệt tuần tự toàn bộ sao kê ngân hàng để tìm mã khớp; không thấy thì đưa vào `only_system`, thấy nhưng khác số tiền thì đưa vào `mismatch`. Sau đó duyệt ngược lại từng giao dịch ngân hàng để tìm các mã không có trong hệ thống (`only_bank`). Cuối cùng sắp xếp cả 3 danh sách kết quả theo mã.
- **Minh họa trên dữ liệu mẫu:**
  - `system`: `VP1001(150k), VP1002(2300k), VP1003(89k), VP1005(560k), VP1006(1200k)`
  - `bank`: `VP1006(1200k), VP1001(150k), VP1003(98k), VP1004(45k), VP1002(2300k)`
  - Quét `system` vào `bank`:
    - `VP1001` khớp `150k` -> bỏ qua.
    - `VP1002` khớp `2300k` -> bỏ qua.
    - `VP1003` thấy ở `bank` nhưng `89k != 98k` -> `mismatch.append(("VP1003", 89000, 98000))`.
    - `VP1005` không thấy trong `bank` -> `only_system.append("VP1005")`.
    - `VP1006` khớp `1200k` -> bỏ qua.
  - Quét `bank` vào `system`: chỉ `VP1004` không thấy -> `only_bank.append("VP1004")`.
- **Mã giả:**
```text
only_system = [], only_bank = [], mismatch = []
Với mỗi (sys_code, sys_amt) trong system:
    found = False
    Với mỗi (bank_code, bank_amt) trong bank:
        Nếu bank_code == sys_code:
            found = True
            Nếu sys_amt != bank_amt:
                thêm (sys_code, sys_amt, bank_amt) vào mismatch
            thoát vòng trong
    Nếu không found:
        thêm sys_code vào only_system
Với mỗi (bank_code, _) trong bank:
    Nếu không tồn tại sys_code == bank_code trong system:
        thêm bank_code vào only_bank
Sắp xếp tăng dần only_system, only_bank, mismatch
Trả về (only_system, only_bank, mismatch)
```

### Giải pháp 2: Dùng bảng băm / Dictionary (`reconcile_v2`)

- **Ý tưởng:** Chuyển hai sổ thành hai từ điển (`system_map`, `bank_map`) ánh xạ `mã -> số tiền`. Việc kiểm tra sự tồn tại và lấy số tiền của một mã chỉ mất $O(1)$ trung bình thay vì duyệt cả sổ $O(n)$. Sau đó sắp xếp 3 danh sách sai lệch theo mã.
- **Minh họa trên dữ liệu mẫu:**
  - `system_map = {"VP1001": 150000, "VP1002": 2300000, "VP1003": 89000, "VP1005": 560000, "VP1006": 1200000}`
  - `bank_map = {"VP1006": 1200000, "VP1001": 150000, "VP1003": 98000, "VP1004": 45000, "VP1002": 2300000}`
  - Duyệt `system_map`: `VP1005` không có trong `bank_map` -> `only_system`; `VP1003` có `89000 != 98000` -> `mismatch`.
  - Duyệt `bank_map`: `VP1004` không có trong `system_map` -> `only_bank`.
  - Sắp xếp 3 danh sách -> kết quả giống hệt Giải pháp 1.
- **Mã giả:**
```text
system_map = {code: amt với mỗi (code, amt) trong system}
bank_map   = {code: amt với mỗi (code, amt) trong bank}
only_system = [], mismatch = []
Với mỗi (code, sys_amt) trong system_map:
    Nếu code không có trong bank_map:
        thêm code vào only_system
    Ngược lại nếu sys_amt != bank_map[code]:
        thêm (code, sys_amt, bank_map[code]) vào mismatch
only_bank = [code với mỗi code trong bank_map nếu code không có trong system_map]
Sắp xếp tăng dần only_system, only_bank, mismatch
Trả về (only_system, only_bank, mismatch)
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 (`reconcile_v1`) | Giải pháp 2 (`reconcile_v2`) |
|---|---|---|
| Tốc độ (Big-O, số đo) | $O(n \times m)$ (nếu $n \approx m$ là $O(n^2)$). Với $n = 4.000$ mất `318.4 ms`, tăng ~x4 khi $n$ tăng x2. | $O(n + m + k \log k)$ (trung bình tuyến tính $O(n)$ khi số sai lệch $k \ll n$). Với $n = 4.000$ chỉ mất `0.8 ms`, tăng ~x2 khi $n$ tăng x2. |
| Bộ nhớ phụ | $O(k)$ chỉ lưu danh sách kết quả sai lệch. | $O(n + m)$ để tạo thêm hai `dict` ánh xạ mã -> tiền. |
| Độ dễ đọc | Dễ hiểu tư duy cơ bản nhưng nhiều vòng lặp lồng nhau và biến cờ `found`. | Ngắn gọn, trực quan, thể hiện rõ logic đối chiếu theo khóa. |
| Dễ bảo trì | Trung bình; khó mở rộng nếu cần đối chiếu thêm nhiều trường. | Rất dễ bảo trì và mở rộng nhờ cấu trúc ánh xạ theo mã giao dịch. |
| Phù hợp ngày sale | **Không phù hợp**: với 100.000 giao dịch sẽ cần ~200 giây (hơn 3 phút), quá chậm. | **Rất phù hợp**: 100.000 giao dịch chạy xong trong chưa tới 0.1 giây (dưới giới hạn 2 giây). |

Phiên bản Python, máy đo: Python 3.14.6 trên Windows.

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 19.7 | 0.2 |
| 2.000 | 79.2 (x4.0) | 0.4 (x2.0) |
| 4.000 | 318.4 (x4.0) | 0.8 (x2.1) |

Lựa chọn và lý do: Chọn **Giải pháp 2 (`reconcile_v2`)** cho ngày sale. Khi quy mô giao dịch vượt 100.000, thời gian của Giải pháp 1 tăng theo bình phương ($O(n^2)$) gây nghẽn giờ chốt sổ, trong khi Giải pháp 2 chỉ tăng tuyến tính ($O(n)$) nhờ bảng băm `dict`, nhanh hơn hàng trăm đến hàng nghìn lần mà bộ nhớ phụ $O(n)$ hoàn toàn nằm trong khả năng của máy chủ hiện đại.
