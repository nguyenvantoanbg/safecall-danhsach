# Danh sách số rác chung của SafeCall

App SafeCall tải tệp `danhsach.json` trong kho này mỗi ngày và chặn các số có trong đó.

## Cách ghi một số

```json
{ "v": "0588777666", "t": "exact", "cat": "Giả danh công an", "name": "Giả công an quận" }
```

- `v`: số điện thoại, hoặc đầu số, hoặc mẫu có `*` và `?`
- `t`: `exact` (đúng số), `prefix` (bắt đầu bằng, ít nhất 5 chữ số), `pattern` (theo mẫu, ít nhất 6 chữ số cố định)
- `cat`: một trong các loại: Giả danh công an, Giả danh ngân hàng, Giả điện lực, nhà mạng, Lừa việc làm, đầu tư, Lừa đảo khác, Bảo hiểm, Bất động sản, Vay tiền, Quảng cáo, Chứng khoán, Đòi nợ, Khác
- `name`: tên hiện khi số đó gọi đến (tối đa 40 ký tự)

## App tự bảo vệ

- Bỏ qua số khẩn cấp 111 đến 115, đầu số quá ngắn, mục sai định dạng.
- Nếu hơn một nửa số trong tệp bị sai, app không dùng tệp mới và giữ danh sách cũ.
- Không bao giờ chặn người trong danh bạ hoặc số trong danh sách cho phép của máy.

## Lưu ý

Kho này để công khai thì app mới tải được, nên ai cũng xem được các số trong đây. Chỉ ghi số chắc chắn là rác hoặc lừa đảo, vì ghi nhầm số của người khác có thể gây phiền cho họ.
