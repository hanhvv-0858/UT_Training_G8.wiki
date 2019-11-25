# Test PushViewController
Test PushViewController có nghĩa là test hành động xảy ra khi chúng ta bấm vào button, hoặc chạm để chuyển qua màn hình khác . Để hiểu rõ hơn thì chúng ta cùng xem ví dụ:

    func testTappingPushButton_PushesDetailViewControllerOntoStack() {

        let viewController = ViewController()
        let navigationController = NavigationController(rootViewController: viewController)
        UIApplication.sharedApplication().keyWindow?.rootViewController = navigationController
        
        guard let view = viewController.view as? View else { XCTFail(); return }
        view.button.sendActionsForControlEvents(.TouchUpInside)
        
        XCTAssertTrue(navigationController.pushedViewController is DetailViewController)

    }

Giải thích: Function trên đang test xem: Nếu bấm vào button trong view, thì màn hình push lên có đúng là DetailViewController hay không.

# Test Navigation Item

Test NavigationBar
    
    func testSUT_HidesBackBarButton() {
        
        XCTAssertTrue(systemUnderTest.navigationItem.hidesBackButton)
    }
Test Title

    func testSUT_HasTitleView() {
        
        XCTAssertNotNil(systemUnderTest.navigationItem.titleView)
    }

Test NavigationBar ButtonItem

    func testSUT_HasRightBarButtonItem() {
        
        XCTAssertNotNil(self.systemUnderTest.navigationItem.rightBarButtonItem)
    }

Test Target of Navigationbar ButtonItem

    func testSUT_HasRightBarButtonItem_WithTarget_CorrectlyAssigned() {
        let viewController = MyViewController()
        if let rightBarButtonItem = self.systemUnderTest.navigationItem.rightBarButtonItem {
            
            XCTAssertNotNil(rightBarButtonItem.target)
            XCTAssert(rightBarButtonItem.target === viewController)
        }
        else {
            
            XCTAssertTrue(false)
        }
     }

Test ActionMethod of Navigationbar ButtonItem

    func testSUT_HasRightBarButtonItem_WithActionMethod_CorrectlyAssigned() {
        let viewController = MyViewController()
        if let rightBarButtonItem = viewController.navigationItem.rightBarButtonItem {
            
            XCTAssertTrue(rightBarButtonItem.action.description == "handleRightBarButtonTap:")
        }
        else {
            
            XCTAssertTrue(false)
        }
    }

# Test Coordinator

Trong mô hình MVVM, việc push hay present ViewController sẽ không đứng từ ViewController nữa, mà sẽ do một bộ phận khác đảm nhiệm. Ví dụ như Coordinator trong MVVM-C. Để test Coordinator, chúng ta làm như sau:

Ví dụ, ta test SearchCoordinator trong Repo:

Tạo một StubSearchCoordinator:

    import UIKit
    import XCoordinator
    @testable import EGBase_MVVM_C

    class StubSearchCoordinator: SearchCoordinator {
        private var currentRoute: SearchRoute?
    
        override func prepareTransition(for route: SearchRoute) -> NavigationTransition {
            currentRoute = route
            return super.prepareTransition(for: route)
        }
    
        func getCurrentRoute() -> SearchRoute? {
            return currentRoute
        }
    }

### giải thích:

 Stub này có thêm một hàm là getCurrentUser(), chúng ta sẽ gọi đến khi viết function test.

 Function prepareTransition() override lại từ lớp cha.

Tại class SearchViewModelTest, chúng ta cài đặt như sau:

    class SearchRepoViewModelTest: XCTestCase {
        var window: UIWindow!
        var coordinator: StubSearchCoordinator!
        var mockupSearchRepoViewController: MockupSearchRepoViewController!
        var sut: SearchRepoViewModel!
    
        override func setUp() {
            window = UIWindow()
            coordinator = StubSearchCoordinator.init()
            coordinator.setRoot(for: window)
            sut = SearchRepoViewModel(router: coordinator.anyRouter)
        }

Và cuối cùng là function Test:

    func test_GoToRepoInfo() {
            // Arrange // Given
            let dummyData = try? loadStub(name: "Repos_10_items", extensionType: .json)
            sut.repos.value = RepoList.fromDatas(jsonObject: dummyData)!
            let index = IndexPath(row: 9, section: 0)
            let lastRepo = sut.repos.value.last!
        
            // Act // When
            sut.gotoRepoInfo(index: index)
        
            // Assert // Then
            XCTAssertEqual(coordinator.getCurrentRoute(), .repoInfo(lastRepo))
    }

### Giải thích:

// Arrange // Given: Quá trình nhận data, ở đây chúng ta sẽ dummy data từ file local

loadStub():

    extension XCTestCase {
    
        func loadStub(name: String, extensionType: ExtensionType) throws -> Data {
            let bundle = Bundle(for: classForCoder)
            let url = bundle.url(forResource: name, withExtension: extensionType.rawValue)
            let data = try Data(contentsOf: url!)
            return data
        }
    
    }

// Act // When: Mô tả hành động đi đến màn RepoInfo

 // Assert // Then: Kết quả mong đợi, ở đây muốn hàm chạy success thì giá trị trả về của hàm coordinator.getCurrentRoute() phải bằng repoInfo.

# Test Navigator

Tương tự như Coordinator, Navigator cũng là một biến thể để quản lý việc điều hướng app (tìm hiểu thêm tại [đây](https://github.com/tuan188/MGCleanArchitecture)). Trong mô hình này, việc test push Controller sẽ trở thành một phần trong testViewModel. Khi đó chúng ta sử dụng Mock để test navigator:

    @testable import MyProject

    final class NavigatorMock: NavigatorType {
    
       // MARK: - toDetail
    
       var toDetailCalled = false
    
       func toDetail() {
           toDetailCalled = true
       }
    }

Nói thêm về NavigatorMock: Chúng ta chỉ cần tạo thêm một biến toDetailCalled = false rồi set nó về true khi hàm này được gọi.

Khi đó, test class sẽ được setup như sau:


    class ViewModelTest: XCTestCase {
    
       private var viewModel: ViewModel!
       private var input: ViewModel.Input!
       private var output: ViewModel.Output!
       private var useCase: MyUseCaseMock!
       private var navigator: MyNavigatorMock!
       private let selectionTrigger = PublishSubject<IndexPath>()
    
       private var disposeBag: DisposeBag!
    
       private let loadTrigger = PublishSubject<Void>()
    
       override func setUp() {
           super.setUp()
           useCase = MyUseCaseMock()
           viewModel = ViewModel(useCase: useCase, navigator: navigator)
           disposeBag = DisposeBag()
        
           input = ViewModel.Input(loadTrigger: loadTrigger.asDriverOnErrorJustComplete(),
                                   selection: selectionTrigger.asDriverOnErrorJustComplete())
        
           output = viewModel.transform(input)
           output.data.drive().disposed(by: disposeBag)
           output.selected.drive().disposed(by: disposeBag)
       }
    }

Và cuối cùng là hàm test:

    func test_selected_toDetail() {
        loadTrigger.onNext(())
        selectionTrigger.onNext(IndexPath(row: 0, section: 0))
        // assert
        XCTAssert(navigator.toDetailCalled)
     }


