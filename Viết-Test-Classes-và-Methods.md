
# Tạo test class
Chúng ta sẽ tạo thêm mới class test bằng cách chọn
File/New/File...
Ở màn hình chọn template, chọn tab iOS, chúng ta sẽ thấy 2 item test là UI TestCase và UnitTestCase. 

![3.1](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/3.3.png)

Sau khi chọn, bấm next và đặt tên cho class

![3.4](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/3.4.png)

Bấm chọn target cho class này

![3.5](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/3.5.png)

Sau đó, bấm create để hoàn tất. Lưu ý, tuỳ vào mục đích muốn testUI hay test những phần khác mà chúng ta sẽ chọn template cho đúng.

==> Nếu trong quá trình tạo project, chúng ta không nhấn chọn tạo kèm 2 target Test thì chúng ta phải tạo Target Test trước khi tạo class.

Tại Navigator, tab thứ 6, hình kim cương, nhìn xuống góc trái bên dưới sẽ có dấu cộng. Bấm vào để tạo mới target Test

![3.6](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/3.6.png)

## Cấu trúc một class Test

Một class test có cấu trúc như sau:

![3.7](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/3.7.png)

Class mà chúng ta viết sẽ là subclass của XCTestCase. 
Chúng ta override lại 2 hàm:

### func setUp()

Trong function này chúng ta sẽ khởi tạo những object, biến mà chúng ta sẽ sử dụng để test. Nó sẽ chạy trước khi các function test được chạy.

### func tearDown()

Function này sẽ chạy khi mỗi hàm test được chạy xong. Và trước khi chạy hàm tiếp theo, Các biến và các object sẽ set về nil để đảm bảo như trạng thái ban đầu.

### func testExample()

Đây là hàm test ví dụ. Sau khi khai báo, viết hàm teardown() thì chúng ta sẽ tiến hàm viết test. Sẽ có nhiều hàm test khác nhau trong 1 class test.

# Viết test Method

Apple không quy định về convention khi viết function test, tuy nhiên để dễ hiểu thì chúng ta nên viết theo dạng

![3.8](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/3.8.png)

tên hàm = test + tên object/hành động muốn test + kết quả mong muốn.

Trong một hàm test sẽ chia ra các phần:
//act:
Hành động
//equal:
Kết quả mong muốn. Cụ thể hàm ở trên, chúng ta dùng XCTAssert để so sánh kết quả đầu ra.

Hoặc chúng ta cũng có thể viết theo các dạng khác, tuỳ biến để hợp lí trong các trường hợp

![3.10](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/3.10.png)

# Lưu ý:
Trước khi viết khởi tạo các đối tượng chúng ta phải import các module vào class test, nếu không xcode sẽ báo lỗi.

![3.9](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/3.9.png)

Hầu hết các mudule có trong app sẽ được thêm khi chúng ta viết @testable import MyiOSApp
Tuy nhiên một số trường hợp cần dùng đến những module nằm ngoài phạm vi app. Khi đó chúng ta chỉ cần import trực tiếp tên của module đó là được.