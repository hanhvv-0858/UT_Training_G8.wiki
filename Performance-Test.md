# Performance Test
Kiểm thử hiệu năng là quá trình test tốc độ app thực hiện 1 hàm hay 1 đoạn code. Hiệu năng càng cao, tốc độ chạy app càng mượt mà. 

Trước khi app được đẩy đến người dùng cuối, nó nên được kiểm thử hiệu năng nhằm nâng cao chất lượng, đạt hiệu năng tốt nhất khi sử dụng.

 Tại WWDC 2014, Apple thông báo rằng Performane Test đã được hỗ trợ trên XCTest. Giúp lập trình viên có thể dễ dàng test hiệu năng code. 

# Performance Test với XCTest

XCTest cung cấp một method là measure() cho phép chúng ta đặt vào bên trong nó bất cứ một đoạn code nào để test hiệu năng của đoạn code đó.

# Áp dụng để test UI

Tạo một class test UI, chúng ta có thể viết hàm để test như sau:

![2.2.1](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/2.2.1.png)

Khi bấm chạy hàm test, những dòng code bên trong block của measure() sẽ chạy lặp lại 10 lần, sau khi chạy xong nó sẽ cho ta kết quả:

![2.2.2](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/2.2.2.png)

Kết quả này cho chúng ta biết thời gian chaỵ những dòng code bên trong block là bao lâu.
Ở lần chạy đầu tiên, dòng chữ "No baseline average for OS Signpost Duration" hiện ra. Đó là do chúng ta chưa set baseline. 
Baseline nôm na là thời gian chúng ta dự kiến, hoặc có thể dựa trên các kết quả chạy nhiều lần để dưa ra. Nhằm so sánh thời gian chạy với các lần kế tiếp. Để set baseline, chúng ta bấm vào nút màu xám:

![2.2.3](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/2.2.3.png)

# Test hiệu năng code

Chúng ta hoàn toàn có thể test hiệu năng của các đoạn code phức tạp (không phải test UI)

![2.2.4](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/2.2.4.png)

# Ưu điểm
Ngoài những lợi ích chung mà test mang lại, performance test còn có thêm các ưu điểm: 
- Giúp lập trình viên có thể test hiệu năng mà không cần sử dụng đến công cụ từ bên thứ 3
- Dễ viết, không cần học thêm ngôn ngữ khác, thực hiện bởi chính lập trình viên

# Nhược điểm

- Chỉ test được code, không dành cho người không phải lập trình viên
- Không thể giả lập được số lượng lớn người dùng để test hiệu năng
- Không thể share kết quả test như các ứng dụng bên thứ 3.

