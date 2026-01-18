# Hướng dẫn Deploy App lên Streamlit Cloud - Từng Bước

## Bước 1: Đảm bảo Code đã Push lên GitHub ✅

Trước khi deploy, đảm bảo code đã được push lên GitHub:

```bash
git status  # Kiểm tra trạng thái
git add .
git commit -m "Ready for deployment"
git push origin main
```

**Kiểm tra trên GitHub:**
- Truy cập repository GitHub của bạn
- Đảm bảo các file sau đã có:
  - ✅ `app.py`
  - ✅ `requirements.txt`
  - ✅ `HDLD_Mau.txt` (QUAN TRỌNG!)
  - ✅ Folder `pages/` với tất cả file `.py`

## Bước 2: Deploy lên Streamlit Cloud

### 2.1. Truy cập Streamlit Cloud

1. Vào: https://share.streamlit.io/
2. Đăng nhập bằng tài khoản **GitHub**
3. Authorize Streamlit nếu được hỏi

### 2.2. Tạo App Mới

1. Click nút **"New app"** (màu xanh, góc trên bên phải)
2. Điền thông tin:

   ```
   Repository: [Chọn repository GitHub của bạn]
   Branch: main (hoặc master - tùy repo)
   Main file path: app.py
   ```

3. Click **"Deploy"**

### 2.3. Đợi Deploy

- Quá trình deploy thường mất 2-5 phút
- Bạn sẽ thấy progress bar đang build
- **KHÔNG** đóng tab trong lúc này

## Bước 3: Kiểm tra Deploy Thành Công

Sau khi deploy xong, bạn sẽ thấy:

- ✅ App URL: `https://[your-app-name].streamlit.app`
- ✅ Status: "Running"
- ✅ Không có lỗi màu đỏ

## Bước 4: Nếu Có Lỗi - Xem Logs Đúng Cách

### Cách 1: Từ App Page

1. Vào trang app của bạn trên https://share.streamlit.io/
2. Click nút **"⋮"** (3 chấm, góc trên bên phải của app card)
3. Chọn **"Manage app"**
4. Click tab **"Logs"** ở menu bên trái
5. **Scroll xuống** để xem error messages (thường ở cuối)

### Cách 2: Từ URL App

1. Vào URL app: `https://[your-app-name].streamlit.app`
2. Nếu có lỗi, sẽ hiển thị:
   ```
   Oh no.
   Error running app.
   ```
3. Click vào **"Check status"** hoặc link logs

## Bước 5: Xử lý Lỗi Thường Gặp

### ❌ Lỗi: "FileNotFoundError: HDLD_Mau.txt"

**Nguyên nhân:** File template chưa được commit

**Giải pháp:**
```bash
# Kiểm tra file có trong repo chưa
git ls-files | grep HDLD_Mau.txt

# Nếu không có, thêm vào
git add HDLD_Mau.txt
git commit -m "Add template file"
git push
```

### ❌ Lỗi: "ModuleNotFoundError"

**Nguyên nhân:** Thiếu package

**Giải pháp:**
- Kiểm tra `requirements.txt` có đầy đủ
- Streamlit Cloud sẽ tự động cài từ file này

### ❌ Lỗi: Syntax Error

**Nguyên nhân:** Lỗi cú pháp Python

**Giải pháp:**
```bash
# Test local trước
python -m py_compile app.py
python -m py_compile pages/*.py
```

## Bước 6: Cấu hình Secrets (API Key)

Sau khi deploy thành công:

1. Vào **"Manage app"** → **"Settings"** → **"Secrets"**
2. Thêm:
   ```toml
   OPENAI_API_KEY = "sk-proj-your-api-key-here"
   ```
3. Click **"Save"**
4. App sẽ tự động restart

## Checklist Trước Khi Deploy

- [ ] Code đã push lên GitHub
- [ ] File `HDLD_Mau.txt` đã được commit
- [ ] `requirements.txt` đầy đủ
- [ ] `app.py` không có lỗi syntax
- [ ] Tất cả file trong `pages/` đã commit
- [ ] `.gitignore` đã ignore `config.py` và `*.xlsx`

## Sau Khi Deploy

✅ **Thành công nếu thấy:**
- App URL hoạt động
- Không có error messages
- Có thể truy cập các trang từ sidebar

❌ **Lỗi nếu thấy:**
- "Oh no. Error running app"
- Error messages trong logs
- App không load được

---

**Lưu ý:** Nếu bạn đang thấy trang hướng dẫn deploy thay vì error logs, có nghĩa là:
1. App chưa được deploy (cần làm Bước 2)
2. Hoặc bạn đang xem nhầm trang (xem Bước 4 để tìm logs đúng)
