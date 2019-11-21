Khi chúng ta viết test, chắc hẳn sẽ có lúc chúng ta gặp vấn đề khi viết test cho những function bất đồng bộ. Nó có thể là từ đợi respone khi request API hay những đoạn code cần phải chạy đa luồng, callback ... . Dưới đây sẽ là một số cách  xử lý đối với trường hợp này.

# Testing Asynchronous Operations with Expectations
Là một phương pháp hỗ trợ từ Apple. Nó giúp chúng ta xử lí một cách tương đối dễ dàng và dễ hiểu. Đầu tiên hãy nhìn vào ví dụ sau:


`func testDownloadWebData() {`
   
    let url = URL(string: "https://apple.com")!

    let dataTask = URLSession.shared.dataTask(with: url) { (data, _, _) in
        
        XCTAssertNotNil(data, "No data was downloaded.")
    }
`}`

Xét ví dụ trên, test sẽ success ngay cả khi XCTAssert chưa được gọi. Hay closure chưa chạy xong, mà hàm test đã chay xong rồi.

Vậy để hàm chạy lần lượt cả closure, chúng ta áp dụng Expectations như sau:

`func testDownloadWebData() {`
    
    // Create an expectation for a background download task.
    let expectation = XCTestExpectation(description: "Download apple.com home page")
    
    // Create a URL for a web page to be downloaded.
    let url = URL(string: "https://apple.com")!
    
    // Create a background task to download the web page.
    let dataTask = URLSession.shared.dataTask(with: url) { (data, _, _) in
        
        // Make sure we downloaded some data.
        XCTAssertNotNil(data, "No data was downloaded.")
        
        // Fulfill the expectation to indicate that the background task has finished successfully.
        expectation.fulfill()
        
    }
    
    // Start the download task.
    dataTask.resume()
    
    // Wait until the expectation is fulfilled, with a timeout of 10 seconds.
    wait(for: [expectation], timeout: 10.0)
`}`

Với dòng code expectation.fulfill(), mainthread sẽ đợi closure hoàn thành trong vòng 10s time out. Khi đó chúng ta đã xử lí được vấn đề bất đồng bộ. Và test chỉ fail với 2 trường hợp sau:

- data ở XCTAssertNotNil(data, "No data was downloaded.") nil
- Sau 10s closure chưa thực hiện xong, có thể do data quá lớn, vấn đề về mạng, ...

# Inverted expectation

Một điều tuyệt vời nữa, là expectation không chỉ dùng để đợi code chạy xong, mà nó còn dùng để xác nhận rằng code sẽ không được chạy hoặc đã bị huỷ bỏ theo ý chúng ta muốn.

Ví dụ như sau: 
Trong màn hình search, người ta phải delay một khoảng thời gian nhất định, để khỏi phải request API  liên tục mỗi khi nhập chữ vào search bar. Vậy thì trong khoảng thời gian đó, trước khi bạn nhập chữ tiếp theo thì cái request API liền trước đó phải được huỷ bỏ.

Chúng ta set thuộc tính isInverted của Expectation thành true. Test sẽ fail nếu như expectation fulfill() trong khoảng thời gian mà chúng ta delay.

`class DebouncerTests: XCTestCase {`

    `func testPreviousClosureCancelled() {`

        `let debouncer = Debouncer(delay: 0.25)`

        // Expectation for the closure we'e expecting to be cancelled
        let cancelExpectation = expectation(description: "Cancel")
        cancelExpectation.isInverted = true

        // Expectation for the closure we're expecting to be completed
        let completedExpectation = expectation(description: "Completed")

        debouncer.schedule {
            cancelExpectation.fulfill()
        }

        // When we schedule a new closure, the previous one should be cancelled
        debouncer.schedule {
            completedExpectation.fulfill()
        }

        // We add an extra 0.05 seconds to reduce the risk for flakiness
        waitForExpectations(timeout: 0.3, handler: nil)
    }
`}`

Theo như những gì ở trên, test sẽ fail nếu như cả 2 expectation không được excute. 

# Sử dụng DispatchQueue

Tuy hữu ích trong nhiều trường hợp, nhưng đôi khi trong code của chúng ta không có closure hay callback để áp dụng expectation.

Trong trường hợp đó, chúng ta sẽ dùng DispatchQueue, truyền vào từ bên ngoài và sử dụng sync {} để đồng bộ quá trình code thực hiện:

class FileLoaderTests: XCTestCase {

    func testPreloadingFiles() {

        let loader = FileLoader()
        let queue = DispatchQueue(label: "FileLoaderTests")

        loader.preloadFiles(named: ["One", "Two", "Three"], on: queue)

        // Issue an empty closure on the queue and wait for it to be executed
        queue.sync {}

        let preloadedFileNames = loader.preloadedFiles.map { $0.name }
        XCTAssertEqual(preloadedFileNames, ["One", "Two", "Three"])
    }
}

XCTAssert sẽ được thực hiện chỉ sau khi đã updload file xong.

# Sử dụng Mock

Mock trong Unit test giúp chúng ta có thể loại bỏ các đoạn code bất đồng bộ trước, sau đó sẽ test như bình thường.

Ví dụ như trường hợp call API và đợi respone, chúng ta có thể hard code, truyền vào dữ liệu fake để test một cách dễ dàng

Hãy xem lại bài hướng dẫn về Mock để hiểu một cách chi tiết nhất.