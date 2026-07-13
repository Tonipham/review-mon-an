# review-mon-an

Claude Code skill: dán 1 hoặc nhiều link địa điểm Google Maps (quán ăn, nhà
hàng, quán cà phê...), skill tự tổng hợp review công khai về địa điểm đó
thành một trang Artifact dạng poster dễ đọc, dễ chia sẻ — rating theo từng
nguồn, món nổi bật, điểm cộng/trừ, trích dẫn có nguồn, và nhận định tổng kết.

Xem ví dụ kết quả: `templates/review-poster-template.html` (mở trực tiếp
bằng trình duyệt để xem layout).

## Vì sao không cào (scrape) trực tiếp trang Google Maps

Trang `google.com/maps/place/...` chặn truy cập tự động (trả về "chế độ xem
bị hạn chế", ẩn hết phần đánh giá) — cố lách qua là né tránh cơ chế chống bot
và vi phạm Điều khoản dịch vụ của Google. Skill này lấy dữ liệu qua các kênh
hợp lệ thay vào đó:

- Google Places API chính thức (nếu bạn có API key) — chất lượng tốt nhất.
- Mặc định (không cần key): tìm kiếm web (Google search snippet) + các
  trang review công khai bên thứ ba (Foody.vn, riviu.vn, TripAdvisor,
  MoMo, blog ẩm thực, fanpage Facebook công khai...).

Xem chi tiết đầy đủ trong [`SKILL.md`](./SKILL.md).

## Yêu cầu

- [Claude Code](https://claude.com/claude-code) (CLI, hoặc app/IDE extension
  tương ứng) với các tool `WebSearch` và `WebFetch` đã bật (mặc định có sẵn).
- (Tuỳ chọn) Một Google Places API key nếu muốn dữ liệu chính xác/đầy đủ hơn
  — có free tier hàng tháng của Google Cloud, nhưng cần khai báo thẻ thanh
  toán. Không có key thì skill vẫn chạy được, chỉ là dữ liệu phụ thuộc vào
  những gì được index công khai.

## Cài đặt

Clone repo này về:

```bash
git clone https://github.com/<your-github-username>/review-mon-an.git
```

Sau đó copy **toàn bộ thư mục repo** vào một trong hai nơi:

**Dùng cho mọi project (khuyên dùng):**

```bash
# macOS / Linux
cp -r review-mon-an ~/.claude/skills/review-mon-an

# Windows (PowerShell)
Copy-Item -Recurse review-mon-an "$HOME\.claude\skills\review-mon-an"
```

**Chỉ dùng trong 1 project cụ thể:**

```bash
# macOS / Linux
mkdir -p /path/to/your-project/.claude/skills
cp -r review-mon-an /path/to/your-project/.claude/skills/review-mon-an

# Windows (PowerShell)
New-Item -ItemType Directory -Force "C:\path\to\your-project\.claude\skills" | Out-Null
Copy-Item -Recurse review-mon-an "C:\path\to\your-project\.claude\skills\review-mon-an"
```

Khởi động lại Claude Code (hoặc mở phiên mới) — skill `review-mon-an` sẽ tự
xuất hiện trong danh sách skill khả dụng.

## Cách dùng

Trong Claude Code, dán link Google Maps kèm yêu cầu review, ví dụ:

```
review giúp tôi quán này: https://www.google.com/maps/place/...
```

Có thể dán nhiều link cùng lúc (mỗi link có thể kèm 1 ghi chú ngắn) — skill
sẽ xử lý lần lượt từng địa điểm rồi gộp thành 1 trang Artifact.

## Giới hạn

- Quán càng nhỏ/ít nổi thì càng ít nguồn công khai để tổng hợp — skill sẽ
  ghi rõ "Chưa rõ" cho những trường không tìm được dữ liệu thay vì bịa.
- Không dùng ảnh chụp món ăn/quán thật trong trang kết quả (tránh trình bày
  ảnh AI như ảnh thật) — chỉ dùng icon/minh hoạ.
- Đây là bản tổng hợp từ các nguồn công khai tại thời điểm chạy, không phải
  số liệu real-time từ Google.

## License

[MIT](./LICENSE)
