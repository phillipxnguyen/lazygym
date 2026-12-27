# LazyGym

Ứng dụng tập gym chạy trên trình duyệt, tối ưu cho iPhone. Lười cũng được: app nhớ bài và mức tạ giúp bạn.

**Mở app:** https://phillipxnguyen.github.io/lazygym/

## Cài lên iPhone

1. Mở link trên bằng **Safari**.
2. Bấm **Chia sẻ** → **Thêm vào MH chính** → **Thêm**.
3. Mở từ biểu tượng LazyGym trên màn hình chính. App chạy toàn màn hình, dùng được cả khi mất mạng.

## Cách dùng

App chỉ làm một việc: nhắc bạn hôm nay tập bài gì và lần trước nâng bao nhiêu kg. Quen bài rồi thì không cần app nữa.

1. **Phòng tập (làm một lần):** danh sách 173 bài, chia theo nhóm cơ, có ảnh. Bỏ tick những bài phòng tập của bạn không có. Có nút bật/tắt nhanh theo dụng cụ (tạ đòn, tạ đơn, máy cáp, máy chuyên dụng, xà, không dụng cụ).
2. **Tập:** chọn nhanh Đẩy / Kéo / Chân / Thân trên / Toàn thân, hoặc chạm từng nhóm cơ (Ngực, Lưng, Vai, Tay trước, Tay sau, Đùi trước, Mông · đùi sau, Bắp chân, Bụng). App xếp bài từ những bài bạn có: bài đa khớp trước, rồi ưu tiên bài hiệu quả cao (đánh dấu ★), nhất là các bài tập cơ ở tư thế kéo giãn như cuốn tạ ghế dốc, duỗi tay sau qua đầu, RDL đứng trên bục, dang tay trên ghế dốc. Bài bạn tự chọn qua Đổi bài luôn được ưu tiên hơn. Không muốn tập nhóm nào thì bỏ chọn, đổi nhóm khác lúc nào cũng được; set đã tập vẫn giữ nguyên.
3. **Trong buổi tập:** mỗi bài có ảnh, số set × rep, mức tạ lần trước. Chạm ô số để đánh dấu set xong (đồng hồ nghỉ tự chạy). **Đổi bài** khi máy bận hoặc không thích; nếu phòng tập không có bài đó thì bấm "Phòng tập không có bài này". Thêm, bớt bài và set tùy ý. Muốn đổi gió thì bấm **Đổi bộ bài khác**: app thay các bài chưa tập bằng bài khác cùng nhóm cơ và cùng kiểu động tác, bấm tiếp sẽ xoay qua hết các bài trước khi lặp lại.
4. **Tập xen kẽ, khỏi ngồi chờ:** app tự ghép 2 bài không chung nhóm cơ thành cặp A1/A2, ví dụ đẩy ngực + kéo xô, đẩy vai + squat, RDL + bụng. Bài kép tính cả cơ phụ (bench có vai và tay sau, chèo lưng có tay trước), và không ghép hai bài cùng cần tạ đòn. Làm 1 set A1, nghỉ ngắn (khoảng 20–30 giây), sang A2, rồi quay lại A1. Mỗi nhóm cơ vẫn được nghỉ khoảng 80% thời gian bình thường, nên buổi tập ngắn hơn. Đồng hồ nghỉ báo bài kế tiếp, ô set cần làm tiếp có viền xanh. Phòng tập đông thì bấm **Tập lần lượt**.
5. **Lịch sử tăng tạ:** tab Lịch sử có thêm mục **Theo bài**: mỗi bài hiện mức tạ mới nhất, tăng bao nhiêu kg so với lần đầu và một đường nhỏ cho thấy xu hướng. Chạm vào bài để xem biểu đồ, lần đầu, hiện tại, nặng nhất, số lần tăng tạ và từng buổi kèm ▲/▼ so với buổi trước. Cũng xem được khi chạm ảnh bài trong lúc tập.
6. **Xong buổi:** lưu vào Lịch sử. Lần sau app gợi ý nhóm lâu nhất chưa tập và ưu tiên đúng những bài bạn đã chọn lần trước.

## Dữ liệu

Mọi dữ liệu nằm trong trình duyệt của máy đang dùng, không gửi lên máy chủ nào. Vào **Phòng tập → Tải bản sao lưu** nếu muốn giữ dữ liệu. Khi đổi máy, dùng **Khôi phục** để nạp lại file sao lưu.

## Cấu trúc

| File | Vai trò |
| --- | --- |
| `index.html` | Toàn bộ app (HTML, CSS, JS) |
| `sw.js` | Service worker để chạy offline |
| `manifest.webmanifest` | Thông tin cài đặt lên màn hình chính |
| `icon.svg`, `icon-*.png`, `apple-touch-icon.png` | Biểu tượng app |
| `img/` | Ảnh minh họa bài tập: `<bài>-0.webp` (bắt đầu), `<bài>-1.webp` (kết thúc), `<bài>-t.webp` (ảnh nhỏ) |

Ảnh bài tập lấy từ [Free Exercise DB](https://github.com/yuhonas/free-exercise-db), phát hành public domain (Unlicense).

Khi sửa `index.html` hoặc thêm file, tăng số trong `CACHE` ở `sw.js` (ví dụ `lazygym-v6`) để máy người dùng tải bản mới.
