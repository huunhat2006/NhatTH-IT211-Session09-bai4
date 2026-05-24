Phân tích
Môi trường Dev:
Mục tiêu chính:hỗ trợ ltv debug nhanh và dễ đọc log.
Vì vậy log thường in ra Console với mức DEBUG để hiển thị đầy đủ thông tin

Môi trường Prod:
Mục tiêu chính:tối ưu hiệu năng, lưu trữ lâu dài và giám sát hệ thống.
Log cần ghi ra file để phục vụ truy vết lỗi khi hệ thống chạy thực tế.

Production cần cơ chế Rolling File:
Nếu không cắt/nén log tự động, file log sẽ tăng vô hạn và có thể làm đầy ổ cứng server.

Production chỉ nên dùng mức INFO trở lên:
Tránh log DEBUG quá nhiều gây tốn dung lượng và giảm hiệu năng hệ thống.