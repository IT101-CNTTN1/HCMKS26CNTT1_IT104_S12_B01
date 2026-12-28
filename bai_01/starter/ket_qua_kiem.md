# Phiếu kết quả đo trang cũ

Họ tên: Trần Hoàng Ân
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 px |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px; khung lọc (.filter-panel) rộng 240 px và thẻ sản phẩm (.product-card) rộng 200 px không co lại nên vượt mép phải 390 px |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Nút "Thêm vào giỏ" cao 25 px; liên kết menu là chữ 14 px nội tuyến bị bẻ hai dòng |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | innerWidth = 390, scrollWidth = 390 px (không còn cuộn ngang, mọi thứ xếp dọc một cột) |
