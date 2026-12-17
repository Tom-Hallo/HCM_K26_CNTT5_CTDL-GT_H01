# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:Đồng Văn Tiến Hưng**
- **Lớp: CNTT5**
- **Link repository: https://github.com/Tom-Hallo/HCM_K26_CNTT5_CTDL-GT_H01** 
- **Hệ điều hành (Windows/macOS): Windows**
- **Phiên bản Python (gõ `python --version`): Python 3.10.8**

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may | O(n) |Vì chỉ có 1 vòng lặp for chạy từ 0 đến len() - 1 --> n lần |
| loc_trung | O(n^2) |Chạy vòng lặp for đến hết --> n lần và có dòng kiểm tra từng con có nằm trong ket_qua --> n lần --> n x n = n^2 |
| goi_het | O(n^2) |Dòng While duyệt hết ds_cho --> n lần và vì có dùng .append() --> n lần ( nếu như trường hợp xấu nhất phải mở rổng kích thước ) --> O(n^2) |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [X] huy_bao_hanh
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [X] hoan_tac đẩy thao tác vào _lam_lai
- [X] lam_lai
- [X] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
>>> la_doi_xung("PP") 
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "D:\HCM_K26_CNTT5_CTDL-GT_H01\starter-kit\starter-kit\phonedoc\de_quy.py", line 21, in la_doi_xung
    return la_doi_xung(ma[1:-1])
  File "D:\HCM_K26_CNTT5_CTDL-GT_H01\starter-kit\starter-kit\phonedoc\de_quy.py", line 19, in la_doi_xung
    if ma[0] != ma[-1]:
IndexError: string index out of range

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

Ví dụ như là dùng "PP" khi mà di chuyển vị trí [1:-1] trong cái đoạn dòng return thì sẽ xét tiếp theo là "" mà trong khi đó len chỉ xét là 1 mới trả True nhưng "" có độ dài lại là  0--> gây ra lỗi xung đột string index out of range --> Cần phải chỉnh sửa dùng kiểm tra if là (if len(ma) <= 1:) thay vì (if len(ma) == 1:)   