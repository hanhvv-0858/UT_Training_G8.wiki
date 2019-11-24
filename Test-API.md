Có 2 cách tiếp cận để test  networking: 

* Asynchronous testing techniques(Kĩ thuật kiểm tra không đồng bộ): Thực hiện gọi server và waitForExpectations(timeout) method  của XCTest đề chờ 1 vài giây  cho đến khi server phản hồi.

* Mock/Stub based testing techniques: Chúng ta  dựa vào việc tạo mock object or stub object thay thế call Http.

Hạn chế chính của kĩ thuật Asynchronous testing là phục thuộc vào bên web.Khi dựa vào tài nguyên web có thể phát sinh vấn đề như không thể truy cập được trang web hoặc tốc độ đường truyền mạng kém dẫn đến test case bị fail.Cách test mất nhiều thời gian hơn và dễ khiến nhiều case test bị fail hơn.

Kĩ thuật Mock/Stub không chịu các nhược điểm  của kĩ thuật Asynchronous testing. Kĩ thuật này cho phép bạn tạo client-side tương đương với server-side.Hạn chế chính của kĩ thuật này là nó không kết nối tới web thực tế.


Test networking  cần tập trung các vấn đề sau: 
* Request có gọi đến đúng url không?
* Khi request thành công, kết quả json có convert  sang model tương ứng không?
* Khi request thất bại, nó có trả về lỗi tương ứng không?

Để test được các vấn đề trên mình sẽ giới thiệu các bạn kĩ thuật test  Mock/Stub thông qua sử dụng lib Mockingjay. 
Mockingjay là  lib  thư viện cho phép control response của network request. Nghĩa là thay vì nó request đến url A thông qua network để trả về response từ server thì nó trả về response bằng cách sử dụng file B ở phía local.

## 1. Cài đặt Mockingjay.

Các bạn mở podfile và thêm đoạn code sau vào:

`target 'EGBase-MVVM-C' do`

 ` # Comment the next line if you don't want to use dynamic frameworks`
  `use_frameworks!`

  `# Pods for EGBase-MVVM-C`
 ` target 'EGBase-MVVM-CTests' do`

    `inherit! :search_paths`
    `pod 'Mockingjay'`
   ` # Pods for testing`
  `end`

  `target 'EGBase-MVVM-CUITests' do`

    `inherit! :search_paths`
  `end`

`end`

Sau đó run pod install.

## 2. Cách sử dụng lib Mockingjay.
### 2.1 Request một Url và Response trả về là một json từ local.
**Test case**: test_SearchRepo_Keyword_isNotNil

`func test_SearchRepo_Keyword_isNotNil() {`
//         Arrange
        `var count: Int?`
        `let expectation = self.expectation(description: "searchRepo(with: keyword) with keyword Not empty")`
        `let validateUrl =`
        `"https://api.github.com/search/repositories?page=0&per_page=10&q=awesome%20ios"`
        `let dummyData = try! loadStub(name: "Repos_10_items", extensionType: .json)`
        `stub(uri(validateUrl), jsonData(dummyData))`
        // Act
        `let _ = RepoService.searchRepo(keyword: "awesome ios", itemPerPage: 10, page: 0) { (response) in`
            `count = response.data?.repos?.count`
            `print("data Count: \(count)")`
           ` expectation.fulfill()`
        `}`
        `self.waitForExpectations(timeout: 5.0, handler: nil)`
        // Assert
        `XCTAssertEqual(count, 10)`
    }

**Giải thích:**

Với test case trên chúng ta đang fake data trả về bằng cách sử dụng đoạn code : stub(uri(validateUrl), jsonData(dummyData)).

Func stub() function.Nó bao gồm 2 tham số:

* Tham số đầu là 1 matcher. (Một matcher định nghĩa một request có thể mock).Value thường url cụ thể như trên hoặc là **everything** để mock mọi request mà ứng dụng thực hiện.
* Tham số thứ 2 là một builder. (Data lấy từ json).Một builder sẽ xây dựng các câu trả lời cho các yêu cầu phù hợp. Các bạn hiểu câu trên như thế này: Nếu một request API thiếu parameter thì sẽ trả về mã lỗi được server quy định , Nếu request đầy đủ parameter thì sẽ get được data thành công.


2.2 Request một Url và Response trả về là một Error
**Test case:** test_SearchRepo_returnErrorTimeout

`func test_SearchRepo_returnErrorTimeout() {`
        //         Arrange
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

## 2. Tách các test suite

Mở file RootViewModelTests.swift và tại method seup(). Nếu chúng ta tiếp tục dùng 1 instance của class MockNetworkService thì việc dùng Mockingjay không có mấy tác dụng. Chúng ta khởi tạo NetworkManager với 1 instance RootViewModel class truyền vào.Các bạn sửa lại đoạn code như sau:

`override func setUp() {`

`super.setUp()`
`// Initialize Mock Network Service`
`networkService = MockNetworkService()`

`// Configure Mock Network Service`
`networkService.data = loadStub(name: "darksky", extension: "json")`

`// Initialize Mock Location Service`
`locationService = MockLocationService()`

`// Initialize Root View Model`
`viewModel = RootViewModel(networkService: NetworkManager(), locationService: locationService)`
`}`


Chúng ta run lại class RootViewModelTests.swift sẽ thấy một số case unit test bị fail. Bây giờ hãy tìm hiểu  cách mà Mockingjay  làm việc để các test case đều pass nhé .

![](https://images.viblo.asia/59025fc4-249e-4a90-ae34-906f8c2f810b.png)

## 3. Mocking Network Requests
Mockingjay có nhiều tính năng và có nhiều tuỳ chọn để mock network request.

**Test case 1:** **testRefresh_Success** bị fail do app fetch data với location latitude: 0.0 và longitude: 0.0.
Mockingjay làm cho việc mock request Dark Sky Api rất dễ dàng. Chúng ta sẽ thêm import Mockingjay vào trong file RootViewModelTests. Trong Test case: testRefresh_Success, chúng ta thực hiện get data từ file json.

`
func testRefresh_Success() {
        // Load Stub
        let data = loadStub(name: "darksky", extension: "json")
`

Sau đó chúng ta gọi  function **stub(_ matcher: @escaping Matcher, _ builder: @escaping Builder)** .Nó bao gồm 2 tham số:
* Tham số đầu là 1 matcher. (Một matcher định nghĩa một request có thể mock).Value thường là **everything** để mock mọi request mà ứng dụng thực hiện.
* Tham số thứ 2 là một builder. (Data lấy từ json).Một builder sẽ xây dựng các câu trả lời cho các yêu cầu phù hợp. Các bạn hiểu câu trên như thế này: Nếu một request API thiếu parameter thì sẽ trả về mã lỗi được server quy định , Nếu request đầy đủ parameter thì sẽ get được data thành công.


`func testRefresh_Success() {
        // Load Stub
        let data = loadStub(name: "darksky", extension: "json")`

Mockingjay sẽ chặn mọi yêu cầu mà ứng dụng sử dụng URLSession để thực hiện request lên server. Các Response trả về được stub bằng data lấy từ file json ở local. Nếu Pass thì request Dark Sky API đã được mock bằng Mockingjay.

**Test case 2**: **testRefresh_FailedToFetchWeatherData_RequestFailed** bị fail. Với input đầu vào Request failed, output ko get được data. Mockingjay có thể fake response một cách thật đơn giản. Đầu tiên chúng ta sẽ tạo một instance NSError và đĩnh nghĩa response trả về bị fail.

`func testRefresh_FailedToFetchWeatherData_RequestFailed() {`
`//         Create Error`
        `let error = NSError(domain: "com.cocoacasts.network", code: 1, userInfo: nil)`
        
`//         Define Stub`
        `stub(everything, failure(error))`

Các bạn thử chạy lại test case trên : ok test case -> pass

Tương tự,  **test case 3**: testRefresh_FailedToFetchWeatherData_InvalidResponse: Với Input đầu vào là data response không hợp lệ, output là ko get đươc data.

`func testRefresh_FailedToFetchWeatherData_InvalidResponse() {`

        // Load Stub
        let body = ["some":"data"]  //data response không hợp lệ

        // Define Stub
        
        stub(everything, json(body))     //truyền data response không hợp lệ vào func stub
 
        // Define Expectation
        let expectation = XCTestExpectation(description: "Fetch Weather Data")
`}`

Thực hiện run lại test case -> test case pass

Với **Test case 4**: testRefresh_FailedToFetchWeatherData_NoErrorNoResponse: Input đầu vào trả về response success nhưng không có bất kỳ dữ liệu nào:


`func testRefresh_FailedToFetchWeatherData_NoErrorNoResponse() {`

         // Define Stub
        stub(everything) { (request) -> (Response) in
            // Create HTTP URL Response
            let response = HTTPURLResponse(url: request.url!, statusCode: 200, httpVersion: nil, headerFields: nil)! // với response trả về succes có  status code 200

            return .success(response, .noContent) // không trả về bất kỳ dữ liệu nào

       }

Tại func stub() với closure là một request ở tham số thứ 2 và trả về 1 response với statusCode = 200 nhưng ko có data trả về. Thực hiện run lại test case -> test case pass







