---
name: review-mon-an
description: Use this skill when the user pastes one or more Google Maps place links (google.com/maps/place/..., maps.app.goo.gl/..., or goo.gl/maps/...) — usually a quán ăn / nhà hàng / quán cà phê — and wants a food/place review or summary. Trigger phrases: "review món ăn", "review quán ăn/nhà hàng từ link Google Maps", "tổng hợp đánh giá quán này", or any message pairing a Maps place URL with a request for opinions/rating. Compiles a review from public sources (Google's own listing snippet, Places API if a key is available, and third-party sites like Foody/TripAdvisor/blogs) into a shareable Artifact page — it does NOT scrape Google Maps' web UI directly (that page actively blocks automated/headless access).
---

# Review Món Ăn (từ link Google Maps)

Biến 1+ link địa điểm Google Maps thành một trang review tổng hợp: tên quán,
địa chỉ, rating, món nổi bật, điểm cộng/trừ, trích dẫn từ các nguồn công khai,
và nhận định tổng kết — trình bày dưới dạng Artifact HTML dễ đọc, dễ chia sẻ.

## Vì sao không tự động cào (scrape) trực tiếp trang Google Maps

Trang `google.com/maps/place/...` khi truy cập bằng trình duyệt tự động
(headless/script) sẽ bị Google trả về "chế độ xem bị hạn chế" — ẩn hẳn tab
đánh giá, chỉ còn tên/địa chỉ/số điện thoại. Cố lách qua giới hạn này (giả
mạo user-agent, vá `navigator.webdriver`, v.v.) là hành vi né tránh cơ chế
chống bot của Google và vi phạm Điều khoản dịch vụ của họ — **không làm theo
hướng đó**. Thay vào đó, skill này lấy dữ liệu qua các kênh hợp lệ: chính
trang tìm kiếm/snippet công khai, API chính thức (nếu có key), và các trang
review bên thứ ba.

## Input

Từ tin nhắn của user, lấy ra danh sách:
- **Link Google Maps** (bắt buộc, có thể nhiều link trong 1 lần).
- **Nhãn/ghi chú đi kèm mỗi link** (tuỳ chọn) — ví dụ "Quán ăn Bình Dân" — đây
  là ngữ cảnh do user cung cấp (loại quán, ấn tượng ban đầu...), không phải
  review đã hoàn chỉnh. Giữ nguyên và đưa vào phần "Ghi chú" của địa điểm đó,
  đừng lẫn vào phần trích dẫn nguồn công khai.

Với mỗi link, parse ngay (không cần gọi tool):
- **Tên quán**: đoạn sau `/maps/place/` và trước dấu `/` tiếp theo, decode
  URL-encoding, thay `+` bằng khoảng trắng. Ví dụ
  `.../place/Buffet+%C3%94ng+B%C3%ACnh+D%C3%A2n/...` → "Buffet Ông Bình Dân".
- **Toạ độ** (nếu cần disambiguate): pattern `!3d(?<lat>[\d.\-]+)!4d(?<lng>[\d.\-]+)`.
- Nếu link dạng rút gọn (`maps.app.goo.gl/...`, `goo.gl/maps/...`), dùng
  WebFetch để lấy URL đích sau redirect rồi parse như trên.

**Nếu user chỉ đưa tên quán/khu vực, không có link** (input yếu hơn, dễ trùng
tên): WebSearch để tìm ứng viên khớp nhất, ưu tiên theo thứ tự — khớp chính
xác tên (kể cả hậu tố như "New", "2", tên chi nhánh) > khớp khu vực user nêu
> quán nổi tiếng/nhiều nguồn nhắc hơn. Chọn 1 ứng viên tốt nhất rồi **chạy
tiếp luôn**, không dừng lại hỏi — chỉ cần nêu rõ giả định đã chọn ngay trong
bài (ví dụ chip "Giả định: ... vì ..." như đã làm ở các lần review trước).
Chỉ dùng AskUserQuestion để hỏi lại khi có ≥2 địa điểm thật sự khác nhau mà
không có cách nào chọn ra ứng viên nào hợp lý hơn hẳn — tình huống này nên
hiếm, không phải mặc định.

## Procedure

**Mặc định chạy thẳng một mạch tới khi ra Artifact, không dừng lại hỏi.**
Nếu input là link Google Maps (trường hợp chính, luôn xác định đúng 1 địa
điểm) thì không có gì để hỏi cả — cứ chạy hết bước 1 → cuối. Đừng chủ động
hỏi về Google Places API key; đó là tối ưu tuỳ chọn, chỉ dùng nếu user tự
nhắc tới key trong tin nhắn. Chỉ dừng lại hỏi user (dùng AskUserQuestion)
trong đúng 1 tình huống: input chỉ là **tên quán không kèm link** (xem quy
tắc ở phần Input bên trên) và có ≥2 địa điểm thật sự khác nhau, không có
cách nào chọn ra 1 lựa chọn hợp lý nhất — mọi trường hợp còn lại, tự quyết
định và nói rõ giả định đã chọn ngay trong bài viết thay vì hỏi lại.

1. **Thu thập dữ liệu cho từng địa điểm:**

   **Nếu có Places API key** (đường chính thức, dữ liệu đáng tin nhất):
   - Find Place từ tên + toạ độ:
     `https://maps.googleapis.com/maps/api/place/findplacefromtext/json?input=<tên quán URL-encode>&inputtype=textquery&locationbias=point:<lat>,<lng>&fields=place_id&key=<KEY>`
   - Place Details:
     `https://maps.googleapis.com/maps/api/place/details/json?place_id=<id>&fields=name,rating,user_ratings_total,formatted_address,formatted_phone_number,opening_hours,price_level,reviews,website,editorial_summary&language=vi&key=<KEY>`
   - Gọi qua WebFetch. Trường `reviews` trả tối đa 5 review mới/nổi bật nhất
     kèm text, rating, tên người viết, thời gian tương đối — dùng trực tiếp,
     không cần suy diễn thêm.

   **Nếu không có key** (mặc định — đây là đường chính, dùng ngay không cần
   hỏi user trước):
   - WebFetch thẳng link Maps gốc gần như luôn trả về rỗng (trang là SPA,
     WebFetch không chạy JS) — **bỏ qua bước này**, đừng phí lượt gọi. Chỉ
     dùng tên quán đã parse từ URL + toạ độ (nếu cần) làm điểm khởi đầu.
   - WebSearch tên quán + địa chỉ/khu vực (ví dụ:
     `"Buffet Ông Bình Dân" 179A Nguyễn Hữu Thọ Nhà Bè review đánh giá`). Kết
     quả trả về thường đã có tóm tắt hữu ích (giờ mở cửa, giá, điểm cộng/trừ)
     kèm nguồn — đây là nguồn chính cho hầu hết các trường thông tin.
   - Từ danh sách link trong kết quả, WebFetch thêm 1-2 trang review bên thứ
     ba có nội dung thật (Foody.vn, riviu.vn, TripAdvisor, MoMo, blog ẩm
     thực, fanpage Facebook công khai...) để lấy trích dẫn nguyên văn +
     rating cụ thể của từng nguồn. **Giữ lại URL nguồn** để trích dẫn trong
     bài.
   - Nếu tìm không ra gì đáng kể ngoài tên/địa chỉ, nói rõ điều đó trong bài
     thay vì bịa thêm.

2. **Tuyệt đối không bịa** rating, số lượt đánh giá, trích dẫn, hay món ăn
   "được khen nhiều" nếu không có nguồn thực tế backing nó. Trường nào không
   có dữ liệu thì ghi "Chưa rõ" / bỏ qua, và nói rõ trong phần tổng kết là
   thông tin còn hạn chế (điều này rất dễ xảy ra với quán nhỏ, ít review).

3. **Tổng hợp mỗi địa điểm** thành các mục:
   - Tên, địa chỉ, loại hình, khoảng giá (nếu có nguồn nào nhắc giá).
   - Rating tổng quan + số lượt đánh giá + **nguồn của con số đó** (Places
     API / Google search snippet / trang thứ ba nào).
   - Món ăn được nhắc đến nhiều/khen nhiều (chỉ liệt kê nếu có ≥1 nguồn nhắc
     tên món cụ thể).
   - Điểm cộng / điểm trừ — tổng hợp từ các trích dẫn, không phải ý kiến của
     bạn.
   - 2-4 trích dẫn tiêu biểu, kèm nguồn (tên trang + link).
   - Ghi chú của user (nếu có nhãn kèm link).
   - Nhận định tổng kết ngắn (đáng thử / ổn / cân nhắc...) dựa trên dữ liệu
     thu được — không phải khẳng định tuyệt đối.

4. **Trước khi viết HTML**, load skill `artifact-design` để canh chỉnh mức
   đầu tư thiết kế phù hợp.

5. **Dựng Artifact theo layout poster/infographic** — dùng
   `templates/review-poster-template.html` trong thư mục skill này làm
   khung tham chiếu (không phải chép y nguyên, mà giữ đúng cấu trúc/token
   màu và thay dữ liệu). Cấu trúc gồm:
   - **Hero**: bảng hiệu minh hoạ (icon món ăn liên quan bằng emoji/SVG, dây
     đèn, tên quán viết kiểu bảng hiệu) bên trái + ribbon "Review tổng hợp",
     tên quán, loại hình, địa chỉ, chip "Ghi chú của bạn" bên phải.
   - **Hàng facts** 4 ô icon: giờ mở cửa, giá, điện thoại, bãi đỗ xe (bỏ ô
     nào không có dữ liệu thay vì bịa).
   - **Rating theo từng nguồn**: mỗi nguồn 1 card riêng (điểm gốc + thang
     điểm gốc, KHÔNG quy đổi ngầm các thang khác nhau về chung 1 thang sao
     nếu điều đó gây hiểu nhầm — như Foody dùng thang 10 thì hiển thị dạng
     thước đo riêng, không vẽ thành sao/5). Card nào không rõ số lượt đánh
     giá thì ghi "Chưa rõ số lượt đánh giá", không đoán số.
   - **Điểm cộng/điểm trừ** 2 cột, icon check/x.
   - **Trích dẫn** dạng lưới thẻ, viền trên màu vàng (tích cực) hoặc đỏ
     (tiêu cực), luôn kèm `<cite>` link về nguồn gốc.
   - **Nhận định** 1 khối nổi bật, trung thực về mức độ trái chiều nếu có.
   - **Footer**: disclaimer nguồn + thời điểm tổng hợp, cộng 1 badge nhỏ
     "review-mon-an skill".
   - **KHÔNG dùng ảnh chụp món ăn/quán thật** trừ khi đó là ảnh do chính
     nguồn công khai cung cấp và bạn dẫn được URL ảnh gốc — tuyệt đối không
     tạo/chèn ảnh AI rồi trình bày như ảnh thật của quán, vì sẽ đánh lừa
     người xem. Dùng icon/SVG/emoji minh hoạ thay thế.
   - Palette/type nên đổi theo loại quán (vd. quán cà phê thì màu trầm ấm
     khác buffet hải sản) nhưng giữ nguyên bố cục các khối trên.
   - Nếu nhiều link trong 1 lần, lặp lại toàn bộ khối "hero → verdict" cho
     từng địa điểm, xếp nối tiếp trên cùng 1 trang, không tạo nhiều artifact
     riêng lẻ. Publish qua tool Artifact, favicon chọn theo món/loại quán
     (vd. 🦐 hải sản, 🍜 quán ăn, ☕ cà phê).

6. **Xuất thêm 1 file HTML độc lập để user tự upload lên cloud chia sẻ**
   (Artifact trên claude.ai mặc định ở chế độ private, không phải ai cũng
   muốn qua bước "share" thủ công đó). Sau khi publish Artifact:
   - Dùng Write để lưu **đúng nội dung HTML vừa dựng** (cùng 1 file, không
     phải bản rút gọn) ra ổ đĩa cục bộ. Đặt tên file theo slug không dấu của
     tên quán, ví dụ `om-nuong-trung-son.html`. Nếu đang ở trong 1 project
     (có thư mục làm việc rõ ràng), lưu vào `<project>/reviews/<slug>.html`;
     nếu không, lưu vào thư mục hiện tại của phiên làm việc.
   - File này phải **tự chứa hoàn toàn** (inline hết CSS, không gọi font
     CDN/ảnh ngoài/API nào lúc runtime) — layout trong bước 5 vốn đã đúng
     tiêu chí này (chỉ dùng system font, inline SVG, emoji), nên không cần
     chỉnh gì thêm, chỉ cần đảm bảo không vô tình thêm dependency ngoài khi
     tuỳ biến.
   - Báo cho user đường dẫn file cục bộ, và nhắc rằng file này có thể kéo-thả
     thẳng lên bất kỳ cloud/static host nào để share công khai không bị giới
     hạn quyền riêng tư của Artifact — ví dụ Netlify Drop (netlify.com/drop),
     Cloudflare Pages, GitHub Pages, hoặc Google Drive (bật "Anyone with the
     link" rồi mở bằng chế độ xem trước). Không tự ý upload thay user — chỉ
     chuẩn bị file, việc đưa lên cloud nào là user tự quyết.

## Ghi chú / giới hạn

- Quán càng nhỏ/ít nổi thì càng ít nguồn công khai — đừng cố "làm đầy" bài
  review bằng suy đoán; một bài ngắn nhưng trung thực tốt hơn một bài dài mà
  sai sự thật.
- Places API tính phí theo request sau khi hết free tier của Google Cloud —
  nếu user cung cấp key, nhắc nhẹ điều này một lần, không cần lặp lại mỗi
  lần chạy.
- Với batch nhiều link, có thể mất vài lượt WebSearch/WebFetch mỗi địa điểm
  — cứ xử lý tuần tự từng địa điểm, không dừng lại hỏi xác nhận giữa chừng.
- Cách chắc chắn nhất để skill chạy 1 lệnh ra kết quả luôn, không có câu hỏi
  nào cả: đưa thẳng link Google Maps (thay vì chỉ gõ tên quán) — link luôn
  xác định đúng 1 địa điểm nên không có gì phải hỏi lại.
