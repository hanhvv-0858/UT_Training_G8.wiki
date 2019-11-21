Có 2 cách tiếp cận để test  networking: 
Asynchronous testing techniques(Kĩ thuật kiểm tra 0 đồng bộ): Thực hiện gọi server và waitForExpectations(timeout) method  của XCTest đề chờ 1 vài giây  cho đến khi server phản hồi.
Mock/Stub based testing techniques: Chúng ta  dựa vào việc tạo mock object or stub object thay thế call Http.

Hạn chế chính của kĩ thuật Asynchronous testing là phục thuộc vào bên web.Khi dựa vào tài nguyên web có thể phát sinh vấn đề như không thể truy cập được trang web hoặc tốc độ đường truyền mạng kém dẫn đến test case bị fail.Cách test mất nhiều thời gian hơn và dễ khiến nhiều case test bị fail hơn.
Kĩ thuật Mock/Stub không chịu các nhược điểm  của kĩ thuật Asynchronous testing. Kĩ thuật này cho phép bạn tạo client-side tương đương với server-side.Hạn chế chính của kĩ thuật này là nó không kết nối tới web thực tế.
Test networking  cần tập trung các vấn đề sau: 
* Request có gọi đến đúng url không?
* Khi request thành công, kết quả json có convert  sang model tương ứng không?
* Khi request thất bại, nó có trả về lỗi tương ứng không?

Để test được các vấn đề trên mình sẽ giới thiệu các bạn kĩ thuật test  Mock/Stub thông qua sử dụng lib Mockingjay. 
Mockingjay là  lib  thư viện cho phép control response của network request. Nghĩa là thay vì nó request đến url A thông qua network để trả về response từ server thì nó trả về response bằng cách sử dụng file B ở phía local.

## 1. Cài đặt Mockingjay.
Để hiểu rõ cách dùng Mockingjay như thế nào thì đầu tiên các bạn hãy tải project này xuống tại đây
Các bạn mở podfile và thêm đoạn code sau vào:

`target 'Rainstorm' do`
  `# Comment the next line if you don't want to use dynamic frameworks`
  `use_frameworks!`

  `# Pods for Rainstorm`

  `target 'RainstormTests' do`
    `inherit! :search_paths`
	`pod 'Mockingjay'`
    `# Pods for testing`
  `end`

`end`



