# Slide Vô Ngã Trà

Trang slide tĩnh (một file `public/index.html`), chạy bằng `server.js` không cần thư viện.

## Chạy thử trên máy

    node server.js
    # mở http://localhost:3000

Điều khiển: phím mũi tên, phím cách, bấm vào màn hình, vuốt trên điện thoại. Phím F để toàn màn hình. Thêm `#5` vào cuối link để mở thẳng slide 5.

## Đưa lên GitHub

    cd slides-site
    git init
    git add .
    git commit -m "Slide Vo Nga Tra"
    git branch -M main
    git remote add origin https://github.com/<ten-tai-khoan>/<ten-repo>.git
    git push -u origin main

## Tạo link public trên Railway

1. Vào railway.com, chọn New Project, rồi Deploy from GitHub repo, chọn repo vừa đẩy lên.
2. Railway tự nhận Node và chạy `npm start`.
3. Mở service, vào Settings, Networking, bấm Generate Domain. Bạn nhận link dạng `https://ten-du-an.up.railway.app`.
4. Gửi link đó cho mọi người. Mỗi lần `git push` lên main, Railway tự cập nhật.
