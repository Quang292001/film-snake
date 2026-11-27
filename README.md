# Film Snake

Game rắn săn mồi chủ đề nhiếp ảnh, viết bằng HTML Canvas và JavaScript thuần, không dùng thư viện.

Bạn điều khiển một dải phim có đầu là máy ảnh, nhặt cuộn phim để dài thêm và mở khoá ảnh vào album.

## Cách chơi
- Phím mũi tên hoặc WASD để di chuyển, P hoặc Esc để tạm dừng
- Trên điện thoại: vuốt trên bàn chơi hoặc dùng nút mũi tên
- Cuộn phim: +10 điểm
- Tia flash: chậm lại 5 giây
- Ống kính vàng: x2 điểm trong 8 giây
- Ảnh hiếm: +50 điểm và mở khoá 1 ảnh trong album, biến mất sau 6 giây

## Kỹ thuật
- Game loop chạy bằng `requestAnimationFrame`, logic đi theo nhịp cố định (fixed timestep)
- Vị trí được nội suy giữa các nhịp nên rắn trượt mượt
- Kỷ lục và album lưu trong `localStorage`

## Chạy thử
Mở `index.html` bằng trình duyệt là chơi được.
