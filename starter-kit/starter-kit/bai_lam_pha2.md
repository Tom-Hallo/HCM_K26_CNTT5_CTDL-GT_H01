# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:Đồng Văn Tiến Hưng**
- **Lớp: CNTT5**
- **Link repository: https://github.com/Tom-Hallo/HCM_K26_CNTT5_CTDL-GT_H01**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): ChatGPT**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng: https://chatgpt.com/s/cx_6b234f4f17388191990ab156bd1e2553**

## 4.6. Máy rời hàng chờ

> Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

- [X] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
PS D:\HCM_K26_CNTT5_CTDL-GT_H01\starter-kit\starter-kit\phonedoc> python -m pytest -q test_roi_hang.py
C:\Users\ADMIN\AppData\Local\Programs\Python\Python310\lib\site-packages\pytest_asyncio\plugin.py:300: PytestDeprecationWarning: The configuration option "asyncio_default_fixture_loop_scope" is unset.
The event loop scope for asynchronous fixtures will default to the "fixture" caching scope. Future versions of pytest-asyncio will default the loop scope for asynchronous fixtures to "function" scope. Set the default fixture loop scope explicitly in order to avoid unexpected behavior in the future. Valid fixture loop scopes are: "function", "class", "module", "package", "session"

  warnings.warn(PytestDeprecationWarning(_DEFAULT_FIXTURE_LOOP_SCOPE_UNSET))
..                                                                                                                                     [100%]
============================================================= warnings summary ==============================================================
C:\Users\ADMIN\AppData\Local\Programs\Python\Python310\lib\site-packages\anyio\pytest_plugin.py:14
  C:\Users\ADMIN\AppData\Local\Programs\Python\Python310\lib\site-packages\anyio\pytest_plugin.py:14: PytestRemovedIn10Warning: _pytest.python.CallSpec2 has been renamed to CallSpec.
  The CallSpec2 alias will be removed in pytest 10.
  Update imports to use CallSpec instead.
  See https://docs.pytest.org/en/stable/deprecations.html#callspec2-renamed
    from _pytest.python import CallSpec2

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
2 passed, 1 warning in 0.03s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("BH-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có BH-111, máy đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng BH-111, BH-222, BH-333; máy cuối rời hàng, sau đó thêm BH-444
   roi_hang trả True; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm BH-444: to_list() = ['BH-111', 'BH-222', 'BH-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng BH-111, BH-222; gọi roi_hang("BH-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | — |
| TH2. Hàng chỉ có 1 máy, máy đó rời hàng | Đúng | — |
| TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới | Đúng | — |
| TH4. Mã bảo hành không có trong hàng | Đúng | — |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Trong trường hợp xấu nhất, phải duyệt qua toàn bộ n node khi giá trị cần tìm nằm ở cuối hàng hoặc không tồn tại. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cần cập nhật các liên kết, head, tail khi cần và giảm _size đi 1, không phụ thuộc vào số lượng node. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không, độ phức tạp của cả roi_hang trong trường hợp xấu nhất vẫn là O(n). Mặc dù danh sách liên kết đôi cho phép truy cập trực tiếp node đứng trước, việc tìm node đầu tiên có giá trị value vẫn có thể phải duyệt qua toàn bộ n node.
