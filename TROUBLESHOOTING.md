# Xử lý lỗi khi Deploy Streamlit Cloud

## Lỗi "Oh no. Error running app"

Đây là lỗi chung, có thể do nhiều nguyên nhân. Hãy kiểm tra từng bước sau:

## 1. Kiểm tra Logs trên Streamlit Cloud

1. Vào trang quản lý app trên Streamlit Cloud
2. Click vào **"Manage app"** → **"Logs"**
3. Xem chi tiết lỗi trong logs để biết nguyên nhân cụ thể

## 2. Các lỗi phổ biến và cách xử lý

### ❌ Lỗi: "ModuleNotFoundError" hoặc "ImportError"

**Nguyên nhân:** Thiếu package trong `requirements.txt`

**Giải pháp:**
- Kiểm tra `requirements.txt` có đầy đủ dependencies
- Đảm bảo có version cụ thể (không dùng `*`)

### ❌ Lỗi: "FileNotFoundError: HDLD_Mau.txt"

**Nguyên nhân:** File template không có trong repository

**Giải pháp:**
- Đảm bảo file `HDLD_Mau.txt` đã được commit vào GitHub
- Kiểm tra file không bị ignore trong `.gitignore`

### ❌ Lỗi: "AttributeError" với `st.secrets`

**Nguyên nhân:** Code cố gắng truy cập `st.secrets` khi chưa được cấu hình

**Giải pháp:**
- Code đã có try/except, nhưng nếu vẫn lỗi, thêm secret vào Streamlit Cloud
- Hoặc đảm bảo code xử lý trường hợp secrets không tồn tại

### ❌ Lỗi: "SyntaxError" hoặc "IndentationError"

**Nguyên nhân:** Lỗi cú pháp Python

**Giải pháp:**
- Chạy `python -m py_compile app.py` để kiểm tra lỗi syntax
- Chạy `python -m py_compile pages/*.py` để kiểm tra tất cả files

### ❌ Lỗi: "File Excel not found"

**Nguyên nhân:** Code cố gắng đọc file Excel chưa tồn tại

**Giải pháp:**
- Code đã xử lý `FileNotFoundError`, nhưng cần đảm bảo logic đúng
- File Excel sẽ được tạo tự động khi cần

## 3. Checklist trước khi deploy

- [ ] Tất cả file Python không có lỗi syntax
- [ ] `requirements.txt` đầy đủ và đúng format
- [ ] File `HDLD_Mau.txt` đã được commit
- [ ] `.gitignore` không loại trừ file cần thiết
- [ ] Code xử lý lỗi `st.secrets` đúng cách
- [ ] Không có API key hardcode trong code

## 4. Cách debug chi tiết

### Bước 1: Test local trước

```bash
# Kiểm tra imports
python -c "import streamlit; print('OK')"
python -c "import pandas; print('OK')"
python -c "import openpyxl; print('OK')"

# Chạy app local
streamlit run app.py
```

### Bước 2: Kiểm tra file structure

Đảm bảo có các file sau trong repo:
```
.
├── app.py
├── requirements.txt
├── HDLD_Mau.txt  ← QUAN TRỌNG!
├── pages/
│   ├── Hoa_don_ban_ra.py
│   ├── Hoa_don_mua_vao.py
│   ├── Ket_qua_kinh_doanh.py
│   ├── Lay_thong_tin_CCCD.py
│   └── Tao_moi_HDLD_CN.py
└── .gitignore
```

### Bước 3: Xem logs trên Streamlit Cloud

Logs sẽ cho biết:
- Lỗi cụ thể là gì
- Dòng code nào gây lỗi
- Stack trace đầy đủ

## 5. Kiểm tra code an toàn

Đảm bảo tất cả import có xử lý lỗi:

```python
# ✅ Tốt - có try/except
try:
    from config import OPENAI_API_KEY
except ImportError:
    OPENAI_API_KEY = None

# ✅ Tốt - xử lý file không tồn tại
try:
    with open('file.txt') as f:
        content = f.read()
except FileNotFoundError:
    content = ""
```

## 6. Yêu cầu hỗ trợ

Nếu vẫn gặp lỗi, cung cấp:
1. **Full error message** từ logs Streamlit Cloud
2. **Stack trace** đầy đủ
3. **File structure** của project
4. **requirements.txt** để kiểm tra dependencies

---

**Lưu ý:** Luôn kiểm tra logs trên Streamlit Cloud để có thông tin lỗi chính xác nhất!
