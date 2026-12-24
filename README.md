# XREF_SDD — Trang công khai (chỉ xem)

Thư mục này chứa 2 file cần đưa lên GitHub Pages:

- `index.html` — trang **chỉ xem** (không đánh dấu, không nhập JSON, không đặt lại; vẫn xuất PNG/PDF). Trang tự đọc `state.json` cùng thư mục, tự cập nhật mỗi 45 giây.
- `state.json` — trạng thái “đã thi công” hiện tại. File này do nút **Đồng bộ công khai** trong file chính ghi lên GitHub; không sửa tay.

## Thiết lập lần đầu (khoảng 2 phút)

1. Trên GitHub, tạo kho **Public** (ví dụ `xref-sdd-thi-cong`), không cần README.
2. Trong kho, bấm **Add file → Upload files**, kéo thả `index.html` và `state.json` vào, rồi **Commit changes** vào nhánh `main`.
3. Vào **Settings → Pages**: Source = **Deploy from a branch**, Branch = `main`, thư mục = `/(root)` → **Save**.
4. Đợi 1–2 phút, mở link `https://<username>.github.io/<repo>/` để kiểm tra trang chỉ xem.
5. Tạo **Fine-grained personal access token** tại GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token:
   - Repository access: **Only select repositories** → chọn kho vừa tạo.
   - Permissions → Repository permissions → **Contents: Read and write**.
   - Copy token (chỉ hiện 1 lần).
6. Mở file chính `XREF_SDD_thi_cong.html` trên Desktop → bấm **Đồng bộ công khai** → nhập username, tên kho, token → **Đẩy trạng thái ngay**.

## Sử dụng hằng ngày

- Mở file chính, đánh dấu các cấu kiện đã thi công như bình thường.
- Bấm **Đồng bộ công khai** để đẩy trạng thái mới lên `state.json`. Có thể tick **Tự động đồng bộ sau 12 giây kể từ thay đổi cuối**.
- GitHub Pages thường cập nhật sau khoảng 1 phút; người xem đang mở trang sẽ thấy kết quả mới sau tối đa 45 giây nữa (hoặc bấm “Tải lại trạng thái”).
- Token và cấu hình chỉ lưu trong trình duyệt của bạn (localStorage), không nằm trong file HTML.

## Lưu ý

- Trang công khai là HTML tĩnh: ai cũng xem được nguồn và dữ liệu bản vẽ nhúng bên trong. Không đặt bất kỳ thông tin bí mật nào trong file.
- Trạng thái của người xem không lưu lại và không ảnh hưởng lẫn nhau; tất cả cùng thấy một kết quả do file chính đồng bộ lên.
