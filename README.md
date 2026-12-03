# Trần Phú Mobile — Tết 2027 (V2)

Mã nguồn website bán iPhone, quản trị, địa chỉ giao hàng, đặt cọc QR. Không chạy thương mại trên GitHub Pages; triển khai Cloudflare Workers + D1.

## Kết nối GitHub với Cloudflare
1. Cloudflare Dashboard → Workers & Pages → Create application → GitHub → chọn `letan99vl/wed-iphone`, nhánh `main`.
2. Tên Worker: `tran-phu-mobile`; thư mục gốc: `/`; deploy command: `npx wrangler deploy`.
3. D1 binding `DB` được Wrangler 4.45+ tự tạo nếu chưa có. Kiểm tra binding, vào D1 → Console và chạy `schema.sql`.
4. Worker → Settings → Variables and Secrets: tạo hai Secret `ADMIN_PASSWORD` (ít nhất 12 ký tự) và `SESSION_SECRET` (ngẫu nhiên ít nhất 32 ký tự). Không commit bí mật lên GitHub.
5. Mở URL workers.dev được cấp, đăng nhập quản trị, đăng máy thật, nhập thông tin shop và QR, thử một đơn trước khi gửi khách. Không dùng bản demo để lưu thông tin khách.

## Hướng dẫn chi tiết V2

# TRẦN PHÚ MOBILE — Tết Đinh Mùi 2027 — V2 (QR đặt cọc + địa chỉ)

## 1. Xem thử ngay
Mở `XEM_THU.html` bằng Chrome/Edge trên máy tính (tải file về và mở, không chỉ xem nội dung file trong khung chat). Bản xem thử có 8 máy minh họa, không phải hàng thật. Cuối trang có nút **Quản trị cửa hàng**; mật khẩu thử: `demo`. Dữ liệu thử chỉ lưu trong trình duyệt. Không nhập thông tin khách hàng thật vào bản thử.

## 2. Đưa website lên mạng miễn phí (Cloudflare Workers + D1)
Không cần mua tên miền. Chọn gói Workers Free; tránh bật gói trả phí nếu muốn giới hạn chi phí. Địa chỉ thật được Cloudflare cấp theo tên Worker và tài khoản, ví dụ `tran-phu-mobile.<ten-tai-khoan>.workers.dev` nếu tên còn khả dụng.

1. Đăng ký hoặc đăng nhập tại https://dash.cloudflare.com/.
2. Tìm **D1 SQL Database** trong trang quản lý, tạo cơ sở dữ liệu mới tên `tran-phu-mobile-db`. Mở database → Console. Mở file `schema.sql`, chạy các lệnh SQL trong đó (nếu console chỉ nhận từng lệnh, chạy lần lượt mỗi câu kết thúc bằng dấu chấm phẩy). Cơ sở dữ liệu mới không có hàng mẫu.
3. Mở **Workers & Pages** → Create application / Create Worker → tạo Worker tên `tran-phu-mobile` (hoặc tên khác nếu bị trùng). Chọn mẫu Hello World và triển khai để tạo Worker.
4. Chọn Worker vừa tạo → **Bindings** → Add binding → **D1 database**. Tên biến là `DB` (viết hoa), chọn database vừa tạo.
5. Chọn **Settings** → **Variables and Secrets** → Add. Tạo hai biến kiểu **Secret**: `ADMIN_PASSWORD` (mật khẩu riêng của bạn, tối thiểu 12 ký tự, không có khoảng trắng đầu/cuối) và `SESSION_SECRET` (chuỗi ngẫu nhiên riêng, tối thiểu 32 ký tự). Không dùng `demo`, không đưa mật khẩu vào mã nguồn hoặc gửi công khai. Lưu/Deploy thay đổi.
6. Chọn **Edit code**, mở file `worker.mjs` bằng trình soạn thảo văn bản, sao chép toàn bộ nội dung thay thế mã Worker hiện tại, bấm Deploy. File này đã gộp giao diện và API máy chủ, không cần upload `public` riêng. Không dán `XEM_THU.html` vào Worker.
7. Mở URL workers.dev được Cloudflare cung cấp. Vào cuối trang → Quản trị cửa hàng, đăng nhập bằng `ADMIN_PASSWORD`. Tab Thông tin shop: nhập địa chỉ, hotline, Zalo, Facebook; chọn Tết 2027 hoặc giao diện bình thường. Tab Sản phẩm: đăng ảnh, giá, dung lượng, pin, bảo hành, tình trạng, số lượng và giới hạn sử dụng. Tab Đơn hàng: xem địa chỉ người mua, xác nhận đơn và tiền cọc sau khi đối chiếu tài khoản.
8. Thử đặt một đơn với dữ liệu giả và kiểm tra trong quản trị. Kiểm tra trên chính điện thoại và máy tính của bạn trước khi công bố URL. Xóa/đánh dấu hủy đơn thử.

Tài liệu chính thức: https://developers.cloudflare.com/d1/best-practices/remote-development/ và https://developers.cloudflare.com/workers/configuration/secrets/ . Cloudflare có thể thay đổi tên các mục trên dashboard.

## 3. Lưu ý vận hành
- Ba danh mục: iPhone ẩn, iPhone bypass, iPhone quốc tế. Mô tả trung thực hạn chế sử dụng, tình trạng khóa và nguồn gốc; không đăng máy không rõ nguồn gốc.
- Website nhận yêu cầu đặt hàng và đặt cọc bằng ảnh QR ngân hàng do chủ shop tải lên. Chưa tích hợp xác nhận thanh toán, hoàn tiền hay giao hàng tự động. Tồn kho kiểm tra ở máy chủ khi tạo đơn nhưng chưa tự trừ để tránh khóa hàng khi khách gửi đơn ảo. Chủ shop xác nhận với khách và cập nhật kho khi bán.
- Mỗi sản phẩm lưu một ảnh JPEG đã nén; khách xem ảnh thật sau khi chủ shop đăng.
- Dữ liệu thật lưu trong D1; sao lưu định kỳ và chỉ chủ shop có quyền xem đơn. Thông báo chính sách riêng tư, giao nhận, bảo hành, đổi trả theo hoạt động thật trước khi bán công khai.
- Gói miễn phí có giới hạn sử dụng. Nếu vượt giới hạn, yêu cầu có thể thất bại đến khi hạn mức được đặt lại.
- Chưa triển khai vào Cloudflare thật. Cần kiểm tra quét QR và đặt hàng trên thiết bị thật trước khi công bố.

## 4. Cấu hình cọc và nâng cấp V1
- Nếu tạo mới database, chỉ chạy `schema.sql`. Nếu đã có database V1, sao lưu trước rồi chạy `migration_v2.sql` **một lần** (từng lệnh ALTER TABLE); không chạy migration trên database tạo mới từ V2. Sau đó thay toàn bộ mã Worker bằng `worker.mjs` V2. Không xóa database cũ.
- Quản trị → Thông tin shop → Đặt cọc bằng QR ngân hàng. Nhập ngân hàng, tên chủ tài khoản, số tài khoản, mức cọc mỗi đơn (gợi ý mặc định 500.000đ, sửa theo ý shop), điều kiện hủy/hoàn cọc thực tế. Tải ảnh QR nhận tiền từ app ngân hàng (PNG/JPG/WebP ≤ 400 KB, giữ nguyên viền trắng, không đặt sẵn số tiền/nội dung). Bật tính năng rồi Lưu thông tin. Không cần mật khẩu ngân hàng. Ảnh QR và thông tin nhận tiền hiển thị cho khách khi đặt cọc.
- Khách chọn nhận tại shop hoặc giao hàng. Giao hàng bắt buộc nhập tỉnh/thành, xã/phường, số nhà/đường/ấp; tên và số điện thoại luôn bắt buộc. Chọn gửi đơn chưa cọc hoặc cọc QR (nếu shop bật). Đơn cọc được lưu trước khi hiển thị QR, mức cọc được tính lại tại máy chủ và giới hạn bằng tổng tiền hàng. Khách nhập số tiền/nội dung `COC <mã đơn>` trong app ngân hàng, kiểm tra người nhận, và lưu mã đơn. QR tĩnh không tự điền số tiền/mã đơn; phí giao hàng nếu có do shop xác nhận riêng.
- Quản trị → Đơn hàng → Tiền cọc: Chờ nhận cọc / Đã nhận cọc / Đã hoàn cọc. Chỉ thay đổi sau khi đối chiếu giao dịch thực; thao tác này không chuyển hoặc hoàn tiền. Không tự giữ kho; xác nhận còn hàng với khách trước khi chuyển tiền. Cọc được trừ khỏi số tiền hàng còn phải thu chỉ sau khi được đánh dấu đã nhận.
- Bản demo dùng dữ liệu giả. QR do chủ shop tải lên chỉ xem được trong quản trị demo, không hiển thị ảnh quét thanh toán ở bước đặt cọc demo. Dữ liệu demo lưu cục bộ; không nhập tài khoản ngân hàng thật hoặc thông tin khách thật ở demo.

## 5. Các tệp
- `worker.mjs` — mã hoàn chỉnh dán trực tiếp vào Worker.
- `schema.sql` — cấu trúc database mới.
- `migration_v2.sql` — cập nhật database V1, chạy một lần.
- `XEM_THU.html` — bản demo tự chứa, chạy offline.
- `public/` và `src/` — mã nguồn gốc để tùy chỉnh. Sau khi sửa, chạy `python build.py` để tạo lại Worker và demo.
