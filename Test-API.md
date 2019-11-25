Có 2 cách tiếp cận để test  networking: 

* Asynchronous testing techniques(Kĩ thuật kiểm tra không đồng bộ): Thực hiện gọi server và waitForExpectations(timeout) method  của XCTest đề chờ 1 vài giây  cho đến khi server phản hồi.

* Mock/Stub based testing techniques: Chúng ta  dựa vào việc tạo mock object or stub object thay thế call Http.

Hạn chế chính của kĩ thuật Asynchronous testing là phục thuộc vào bên web. Khi dựa vào tài nguyên web có thể phát sinh vấn đề như không thể truy cập được trang web hoặc tốc độ đường truyền mạng kém dẫn đến test case bị fail.Cách test mất nhiều thời gian hơn và dễ khiến nhiều case test bị fail hơn.

Kĩ thuật Mock/Stub không chịu các nhược điểm  của kĩ thuật Asynchronous testing. Kĩ thuật này cho phép bạn tạo client-side tương đương với server-side.Hạn chế chính của kĩ thuật này là nó không kết nối tới server thực tế.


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
### 3.1 Request một Url và Response trả về là một json từ local.
**Test case**: test_SearchRepo_getDataSuccess

```func test_SearchRepo_getDataSuccess() {```
//         Arrange
        
        var searchResponse: SearchRepoResponse?
        let expectation = self.expectation(description: "get Data Success")
        
        let dummyData = try! loadStub(name: "Repos_10_items", extensionType: .json) // 1
        
        stub(uri(validateUrl), jsonData(dummyData)) // 2
        
        // Act
        
        // class RepoService dùng searchRepo gọi API https://api.github.com/search/repositories.  3
        let _ = RepoService.searchRepo(keyword: "awesome ios", itemPerPage: 10, page: 0) { (response) in
            
            searchResponse = response //  4
            expectation.fulfill()
        }
        self.waitForExpectations(timeout: 5.0, handler: nil)
        
        // Assert. 5
        XCTAssertNotNil(searchResponse?.data?.repos)
        XCTAssertTrue(searchResponse?.data?.repos?.count == 10)
        XCTAssertTrue(searchResponse?.data?.repos?.first?.id == 21700699)
        XCTAssertTrue(searchResponse?.data?.repos?.first?.fullname == "vsouza/awesome-ios")
   ``` }```

**Giải thích:**

Với test case trên chúng ta đang fake data trả về bằng cách sử dụng đoạn code : stub(uri(validateUrl), jsonData(dummyData)).

Func stub() function.Nó bao gồm 2 tham số:

* Tham số đầu là 1 matcher. (Một matcher định nghĩa một request có thể mock).Value thường url cụ thể như trên hoặc là **everything** để mock mọi request mà ứng dụng thực hiện.
* Tham số thứ 2 là một builder. (Data lấy từ json).Một builder sẽ xây dựng các câu trả lời cho các yêu cầu phù hợp. Các bạn hiểu câu trên như thế này: Nếu một request API thiếu parameter thì sẽ trả về mã lỗi được server quy định , Nếu request đầy đủ parameter thì sẽ get được data thành công.


## 2.2 Request một Url và Response trả về là một Error
**Test case:** test_SearchRepo_returnErrorTimeout

`func test_SearchRepo_returnErrorTimeout() {`

        `//         Arrange`
        var apiStatus: APIStatus?
        
        let expectation = self.expectation(description: "Error Timeout")

        //         Create Error Time out        
        let error = NSError(domain: "Lỗi Time out", code:  -1001, userInfo: nil)
        //         Define Stub
        stub(everything, failure(error))
       
        // Act
        let _ = RepoService.searchRepo(keyword: "awesome ios", itemPerPage: 10, page: 0) { (response) in
            
            apiStatus = response.status
            expectation.fulfill()
        }
        self.waitForExpectations(timeout: 5.0, handler: nil)
        // Assert
        XCTAssertEqual(apiStatus?.statusCode, HttpStatusCode.timeOut)
   `}`

**Giải thích:**
Test case trên test trường hợp  không có phản hồi từ server và httpresponse trả về lỗi timeout.
Đầu tiên chúng ta sẽ tạo một instance NSError với mã lỗi -1001( lỗi timeout) và định nghĩa response trả về bị fail.
## 2.3 Định nghĩ response bằng Mockingjay.
**Test case:** test_SearchRepo_returnNoData

`func test_SearchRepo_returnNoData() {`

        //         Arrange
        let expectation = self.expectation(description: "No Reponse Data")
        var repos: [Repo]?
        
        // Define Stub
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
Test case trên test trường hợp có data từ server trả về nhưng data trả về là rỗng.
Tại func stub() với closure là một request ở tham số thứ 2 và trả về 1 response do chúng ta tự định nghĩa với statusCode = 200 nhưng ko có data trả về.


