# nottica-kho-updates

Kênh cập nhật tự động cho ứng dụng Nottica Kho. Chỉ chứa thông tin phiên bản và bản phát hành, không chứa mã nguồn.

Repo chỉ chứa `version.json` và GitHub Release chứa file zip app (`NotticaKho-Windows.zip`). Không đưa mã nguồn, mật khẩu, API key lên repo.

## Khi phát hành bản mới

1. Tạo Release đúng tag `v<version>`.
2. Đính kèm file zip đúng tên trong `version.json`.
3. Tính SHA-256 của file zip.
4. Cập nhật `version`, `url`, `sha256` và `notes` trong `version.json`.

App chỉ cập nhật khi `version` trong `version.json` mới hơn bản đang chạy và SHA-256 khớp.
