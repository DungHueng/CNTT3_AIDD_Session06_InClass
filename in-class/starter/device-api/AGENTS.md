# AGENTS.md: device-api

API mượn laptop, máy chiếu, micro của nhóm. Node 22 thuần (`node:http`), không gói npm ngoài, dữ liệu trong tệp JSON.

## Lệnh
- Chạy API: `npm start` (mở http://localhost:3000/devices)
- Chạy test: `npm test`
- Kiểm đầy đủ trước khi báo xong (test rồi kiểm tên): `npm run check`
- Chỉ kiểm tên tệp, route, hàm xử lý: `node scripts/check_names.js`
- Xem tệp đã đổi: `git status --short`
- Xem thay đổi chưa commit: `git diff`

## Cấu trúc thư mục
- `src/server.js`: mở API; bảng `routes` khai báo mọi route (đường dẫn cố định đặt trước đường dẫn có `:code`)
- `src/routes/devices.js`: mọi hàm xử lý route, như `onListDevices`, `onGetDevice`
- `src/lib/text.js`: hàm chung cho mã thiết bị, tên người: `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: `reply`, `replyError`, `readBody`
- `src/store/device_store.js`: đọc, ghi dữ liệu (`readDevices`, `writeDevices`)
- `data/devices.json`: sổ mượn thật của nhóm
- `test/`: tệp `*.test.js`; `test/start_server.js` chép dữ liệu ra thư mục tạm (biến `DEVICE_DATA`) rồi mở API cho test
- `scripts/check_names.js`: luật đặt tên của nhóm, `npm run check` gọi sau test

## Quy ước code
- Tên tệp chữ thường, nối bằng dấu gạch dưới: `device_store.js`, test là `devices.test.js` (không viết `deviceStore.js` hay `device-store.js`)
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang: `/devices/:code/borrow` (không viết hoa giữa chừng)
- Hàm xử lý route tên `on` + việc, như `onListDevices`; viết trong `src/routes/devices.js`, khai báo trong bảng `routes` của `src/server.js`
- Chuẩn hóa mã dùng `normalizeCode`, xếp mã dùng `compareCode`, so tên người dùng `sameName` (đều ở `src/lib/text.js`); gọi hàm có sẵn, không viết hàm mới cùng việc
- Trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`), trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`), ở `src/lib/reply.js`
- Đọc, ghi dữ liệu qua `readDevices`, `writeDevices` của `src/store/device_store.js`

## Không được làm
- Không sửa tay `data/devices.json`, không để code hay lệnh thử ghi vào đó, không gửi POST tới API đang chạy bằng dữ liệu thật (đây là sổ mượn thật; test đã tự chép dữ liệu ra thư mục tạm)
- Không sửa `scripts/check_names.js` cho qua: sai tên thì sửa tên (đó là luật chung của nhóm)
- Không cài thêm gói npm, không `npm install` gói mới (repo chỉ dùng Node thuần)
- Không `git commit`, không `git add` (Nam đọc diff rồi mới commit)
- Không dùng `npm run all`: lệnh đã bỏ, thay bằng `npm run check` (chạy sẽ báo lỗi Missing script)
