# Ví Cá Nhân: cách tạo file cài đặt (.apk)

Ứng dụng chạy hoàn toàn không cần mạng. Dữ liệu được lưu ngay trong điện thoại.

## Cách 1: Build tự động trên GitHub (không cần cài gì)
1. Tạo tài khoản miễn phí tại github.com, rồi bấm **New repository**. Đặt tên `ViCaNhan` và bấm **Create**.
2. Bấm **uploading an existing file**. Giải nén file zip, kéo **toàn bộ nội dung bên trong** thư mục `ViCaNhan` vào trang, rồi bấm **Commit changes**.
   - Lưu ý: thư mục `.github` bị ẩn trên một số máy. Nếu không thấy, hãy bật "hiện file ẩn", hoặc tạo file bằng tay: bấm **Add file → Create new file**, đặt tên `.github/workflows/build-apk.yml`, rồi dán nội dung file đó vào.
3. Mở tab **Actions** và đợi khoảng 3–5 phút đến khi có dấu ✅.
4. Bấm vào lần chạy đó, kéo xuống mục **Artifacts** và tải **ViCaNhan-apk**. Giải nén ra được file `ViCaNhan.apk`.
5. Gửi file .apk sang điện thoại (qua Zalo, Drive hoặc cáp), mở file ra và bấm **Cài đặt**. Nếu máy hỏi, hãy cho phép "Cài ứng dụng không rõ nguồn gốc".

## Cách 2: Android Studio
Mở thư mục `ViCaNhan` trong Android Studio, rồi chọn **Build → Build APK(s)**.

## Dùng thử không cần cài
Mở file `app/src/main/assets/index.html` bằng trình duyệt trên máy tính để xem trước.

## Sao lưu
Bấm nút **Sao lưu** ở góc trên, rồi **Gửi bản sao lưu** qua Zalo, Gmail hoặc Drive. Khi đổi máy, dán nội dung đó vào ô khôi phục.
