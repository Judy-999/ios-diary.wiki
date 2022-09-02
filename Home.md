## ⚡️ STEP 1 트러블 슈팅 

### 1. UITextField에 padding 구현
새로운 일기장을 생성하는 화면에서 제목을 `UITextField`로 두고, 본문을 `UITextView`로 구현했습니다. 하지만 `UITextField`와 `UITextView`의 글 시작지점이 차이가 있어 맞춰주고자 했습니다.

처음에 `UITextView`의 `contentInset`을 변경하는 방식을 해봤는데 별다른 변화가 없어 `UITextField` extension하여 padding을 추가하는 `addLeftPadding`메서드를 구현했습니다.
<br>

| **padding을 넣지 않았을 때** |  **padding을 넣은 후** | 
| :--------: | :--------: |  
| <img src="https://i.imgur.com/Sh6UCwN.png" width="400" height="200" />    |<img src="https://i.imgur.com/i6nwlVu.png" width="400" height="200" /> |

<br>

```swift
extension UITextField {
    func addLeftPadding() {
        let paddingView = UIView(frame: CGRect(x: 0, y: 0, width: 5, height: self.frame.height))
        self.leftView = paddingView
        self.leftViewMode = ViewMode.always
      }
}
```
<br>

하지만 리뷰어이신 찰리가 `leftView`는 padding을 넣기 위한 공간이 아니고, 만일 나중에 악세서리를 추가하게 되면 문제가 될 수 있어 다른 방법을 추천해주셨습니다.
<br>

```swift
class TextField: UITextField {
    let padding = UIEdgeInsets(top: 0, left: 5, bottom: 0, right: 0)

    override open func textRect(forBounds bounds: CGRect) -> CGRect {
        return bounds.inset(by: padding)
    }

    override open func placeholderRect(forBounds bounds: CGRect) -> CGRect {
        return bounds.inset(by: padding)
    }

    override open func editingRect(forBounds bounds: CGRect) -> CGRect {
        return bounds.inset(by: padding)
    }
}
```
<br>

`UITextField`을 상속하는 커스텀 텍스트필드를 만들어 padding을 넣는 방식으로 변경했습니다. 

하지만 이후에 텍스트필드 자체가 필요하지 않다고 판단되어 삭제했습니다. 🥲
<br>

### 2. SwiftLint 라이브러리
**SwiftLint** 라이브러리를 활용하여 코드 스타일을 일관성있게 유지했습니다. 
<br>

```swift
excluded:
    - Pods
    - Diary/Application/AppDelegate.swift
    - Diary/Application/SceneDelegate.swift
disabled_rules:
    - trailing_whitespace
    - line_length
```
<br>

`Pods`, `AppDelegate`, `SceneDelegate` 파일은 검사 대상에서 제외하고 **trailing_whitespace**와 **line_length** 규칙만 제외하도록 했습니다.

라이브러리를 CocoaPods로 받았는데 서로 Push-Pull 할 때마다 `pod install` 해야한다는 에러가 발생했습니다.  
<br>

![](https://i.imgur.com/omAPjwj.png)
<br>

각자 `pod install`을 하면 문제는 해결되었지만 매번 해주기 번거로워 살펴보니 팀원간의 CocoaPods 버전이 달라 발생한 문제였습니다.
서로 CocoaPods 버전을 확인하여 더 낮은 팀원의 버전을 업데이트 해서 해결했습니다!
<br>

### 3. 화면전환 방식 
ViewController를 스토리보드에 구현해서 `storyboard?.instantiateViewController` 방식으로 화면을 전환했지만 찰리가 Storyboard를 사용한다면 Segue로 하는 것이 VC간 관계를 표현하기 좋다고 하셔서 팀회의를 한 결과 Segue로 하는것이 VC간의 데이터 전달 및 여러가지 방면에서 유용하다고 판단해 변경하였습니다.
<br><br>
