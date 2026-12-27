# Mã dựng video, ảnh và file Scratch

Mã JavaScript tạo ra các file trong [video](../video), [anh](../anh) và [scratch](../scratch). Chỉ cần khi muốn sửa rồi xuất lại.

## Cần cài

- Node.js 22 trở lên
- Google Chrome. Nếu không nằm ở `/usr/bin/google-chrome` thì đặt biến môi trường `CHROME` là đường dẫn tới Chrome
- ffmpeg, gọi được từ dòng lệnh

## Chạy

```bash
npm install
npm run xem-truoc   # ảnh từng cảnh, lưu ở st/
npm run video       # 4 video, lưu ở out/
npm run anh         # 4 ảnh bài viết, lưu ở img/
npm run scratch     # 2 file Scratch, lưu ở sb/
```

Xuất xong thì tự chép file sang `video/`, `anh/`, `scratch/`. Lệnh không ghi đè các folder đó.

## Sửa ở đâu

| Muốn sửa | File |
|---|---|
| Lời, chữ đề, thứ tự cảnh | `data.js` |
| Hình vẽ, màu | `draw.js` |
| Cỡ chữ, bố cục khung hình | `page.html` |
| Ảnh kèm bài viết | `img.js` |
| Chương trình Scratch mẫu | `sb3.js` |

Sửa lời trong `data.js` thì sửa cả [kịch bản](../03-kich-ban-video.md) cho khớp. Thời lượng mỗi cảnh tự tính theo số tiếng, khoảng 3 tiếng mỗi giây.
