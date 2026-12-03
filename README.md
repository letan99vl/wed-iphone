# Trần Phú Mobile — Danh mục Tết 2027

## Bản danh mục tĩnh

Trang chủ: `index.html` và `docs/index.html`. Dữ liệu chung nằm tại `products.json` (đồng bộ thêm `docs/products.json`). Ảnh lưu riêng ở `product-images/`. Không có máy mẫu, giỏ hàng, đặt cọc hoặc lưu thông tin khách hàng.

## Quản trị sản phẩm

1. Mở trang web qua HTTPS, bấm mũi tên nhỏ cuối trang và nhập mật khẩu giao diện của chủ shop. Mật khẩu này không phải cơ chế xác thực máy chủ.
2. Tạo Fine-grained personal access token tại https://github.com/settings/personal-access-tokens/new . Resource owner: `letan99vl`; Repository access: Only select repositories → `wed-iphone`; Repository permissions → Contents: Read and write. Nên đặt hạn sử dụng ngắn.
3. Nhập token trực tiếp trong trang quản trị tin cậy. Không gửi token qua tin nhắn, không đưa token vào mã nguồn. Token chỉ giữ trong bộ nhớ khi mở quản trị.
4. Thêm máy: nhập tên, loại, tình trạng, giá; có thể thêm dung lượng, pin, màu, số lượng, bảo hành, mô tả và tối đa 4 ảnh. Ảnh đầu là ảnh đại diện, được nén thành JPEG.
5. Lưu lên website. Trang quản trị dùng GitHub API tạo một commit cho danh mục và các ảnh mới, không ghi đè thay đổi đồng thời. Có thể sửa hoặc xóa sản phẩm. Dữ liệu khách thấy sau khi GitHub cập nhật bộ nhớ đệm/triển khai.
6. Đóng quản trị để xóa token khỏi phiên. Khi đăng nhập lại cần nhập token còn hiệu lực.

Kho công khai nên không đưa thông tin riêng tư, khóa API hoặc ảnh cá nhân vào danh mục. Ảnh đã xóa khỏi phiên bản hiện tại vẫn có thể tồn tại trong lịch sử Git.

GitHub Pages chỉ nên dùng để trình diễn/giới thiệu trong phạm vi điều khoản dịch vụ; nếu vận hành kinh doanh, sử dụng hosting hỗ trợ thương mại, chẳng hạn Cloudflare. Mã nguồn danh mục có thể chuyển sang hosting khác; với cơ chế này quyền ghi vẫn dựa vào GitHub.
