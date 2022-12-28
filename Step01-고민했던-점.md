## 고민했던 점
### 1. Naming
* readInput에서의 input이나, startGame에서의 selectedUserNumber 등을 어떤 이름으로 정할지 고민 했던 것 같습니다.
* 위 외에도 전체적으로 가독성이 좋은 이름이 무엇인지 고민했던 것 같습니다.
<br/>

### 2. Loop 방법
* 잘못된 입력을 받았을 경우, 최초 실행 상태로 복귀하는 기능 구현을 어떤 방법으로 해야할 지 많이 고민했던 것 같습니다.

> 💭 방법
>  1. ```while문```을 통한 반복
>  2. 재귀함수를 통한 반복

짝프로그래밍 토의 후 재귀함수로 복귀 기능을 구현해 봤습니다.
<br/>

### 3. Magic Literal/Number
* decideWinner함수 내에 컴퓨터, 사용자 부분 역시 상수로 치환해서 적어야 될지?
```swift
private func decideWinner(user: Int, computer: Int) -> String {
    if user > computer {
        if user == paper && computer == scissors {
            return "컴퓨터"
        } else {
            return "사용자"
        }
    } else if user < computer {
        if user == scissors && computer == paper {
            return "사용자"
        } else {
            return "컴퓨터"
        }
    }
        
    return "무승부"
}
```
* displayMenu함수의 menuMessage프로퍼티와는 다르게 짧은 문자이기 때문에 상수로 치환하지 않고 사용해도 된다고 생각했습니다.
<br/>

## 조언을 얻고 싶은 부분

**1. 열거형을 언제 사용할지?**
```swift
class RockPaperScissors {
    let end = 0
    let scissors = 1
    let rock = 2
    let paper = 3
    ....//(생략)
}
```
* 위 부분에 있어서 열거형을 사용하면 아래 코드가 길어져 다음과 같이 프로퍼티로 사용하는게 옳다고 생각을 했는데 이런 부분은 열거형을 사용하는게 맞을까요?
<br/>

**2. if문 가독성의 문제**
```swift
private func decideWinner(user: Int, computer: Int) -> String {
    if user > computer {
        if user == paper && computer == scissors {
            return "컴퓨터"
        } else {
            return "사용자"
        }
    } else if user < computer {
        if user == scissors && computer == paper {
            return "사용자"
        } else {
            return "컴퓨터"
        }
    }
```
* 위 함수에서 최대한 간결한 코드를 작성하고 싶어 삼항연산자를 찾아보고 적용해보고 싶었는데 한줄이 너무 길어지고 코드를 이해하기가 쉽지 않았습니다.
* switch - where을 사용한다면 코드는 길어지지만 조금 더 간결해보일것 같다는 생각이 드는데 제레미는 이런 상황에서 어떻게 해결을 하나요??🤔
<br/>

**3. 함수 기능 분리**
* ```startGame```메서드 안에 있는 if - else문을 ```decideWinner```메서드 내부로 옮겨주는게 좋을까요? 아니면 새로운 함수로 분리해야 할까요?
```swift
if winner == "사용자" {
        print("이겼습니다!")
    } else if winner == "컴퓨터" {
        print("졌습니다!")
    } else if winner == "무승부"{
        print("비겼습니다!")
        startGame()
    }
```

decideWinner라는 이름의 메서드인 만큼 승자를 결정해 반환하는게 맞아보입니다.
다만 위 if 문에서 "이겼습니다!", "비겼습니다!", "졌습니다!"를 출력하는 기능은 위치를 바꿔주는 것이 좋다고 생각합니다.
