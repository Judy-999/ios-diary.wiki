## ⚡️ STEP 2 트러블 슈팅 

### 1. 테이블 뷰 셀 삭제 시 에러
```swift
func tableView(_ tableView: UITableView, commit editingStyle: UITableViewCell.EditingStyle, forRowAt indexPath: IndexPath) {
    if editingStyle == .delete {
        CoreDataManager.shared.deleteDiary(id: diaryItems[indexPath.row].id)
        fetchData()
        diaryListTableView.deleteRows(at: [indexPath], with: .fade)
    }
}
```
처음에 테이블 뷰에서 셀을 삭제하는 기능으로 `EditingStyle`가 `delete`일 때 삭제하는 방법으로 구현했습니다.
<br>

```swift
diaryListTableView.deleteRows(at: [indexPath], with: .fade)
fetchData()
```
테이블 뷰에서 셀을 삭제하는 `deleteRows`를 한 후 데이터를 불러오는 `fetchData()`를 실행하니 아래와 같은 에러가 발생했습니다.
<br>

![](https://i.imgur.com/AP5VQbP.png)
<br>

셀을 삭제하고 나서 데이터를 다시 불러오는 것이 왜 문제가 됐는지 알 수 없었습니다. 하지만 에러를 잘 읽어보니 1개의 셀이 삭제되었는데 데이터에서는 삭제가 되지 않아 셀을 설정하는 과정에서 충돌을 일으킨 것이었습니다.

`fetchData()`로 선택한 셀을 삭제한 데이터를 불러온 후 테이블 뷰에서 삭제하는 코드 순서로 진행했더니 해결되었습니다!
<br>


### 2. 셀 스와이프 시 액션 추가
테이블 뷰에서 셀을 삭제하는 방법은 아래 함수에서 `EditingStyle`이 `delete`일 때 삭제하는 기능을 구현하면 자동으로 스와이프 기능이 생겼습니다. 하지만 요구사항에서는 삭제와 함께 공유를 선택할 수 있어야 했는데 해당 방법으로는 스와이프 시 동작할 작업을 추가할 수 없었습니다.

찾아본 결과 `UITableViewDelegate`에서 제공하는 아래 메서드를 통해 스와이프 작업을 추가할 수 있었습니다. 
<br>

- `tableView(_:leadingSwipeActionsConfigurationForRowAt:)`
: 오른쪽으로 스와이프 시 수행할 작업 추가(행의 왼쪽에 나타남)
- `tableView(_:trailingSwipeActionsConfigurationForRowAt:)`
: 왼쪽으로 스와이프 시 수행할 작업 추가(행의 오른쪽에 나타남)
<br>

아래 함수에서 `UIContextualAction`을 생성한 후`UISwipeActionsConfiguration(actions: [deleteAction, shareAction])`를 반환해 스와이프 시 여러 기능이 나올 수 있도록 했습니다.
<br>

```swift
 func tableView(_ tableView: UITableView, trailingSwipeActionsConfigurationForRowAt indexPath: IndexPath) -> UISwipeActionsConfiguration? { ... }
```
<br>

`UIContextualAction`의 `style`을 `normal` 또는 `destructive`로 설정할 수 있었는데 `destructive`로 설정하면 끝까지 스와이프를 하면 가장 끝에 있는 기능이 실행되었습니다. 스와이프 시 두 가지 기능이 있기 때문에 끝까지 스와이프 할 수 없도록 `normal`로 설정했습니다.
<br>

### 3. 내용에 개행 포함 시 셀에 표시하기
일기장의 첫 줄을 제목이 되고 나머지는 내용이 됩니다. 하지만 첫 줄이라는 의미가 정해져있지 않아 저희는 개행을 했을 때 즉 처음으로 `"\n"`가 나오기 전까지를 제목으로 지정했습니다.

하지만 사용자가 제목 다음에 여러 번 개행을 했을 경우 내용 초반에 개행도 함께 저장되어 셀에 일기장 내용(body)이 보이지 않는 문제가 있었습니다. 제목 이후에 한 번만 개행을 하도록 제한을 둘까 했지만 일기 내용에 제한을 두는 것보다 사용자가 몇 번 개행을 했어도 내용이 표시되도록 하는 것이 좋겠다고 생각했습니다.
<br>

```swift
// DiaryListCell.swift
func configure(with data: DiaryItem) {
    let body = data.body
    var nextIndex = body.startIndex
    
    for str in body {
        if str == "\n" {
            nextIndex = body.index(after: nextIndex)
        } else {
            break
        }
    }
    
    self.titleLabel.text = data.title
    self.dateLabel.text = DateManager().formatted(date: Date(timeIntervalSince1970: data.createdAt))
    self.bodyLabel.text = String(data.body[nextIndex..<data.body.endIndex])
}
```
<br>

따라서 셀의 내용을 설정하는 메서드에서 내용인 `body`를 for로 돌면서 개행문자가 아닌 첫 문자가 위치하는 인덱스를 얻어 해당 인덱스 이후부터 body로 표시되도록 하여 해결했습니다!
<br>

### 4. CoreData에 저장된 값 수정하기
이미 생성된 일기장을 저장하면 새로 저장하는 것이 아닌 저장된 내용을 수정해야 합니다. 처음에는 저장하는 값의 `id`(=UUID)가 같으면 덮어씌워질거라 생각하여 구현했으나 새로운 일기가 저장되었습니다.

현재 일기의 `id`를 받아와 `NSFetchRequest<NSFetchRequestResult>`의 `predicate`로 같은 `id`인 일기를 가져오도록 했습니다. 만약 가져온 `predicate`의 last가 `nil`이면 저장된 값이 없다는 것으로 판단되어 `DiaryEntity`를 생성해 저장하였고, `nil`이 아니면 이미 저장된 값이 있으므로 해당 `DiaryEntity`에 `setValue`로 새로운 값으로 변경해 저장하도록 구현했습니다.
<br>

### 5. CoreData Framework 추가 및 적용하기
리뷰어인 찰리가 CoreData와 해당 프로젝트에 의존성을 떼어냄과 함께 CoreData Framework를 만들어 사용해보는 것을 추전해주셔서 적용해봤습니다.
<br>

**FrameWork 추가 해주기**

프레임워크를 프로젝트에 추가하는방법이 드래그 앤 드롭 방식으로 시도했지만 import가 되지 않았습니다. 그래서 +버튼을 눌러 add 방식으로 추가해 주었더니 해결이 되었습니다.

<img src="https://i.imgur.com/GGyR0AI.png" width="500" height="300" /><br>
<img src="https://i.imgur.com/9LAqAiJ.png" width="400" height="400" />

<br>

**Diary 저장소를 찾지 못하는 오류**

프레임워크에서도 프로젝트에서 한 방식과 동일하게 `"Diary"`라는 이름으로 **Data Model**을 찾도록 했습니다.
<br>

```swift
lazy var persistentContainer: NSPersistentContainer = {
        let container = NSPersistentContainer(name: "Diary")
        container.loadPersistentStores(completionHandler: { (storeDescription, error) in
            if let error = error as NSError? {
                fatalError("Unresolved error \(error), \(error.userInfo)")
            }
        })
        return container
    }()
```
<br>

> Diary[15018:562438] [error] error:  Failed to load model named Diary

하지만 프로젝트에 있던 CoreData **Data Model**를 삭제하고 나니 찾을 수 없다는 에러가 발생했습니다. 프레임워크에 분명 `"Diary"`이 있는데 왜 찾을 수 없던 이유는 위의 방식은 프로젝트 내부에 있는 모델을 찾기 때문이었습니다.
<br>

```swift
private let identifier: String = "yagom.net.CoreDataFramework"
private let model: String = "Diary"

private lazy var persistentContainer: NSPersistentContainer = {
    let bundle = Bundle(identifier: identifier)
    guard let modelURL = bundle?.url(forResource: model, withExtension: "momd") else { fatalError("invalid URL") }
    guard let managedObjectModel = NSManagedObjectModel(contentsOf: modelURL) else { fatalError("invalid NSManagedObjectModel") }
    
     let container = NSPersistentContainer(name: model, managedObjectModel: managedObjectModel)
    container.loadPersistentStores(completionHandler: { (_, error) in
        if let error = error as NSError? {
            fatalError("Unresolved error \(error), \(error.userInfo)")
        }
    })
    return container
}()
```
<br>


따라서 프레임워크 프로젝트의 Bundle identifier를 통해 프로젝트가 아닌 프레임워크 내부의 데이터 모델을 찾는 코드로 변경하여 해결했습니다.
<br><br>