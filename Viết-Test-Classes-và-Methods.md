
# Tạo test class
Để tạo test class, ngay từ khi khởi tạo project, chúng ta nhấn chọn 2 trường tại màn hình khởi tạo

## File/New/Project...

![](https://cdn1.imggmi.com/uploads/2019/11/12/de42ceb4fac66357e1a31b0d2243edfd-full.png)

Sau khi khởi tạo project, chúng ta sẽ có 2 thư mục tương ứng với Test và UITest

https://cdn1.imggmi.com/uploads/2019/11/12/29e889ec91b4a76726e14f79ae147871-full.png

Tuy nhiên, với cách sẵn có này mà Apple đưa ra, chúng ta sẽ chỉ có 2 class mặc định sẵn chứ không phải toàn bộ file test mà chúng ta sẽ cần.

Vì vậy, chúng ta sẽ tạo thêm mới bằng cách chọn
File/New/File...
Ở màn hình chọn template, chọn tab iOS, chúng ta sẽ thấy 2 item test là UI TestCase và UnitTestCase. 

https://cdn1.imggmi.com/uploads/2019/11/12/93589d320bd5731809c25e50cfeffc9c-full.png

Sau khi chọn, bấm next và đặt tên cho class

https://cdn1.imggmi.com/uploads/2019/11/12/7e0f18838eef1ecf1424fcf96772a8f2-full.png

Bấm chọn target cho class này

https://cdn1.imggmi.com/uploads/2019/11/12/23dd08f5e42d217a5d34bec0088d505a-full.png

Sau đó, bấm create để hoàn tất. Lưu ý, tuỳ vào mục đích muốn testUI hay test những phần khác mà chúng ta sẽ chọn template cho đúng.

==> Nếu trong quá trình tạo project, chúng ta không nhấn chọn tạo kèm 2 target Test thì chúng ta phải tạo Target Test trước khi tạo class.

Tại Navigator, tab thứ 6, hình kim cương, nhìn xuống góc trái bên dưới sẽ có dấu cộng. Bấm vào để tạo mới target Test

https://cdn1.imggmi.com/uploads/2019/11/12/090d9b829be65b9fdd6fa27282b0d8ac-full.png

## Cấu trúc một class Test

Một class test có cấu trúc như sau:

https://cdn1.imggmi.com/uploads/2019/11/13/3cb24e534370877c54f93652a4445aa1-full.png

Class mà chúng ta viết sẽ là subclass của XCTestCase. 
Chúng ta override lại 2 hàm:

### func setUp()

Trong function này chúng ta sẽ khởi tạo những object, biến mà chúng ta sẽ sử dụng để test. Nó sẽ chạy trước khi các function test được chạy.

### func tearDown()

Function này sẽ chạy khi mỗi hàm test được chạy xong. Và trước khi chạy hàm tiếp theo, Các biến và các object sẽ set về nil để đảm bảo như trạng thái ban đầu.