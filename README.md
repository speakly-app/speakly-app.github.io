# SpeaklyApp (ReadFluent)

Công cụ luyện đọc tiếng Anh chuẩn phát âm — mở trực tiếp bằng trình duyệt,
không cần cài đặt hay chạy server.

## Chạy thử

Chỉ cần mở file `english-reading-trainer.html` bằng trình duyệt (Chrome/Edge
khuyến nghị, vì dùng Web Speech API để đọc văn bản). Có thể mở trực tiếp qua
`file://` (double‑click) hoặc bật GitHub Pages cho repo này.

## Tính năng chính

- Dán văn bản tiếng Anh bất kỳ → tự tách câu/từ, hiện IPA + nghĩa tiếng Việt
  xếp chồng dưới mỗi từ (Anh → IPA → Việt).
- Đọc to bằng Web Speech API của trình duyệt, highlight đúng từ đang đọc.
- Đọc toàn bộ / đọc từ 1 câu bất kỳ / lặp lại 1 câu / lặp lại toàn bộ văn bản
  liên tục — có thể bật lặp lại ngay giữa lúc đang đọc mà không bị ngắt về
  đầu.
- Chế độ Tập trung (toàn màn hình): câu đang đọc tự phóng to + căn giữa màn
  hình, các câu khác mờ đi — có thể tắt riêng hiệu ứng zoom này nếu không
  thích, không cần thoát hẳn chế độ toàn màn hình.
- Tra IPA/nghĩa tiếng Việt OFFLINE trước (từ 2 file dữ liệu cục bộ), chỉ gọi
  API dự phòng khi từ không có trong từ điển offline.
- Ẩn/hiện riêng dòng tiếng Anh / IPA / nghĩa Việt, đổi cỡ chữ, đổi tốc độ đọc,
  đổi giọng đọc, đổi theme màu, chế độ sáng/tối, lưu trạng thái vào
  localStorage.
- Copy / tải .txt / in văn bản đã xử lý.

## Cấu trúc file

```
english-reading-trainer.html   # toàn bộ app (HTML + CSS + JS trong 1 file)
ipa-data.js                    # từ điển IPA offline (~125,000 từ, nguồn CMU
                                # Pronouncing Dictionary — public domain)
vi-data.js                     # từ điển Anh-Việt offline (~23,000 từ, nguồn
                                # @langle/en-vi, CC BY-SA 4.0)
```

Cả 3 file phải nằm CÙNG 1 thư mục — `english-reading-trainer.html` nạp 2 file
dữ liệu qua `<script src="...">` (không phải `fetch()`), nên vẫn chạy được
khi mở trực tiếp bằng `file://`, không cần server, không bị chặn bởi CORS.

## Công nghệ

Một file HTML duy nhất, không cần build. Dùng CDN cho: Tailwind CSS (Play
CDN), Google Fonts (Inter), Lucide Icons. Muốn chạy hoàn toàn offline thì tải
3 tài nguyên CDN đó về máy và đổi link trong phần `<head>`.
