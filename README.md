# Vinatea – Gợi ý trà (bản demo)

Trang web gợi ý loại trà Vinatea phù hợp cho khách hàng sau khi quét mã QR.
Khách trả lời 4–6 câu hỏi ngắn, hệ thống gợi ý 1 sản phẩm chính và 2 lựa chọn thay thế,
kèm nút dẫn sang trang sản phẩm trên https://travinatea.com.vn.

## Tính năng hiện có

- Bộ câu hỏi rẽ nhánh: **mua để dùng** (thời điểm uống, mong muốn, caffeine, khẩu vị, cách pha) và **mua để biếu** (người nhận, ngân sách).
- Ô "kể thêm" tuỳ chọn, nhận diện từ khoá (mang thai, lạnh bụng, người lớn tuổi, văn phòng, huyết áp…).
- Lọc trà có caffeine khi khách uống buổi tối, nhạy caffeine hoặc đang mang thai.
- Cảnh báo hỏi ý kiến bác sĩ khi khách nhắc tới thai kỳ, bệnh nền hoặc đang dùng thuốc.
- Danh mục 32 sản phẩm đại diện: tên, ảnh, giá, thành phần và hướng dẫn pha lấy từ travinatea.com.vn (12/2026).
- Kết quả trực quan: ảnh sản phẩm, thang độ đậm / hương thơm / caffeine, các bước pha bằng biểu tượng.
- Lưu ý caffeine: chỉ Trà Vinatea Good Night dùng trà đã tách caffeine; các trà thảo mộc khác có phối trà xanh hoặc trà đen.

> Phần "AI hiểu nhu cầu" hiện được mô phỏng bằng quy tắc. Bản tiếp theo sẽ gọi mô hình AI qua một hàm máy chủ (Vercel / Cloudflare Workers).

## Cấu trúc

```
index.html   Toàn bộ giao diện, dữ liệu sản phẩm (biến P) và logic gợi ý (hàm pick)
README.md
```

## Chạy thử trên máy

Mở trực tiếp file `index.html` bằng trình duyệt, không cần cài đặt gì.

## Đưa lên mạng bằng GitHub Pages

1. Vào **Settings → Pages** của repo.
2. Ở mục **Build and deployment**, chọn *Source: Deploy from a branch*, nhánh `main`, thư mục `/ (root)`, bấm **Save**.
3. Sau 1–2 phút, trang có địa chỉ dạng `https://<tài-khoản>.github.io/<tên-repo>/`.
4. Dùng địa chỉ này để tạo mã QR.

## Chỉnh sửa nội dung

- **Sản phẩm, giá, mô tả:** sửa trong biến `P` ở đầu thẻ `<script>`.
- **Câu hỏi và lựa chọn:** sửa trong biến `Q`.
- **Quy tắc gợi ý:** sửa trong hàm `pick()`.

## Việc cần làm tiếp

- [ ] Bộ phận pháp chế duyệt câu chữ mô tả công dụng.
- [ ] Đồng bộ tự động giá, tình trạng còn hàng từ Haravan.
- [ ] Gắn mô hình AI qua hàm máy chủ (khoá API lưu trong biến môi trường, không đưa lên GitHub).
- [ ] Thống kê ẩn danh: nhu cầu khách chọn, sản phẩm được gợi ý, tỉ lệ bấm mua.

Sản phẩm là thực phẩm, không phải là thuốc và không có tác dụng thay thế thuốc chữa bệnh.
