# A Little Letter for Tiến — hướng dẫn

## Đăng lên GitHub Pages (link không có chữ "claude")
1. Vào github.com → New repository, đặt tên ngắn gọn (vd `for-tien`), để Public → Create.
2. Bấm "uploading an existing file", kéo thả TOÀN BỘ nội dung thư mục này (file `index.html` và thư mục `assets`) vào. Lưu ý: `index.html` phải nằm ở gốc repo, không nằm trong thư mục con. Bấm Commit.
3. Vào Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. Đợi 1–2 phút, link sẽ là: https://TEN-GITHUB-CUA-BAN.github.io/for-tien/
Hiệu ứng, font, tương tác giống hệt bản xem thử vì đây là website tĩnh.

## Thay ảnh (thư mục assets)
- tien-1.jpg  : polaroid trái (dọc, ~3:4)
- tien-3.jpg  : polaroid phải (dọc, ~2:3). Nếu đổi tỉ lệ, sửa `--ar` ở dòng `.tien3` trong CSS (vd `--ar:3/4`).
- tien-strip.jpg : dải photobooth đen trắng (dọc)
Giữ nguyên tên file là thay được ngay.

## Thay sticker
Ghi đè file PNG nền trong suốt cùng tên: frog, penguin, strawberry, alien, heart, seal (moodboard); bears, frogchoir, star, clover, bunting (trang trí); rilakkuma, pompom, snoopy, miffy, monkey, kuchi, pingu, frogs-lily, frogbow (hàng nhân vật cuối thư).

## Chỉnh vị trí / kích thước
Trong index.html, mục CSS "Bố cục: NGANG" (máy tính) và "Bố cục: DỌC" (điện thoại). Mỗi mảnh một dòng, ví dụ:
  .bears { --x:82.5; --y:49.5; --w:15.5; --r:-2deg; }
x, y = vị trí; w = rộng; r = độ nghiêng. Muốn ẩn một mảnh trên điện thoại: thêm `display:none` vào dòng tương ứng trong khối DỌC.
Muốn bớt nhân vật: xoá dòng `<div class="it late ...">` tương ứng trong phần "Sticker".

## Chỉnh nội dung thư
Tìm `<div class="body">` trong index.html, mỗi đoạn là một thẻ <p>. Lời kết ở `.closing`, chữ ký ở `.sign`. Hàng nhân vật cuối thư là `<div class="parade">`.
