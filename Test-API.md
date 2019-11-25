Có 2 cách tiếp cận để test  networking: 

* Asynchronous testing techniques(Kĩ thuật kiểm tra không đồng bộ): Thực hiện gọi server và waitForExpectations(timeout) method  của XCTest đề chờ 1 vài giây  cho đến khi server phản hồi.

* Mock/Stub based testing techniques: Chúng ta  dựa vào việc tạo mock object or stub object thay thế call Http.

Hạn chế chính của kĩ thuật Asynchronous testing là phục thuộc vào bên server. Khi dựa vào tài nguyên server có thể phát sinh vấn đề như không thể truy cập được server hoặc tốc độ đường truyền mạng kém dẫn đến test case bị fail.Cách test mất nhiều thời gian hơn và dễ khiến nhiều case test bị fail hơn.

Kĩ thuật Mock/Stub không bị các nhược điểm  của kĩ thuật Asynchronous testing. Kĩ thuật này cho phép bạn tạo client-side tương đương với server-side.Hạn chế chính của kĩ thuật này là nó không kết nối tới server thực tế.


Test networking  cần tập trung các vấn đề sau: 
* Request có gọi đến đúng url không?
* Khi request thành công, kết quả json có convert  sang model tương ứng không?
* Khi request thất bại, nó có trả về lỗi tương ứng không?

Để test được các vấn đề trên mình sẽ giới thiệu các bạn kĩ thuật test  Mock/Stub thông qua sử dụng lib Mockingjay. 
Mockingjay là  lib  thư viện cho phép control response của network request. Nghĩa là thay vì nó request đến url A thông qua network để trả về response từ server thì nó trả về response bằng cách sử dụng file B ở phía local.

## 1. Cài đặt Mockingjay.

Các bạn mở podfile và thêm đoạn code sau vào:

```
target 'EGBase-MVVM-C' do

  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!

  # Pods for EGBase-MVVM-C
  target 'EGBase-MVVM-CTests' do

  inherit! :search_paths
  pod 'Mockingjay'
  # Pods for testing
  end

  target 'EGBase-MVVM-CUITests' do

    inherit! :search_paths
  end

end
```

Sau đó run pod install.

## 2. Bước chuẩn bị
- Các bạn mở project EGBase-MVVM-C.

Mở file EGBase-MVVM-CTests/SupportTest/Repos_10_items.json. File này lưu data json do chúng ta tự fake. Cấu trúc json sẽ giống với data từ API : https://api.github.com/search/repositories?page=0&per_page=10&q=awesome%20ios.

**Note:**: https://api.github.com/search/repositories?page=0&per_page=10&q=awesome%20ios
là API tìm kiếm tài khoản github với các parameter : 
* **per_page**: số lượng item
* **page**: thứ tự trang lấy dữ liệu 
* **q**: từ khoá tìm kiếm

Mở file EGBase-MVVM-CTests/SupportTest/XCTestCase+Ext.swift. File này chứa func loadSub(name, extensionType). Func này có ý nghĩa covert file json  EGBase-MVVM-CTests/SupportTest/Repos_10_items.json thành kiểu **Data**.

## 3. Cách sử dụng lib Mockingjay.
Trong project EGBase-MVVM-C, các bạn mở file EGBase-MVVM-CTests/RepoServiceTest/RepoServiceTest.swift các bạn thêm đoạn khai báo biến validateUrl như sau: 

```class RepoServiceTest: XCTestCase {```
    let validateUrl =
    "https://api.github.com/search/repositories?page=0&per_page=10&q=awesome%20ios"
```}```

### 3.1 Request một Url và Response trả về là một json từ local.
Thêm đoạn code sau vào class RepoServiceTest :

```func test_SearchRepo_getDataSuccess() {```
//         Arrange
        
        var searchResponse: SearchRepoResponse?
        let expectation = self.expectation(description: "get Data Success")
        
        let dummyData = try! loadStub(name: "Repos_10_items", extensionType: .json) // (1)
        
        stub(uri(validateUrl), jsonData(dummyData)) // (2)
        
        // Act
        
        // class RepoService dùng searchRepo gọi API https://api.github.com/search/repositories.  (3)
        let _ = RepoService.searchRepo(keyword: "awesome ios", itemPerPage: 10, page: 0) { (response) in
            
            searchResponse = response //  (4)
            expectation.fulfill()
        }
        self.waitForExpectations(timeout: 5.0, handler: nil)
        
        // Assert. (5)
        XCTAssertNotNil(searchResponse?.data?.repos)
        XCTAssertTrue(searchResponse?.data?.repos?.count == 10)
        XCTAssertTrue(searchResponse?.data?.repos?.first?.id == 21700699)
        XCTAssertTrue(searchResponse?.data?.repos?.first?.fullname == "vsouza/awesome-ios")
   ``` }```

**Giải thích:**
Test case trên  test trường hợp data trả về sucesss.
* (1): Thực hiện get data từ file Repos_10_items.json và convert sang kiểu **Data.**
* (2): Mockingjay sử dụng func stub(uri(validateUrl), jsonData(dummyData)) để chặn request tới **validateUrl** và trả về data được get từ file json.
* (3): class RepoService sẽ gọi func searchRepo để request API như bình thường.
* (4): Mockingjay sẽ tạo một response với data được lấy từ file Repos_10_items.json
* (5): So sánh data trả về từ response với data mong muốn.


## 3.2 Request một Url và Response trả về là một Error
**Test case:** test_SearchRepo_returnErrorTimeout

func test_SearchRepo_returnErrorTimeout() {
        //         Arrange
        var apiStatus: APIStatus?
        
        let expectation = self.expectation(description: "Error Timeout")
        
        //         Create Error Time out. (1)
        let error = NSError(domain: "Lỗi Time out", code:  -1001, userInfo: nil)
        
        //         Define Stub  (2)
        stub(everything, failure(error))
       
        
        // Act
        
        // (3)
        let _ = RepoService.searchRepo(keyword: "awesome ios", itemPerPage: 10, page: 0) { (response) in
            
            apiStatus = response.status  // (4)
            expectation.fulfill()
        }
        self.waitForExpectations(timeout: 5.0, handler: nil)
        
        // Assert
    
        XCTAssertEqual(apiStatus?.statusCode, HttpStatusCode.timeOut)  // (5)
    }

**Giải thích:**
* (1) Đầu tiên chúng ta sẽ tạo một instance NSError với mã lỗi -1001( lỗi timeout)
* (2) Mockingjay sử dụng func stub(everything, failure(error)) để chặn mọi request tới server và trả về một error
* (3) class RepoService sẽ gọi func searchRepo để request API như bình thường.
* (4) Mockingjay sẽ tạo một response với mã lỗi chúng ta đã định nghĩa ở (1)
* (5) So sánh statusCode  trả về từ response với statusCode mong muốn.

## 3.3 Định nghĩa response bằng Mockingjay.
**Test case:** test_SearchRepo_returnNoData

`func test_SearchRepo_returnNoData() {`

        //         Arrange
        let expectation = self.expectation(description: "No Reponse Data")
        var repos: [Repo]?
        
        // Define Stub (1)
        stub(everything) { (request) -> (Response) in
            // Create HTTP URL Response
            let response = HTTPURLResponse(url: request.url!, statusCode: 200, httpVersion: nil, headerFields: nil)!
            
            return .success(response, .noContent)
        }
        
        // Act
        let _ = RepoService.searchRepo(keyword: "awesome ios", itemPerPage: 10, page: 0) { (response) in
            
            print("response: \(response)")
            repos = response.data?.repos
            expectation.fulfill()
        }
        self.waitForExpectations(timeout: 5.0, handler: nil)
        // Assert
        XCTAssertEqual(repos, nil)
    }
**Giải thích:** 
Test case trên test trường hợp có data từ server trả về nhưng data trả về là nil. 
(1) Tại func stub() với closure là một request ở tham số thứ 2 và trả về 1 response do chúng ta tự định nghĩa với statusCode = 200 nhưng ko có data trả về.


