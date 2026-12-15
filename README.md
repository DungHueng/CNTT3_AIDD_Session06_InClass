# Gói sinh viên Session 06: file quy ước (lab và bài tổng hợp trên lớp)

Gói này có hai phần, mỗi phần là một thư mục độc lập:

| Thư mục | Dùng cho | Đề bài |
|---|---|---|
| `lab/` | Lab 90 phút: giao cùng hai task cho agent trước và sau khi có `AGENTS.md`, so sánh, phản biện một commit của agent; phần Nâng cao: nối máy chủ MCP | `lab-guide.md` |
| `in-class/` | Bài tổng hợp 30 phút cuối buổi: phản biện một phiên agent và viết `AGENTS.md` cho một API khác | `in-class-assignment.md` |

Cách dùng:

- `lab/`: chép nội dung thư mục này vào `D:\aidd-s06` (hoặc thư mục khác, đường ngắn, không dấu cách), rồi làm theo `lab-guide.md`. Chặng 1 dựng hai repo bằng `node starter/setup-repo.js`.
- `in-class/`: chép ra một thư mục riêng (ví dụ `D:\aidd-s06-inclass`), vào `starter`, chạy `node setup-repo.js` để dựng repo `device-api`, rồi làm theo `in-class-assignment.md`. Tự kiểm bằng `python check.py` (ở thư mục chứa `check.py`).

Gói không có tài liệu giảng viên, bài mẫu hay bộ đo ẩn. Cần Node 22, Git, Python 3.10 trở lên (chỉ cho bài trên lớp) và Antigravity IDE.


## Bài nộp trên lớp (`in-class/`)

| Sản phẩm | Vị trí |
|---|---|
| Phần 1: phản biện phiên agent | [`in-class/starter/review.md`](in-class/starter/review.md) |
| Phần 2: file quy ước | [`in-class/starter/device-api/AGENTS.md`](in-class/starter/device-api/AGENTS.md) |
| Repo `device-api` đầy đủ, gồm `.git` (hai commit của Nam, thay đổi của agent chưa commit) | [`in-class/starter/device-api.zip`](in-class/starter/device-api.zip) |

Git không cho commit thư mục `.git` nằm trong repo khác, nên `device-api/` ở đây chỉ có tệp, còn bản có `.git` nằm trong tệp zip. Để chấm bằng `check.py`, sau khi clone hãy giải nén đè lên (PowerShell, ở thư mục gốc repo):

```powershell
Expand-Archive in-class/starter/device-api.zip -DestinationPath in-class/starter -Force
python in-class/check.py
```

`check.py` đọc kết quả `npm test` theo định dạng của Node 22. Với Node mới hơn, chạy `$env:NODE_OPTIONS='--test-reporter=tap'` trước để mục `npm test` được đọc đúng.
