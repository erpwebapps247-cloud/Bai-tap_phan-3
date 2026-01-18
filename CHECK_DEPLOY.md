# Hướng dẫn Kiểm tra Lỗi Deploy Streamlit Cloud

## Bước 1: Xem Logs Chi Tiết ⚠️ QUAN TRỌNG NHẤT

1. Vào trang Streamlit Cloud: https://share.streamlit.io/
2. Click vào **app của bạn**
3. Click nút **"⋮"** (3 chấm) ở góc trên bên phải
4. Chọn **"Manage app"**
5. Click tab **"Logs"** 
6. **Copy toàn bộ error message** và stack trace

Logs sẽ cho biết CHÍNH XÁC lỗi gì, ví dụ:
```
FileNotFoundError: [Errno 2] No such file or directory: 'HDLD_Mau.txt'
ModuleNotFoundError: No module named 'xyz'
SyntaxError: invalid syntax
AttributeError: 'NoneType' object has no attribute 'xyz'
```

## Bước 2: Checklist Các File Cần Có

Đảm bảo các file sau **ĐÃ ĐƯỢC COMMIT** vào GitHub:

- [x] `app.py` ✅
- [x] `requirements.txt` ✅
- [ ] `HDLD_Mau.txt` ⚠️ **KIỂM TRA LẠI** - File này QUAN TRỌNG!
- [x] `pages/` folder và tất cả file `.py` ✅
- [ ] `.gitignore` ✅

**Kiểm tra `HDLD_Mau.txt` có trong repo:**
```bash
# Trên GitHub, kiểm tra file có trong root folder không
# Hoặc dùng git check:
git ls-files | grep HDLD_Mau.txt
```

## Bước 3: Kiểm tra `.gitignore`

Đảm bảo `.gitignore` KHÔNG ignore file `HDLD_Mau.txt`:

```bash
# Xem file có bị ignore không
git check-ignore -v HDLD_Mau.txt
# Nếu output rỗng = file không bị ignore ✅
```

## Bước 4: Test Local Trước

Trước khi deploy, test local để tìm lỗi:

```bash
# 1. Kiểm tra syntax
python -m py_compile app.py
python -m py_compile pages/*.py

# 2. Kiểm tra imports
python -c "import streamlit; import pandas; import openpyxl; print('All OK')"

# 3. Chạy app local
streamlit run app.py
```

## Bước 5: Các Lỗi Thường Gặp

### Lỗi 1: FileNotFoundError: HDLD_Mau.txt
**Nguyên nhân:** File chưa được commit
**Giải pháp:** 
```bash
git add HDLD_Mau.txt
git commit -m "Add template file"
git push
```

### Lỗi 2: ModuleNotFoundError
**Nguyên nhân:** Thiếu package trong requirements.txt
**Giải pháp:** Kiểm tra và thêm vào `requirements.txt`

### Lỗi 3: SyntaxError
**Nguyên nhân:** Lỗi cú pháp Python
**Giải pháp:** Chạy `python -m py_compile` để tìm lỗi

### Lỗi 4: st.secrets Error
**Nguyên nhân:** Chưa config secrets hoặc code xử lý sai
**Giải pháp:** Thêm secret trong Streamlit Cloud Settings

## Bước 6: Force Re-deploy

Sau khi sửa lỗi:
1. Commit và push lại code
2. Streamlit Cloud sẽ tự động re-deploy
3. Hoặc vào **"Manage app"** → **"Reboot app"**

## Nếu Vẫn Lỗi

Cung cấp thông tin sau để được hỗ trợ:

1. **Full error log** từ Streamlit Cloud (tab Logs)
2. **File structure** của repo GitHub
3. **requirements.txt** content
4. **Kiểm tra:** `git ls-files` để xem file nào đã được commit

---

**⚠️ LƯU Ý:** Luôn xem logs trước! Logs sẽ cho biết chính xác lỗi ở đâu.
