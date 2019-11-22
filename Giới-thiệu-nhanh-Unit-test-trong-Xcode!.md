# Giới thiệu
> Trong quá trình phát triển dự án, để đảm bảo chất lượng của sản phẩm. Việc thực hiện unit test sẽ giúp quá trình phát triển tránh gặp phải những vấn đề không mong muốn và đảm bảo chất lượng soure code. Những team CI/CD có thể phát triển việc tự động thực hiện unit test mỗi commit và thực hiện ui test hàng ngày.

Trước khi bắt đầu thực hiện viết unit test, điều quan trọng là phải biết những kiến thức cơ bản! Cần phải thực hiện kiểm tra những gì? Nếu mục đích là mở rộng một project đang có, thì cần phải viết test cho tất cả các phần định thay đổi, có ảnh hưởng v..v

Về cơ bản, việc test nên bao gồm các điều sau:
 - Tập trung kiểm tra: Các class Model, Method và liên kết giữa hai phần đó với tầng controller.
 - Kiểm tra luồng hoạt động UI
 - Kiểm tra các điều kiện (Nên tìm hiểu về _"kĩ thuật xác định test-case"_, có thể tham khảo qua [tại đây](https://viblo.asia/p/how-to-write-test-cases-huong-dan-cach-viet-testcases-eW65GRY9lDO))


***

# Unit Testing với Xcode

## Test Target
### Thêm _test target_ với project mới
![Tạo mới project](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/1.1.png)
Các project, framework mới được tạo trong Xcode 5 trở lên sẽ được cấu hình sẵn với Test Target . Khi bạn bắt đầu với project mới sẽ có _test navigator_, bên trong sẽ có _test bundle_, _test class_ và _test method_ mẫu.

### Thêm _test target_ với project đã có
#### Bước 1
Trong project Xcode, chọn File -> New -> Target
#### Bước 2
Khi cửa sổ chọn template target hiện ra, chọn Filter -> Nhập "unit Testing" -> chọn **iOS Unit Testing Bundle** -> Next
![](https://images.viblo.asia/f60101e7-fb7d-47a1-81e1-8e705b03033a.png)
#### Bước 3
Khi cửa sổ cho các option hiện ra -> Điền thông tin cần thiết theo dự án -> Finish

![](https://images.viblo.asia/7732dc80-28de-49c2-a382-c4ea3d76196b.png)

#### Bước 4

Sau khi thực hiện bước 3. Một thư mục mới sẽ có tên như phần option vừa điền được thêm vào trong struct của project.

![](https://images.viblo.asia/9f89d805-d82d-4855-adb5-edbbe7d9266f.png)

#### Bước 5
Mở file {test}.swift chúng ta sẽ được kết quả như sau
![](https://images.viblo.asia/831dcde3-4b9f-4e42-8a0d-993f9c85ecde.png)

### Một số vấn đề gặp phải


#### No such module
Để khác phục lỗi này cần lưu ý một số điểm sau:
* **Target/Deploy version** của **unit testing** khác với main project. Cần sửa lại cho 2 target/deploy version **giống nhau**.
* Set thuộc tính **"Enable Testability" = Yes** trong **Build Setting** của cả main app target và test target
* Set thuộc tính **"Allow Non-modular Includes in Framework Modulares" = Yes** trong **Build Setting** của cả main app target và test target

#### Fail to import bring header
Vấn đề này xảy ra khi project sử dụng cocoapod.
Để khác phục lỗi này thì cần thêm trong PodFile như sau:
*  `target ‘ProdTests' do inherit! :search_paths # Pods for testing end`
    
    Nếu cách này vẫn chưa được thì thêm vào trong pod của main app, như sau
*     target 'YourProduct' do  # Pods for product target 'YourProductTests' do  inherit! :search_paths # Pods for product testing end end`
    
#### Crash app khi run target unit test
Nếu app bị crash ngay khi mới chạy unit test thì có thể thử uncheck thuộc tính ** "UI Main Thread checker"**
![](https://images.viblo.asia/7ff6b99e-2010-4e3f-bb6a-a07de6a42eb3.png)

## Test Navigator
Test Navigator là một phần của Xcode. Được thiết kế để làm cho việc tạo, quản lý, chạy và xem xét các phần unit test một cách dễ dàng hơn. 
Truy cập bằng cách nhấp vào biểu tượng của trong thanh navigator như hình sau
![Test Navigator](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/1_2.png)
Test navigator được hiển thị ở trên hiển thị danh sách phân cấp của bundle, class và method test trong project.

> Lưu ý: Test targets sẽ tạo ra test bundles được hiển thị trong test navigator.

Nút Run xuất hiện ở bên phải tên test-case khi bạn giữ con trỏ trên bất kỳ mục nào trong danh sách. 

![quick run testcase](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/1_3.png)

Đây là một cách nhanh chóng để chạy tất cả các _test-case_ trong một bundle, tất cả các _test-case_ trong class hoặc bất kỳ _test-case_ riêng lẻ nào. 

![result-run](https://github.com/hanhvv-0858/UT_Training_G8/blob/master/image/1_4.png)

Run _test-case_ sẽ trả về kết quả pass hoặc failure. Khi các _test-case_ đang được thực hiện, các chỉ số này cập nhật để hiển thị lên kết quả. 
Dấu tích màu xanh lá cây cho biết _test-case_ đã pass, dấu x màu đỏ cho biết _test-case_ đó failure.

***
See you!