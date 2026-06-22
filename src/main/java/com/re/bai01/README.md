# Vận dụng cơ bản: Tạo JWT cơ bản - Hệ thống Đặt vé rạp phim

## Phần 1 - Phân tích logic

JWT không hợp lệ vì khi tạo token và khi xác minh token, chương trình đã sử dụng hai Secret Key khác nhau.

Ở bước tạo JWT, chương trình tạo một Secret Key:

```java
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);