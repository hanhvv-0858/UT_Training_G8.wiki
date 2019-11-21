Khi chúng ta viết test, chắc hẳn sẽ có lúc chúng ta gặp vấn đề khi viết test cho những function bất đồng bộ. Nó có thể là từ đợi respone khi request API hay những đoạn code cần phải chạy đa luồng, callback ... . Dưới đây sẽ là một số cách  xử lý đối với trường hợp này.

# Testing Asynchronous Operations with Expectations
Là một phương pháp hỗ trợ từ Apple. Nó giúp chúng ta xử lí một cách tương đối dễ dàng và dễ hiểu. Đầu tiên hãy nhìn vào ví dụ sau:


func testDownloadWebData() {
    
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
}
