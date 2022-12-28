## 고민했던 점
### 재귀구조로 인한 예기치 못한 오류
#### 문제점
```swift
func startGame() {
    displayMenu()
        
    let userChoice = readInput()
    let computerChoice = generateRockPaperScissors()
    guard let winner = compare(userChoice, and: computerChoice) else {
        return startGame()
    }
    
    printResult(winner: winner)
    startMookZziPpa(winner: winner)
}

private func printResult(winner: String) {
    switch winner {
    case WinnerResult.user:
        print("이겼습니다!")
    case WinnerResult.computer:
        print("졌습니다!")
    case WinnerResult.noWinner:
        print("비겼습니다!")
        startGame()
    default:
        print("게임종료")
    }
}
```

* 기존 ```startGame```메소드에서 ```startMookZziPpa```함수를 마지막에 출력하는 형태로 묵찌빠게임을 시작했었습니다.
* 여기서 문제가 가위바위보를 비길 경우 다시 ```startGame```이 호출되고 재호출 된 ```startGame```에서 시작된 묵찌빠게임이 끝이 난다면 "무승부의 턴입니다."라는 말과함께 이전 ```startGame```의 ```startMookZziPpa```가 호출되는 문제가 있었습니다.

#### 해결법
```swift
func startGame() {
    displayMenu()
        
    let userChoice = readInput()
    let computerChoice = generateRockPaperScissors()
    guard let winner = compare(userChoice, and: computerChoice) else {
        return startGame()
    }
    
    printResult(winner: winner)
}

private func printResult(winner: String) {
    switch winner {
    case WinnerResult.user:
        print("이겼습니다!")
        startMookZziPpa(winner: winner)
    case WinnerResult.computer:
        print("졌습니다!")
        startMookZziPpa(winner: winner)
    case WinnerResult.noWinner:
        print("비겼습니다!")
        startGame()
    default:
        print("게임종료")
    }
}
```

* 위와 같이 변경하여 ```startGame```에서 비기는 상황이 발생 -> ```startGame``` 재호출 -> 이기거나 지는 상황이 생기면 ```startMookZziPpa```호출 -> 묵찌빠게임 끝 -> 이전 ```startGame```으로 돌아오지만 ```printResult```함수가 ```startGame```의 끝이기 때문에 재귀로 인한 오류를 해결할 수 있었습니다.

<br/>

### 묵찌빠와 가위바위보 열거형의 rawValue가 다른점
* 가위 바위 보는 각각 1, 2, 3의 입력값을 가지지만 묵 찌 빠는 1, 2, 3을 가지고 있기 때문에 기존 열거형인 Menu를 사용하지 못해 따로 MookZziPpa를 만들어 주었습니다.

<br/>

### 묵찌빠 winner 구하기
- 순서도에 turn을 게임이 시작했을 때 설정해두고 사용 방법에 대한 내용이 누락됨
-> 초반 코드 흐름을 잡는데 어려움이 생긴 이유라고 생각합니다.
- 묵찌빠의 승패를 결정하는 메서드에서 turn을 사용해보려고 시도해봤습니다.
- turn에 저장된 String value에 따라서 승자를 구하는 로직 구현에 어려움을 느껴 ```printFinalResult```메서드에서 switch-case를 통해 묵찌빠가 무승부인 경우 turn에 저장된 String을 출력하는 방식으로 해결했습니다. 
```swift
private func printFinalResult(winner: String, turn: String) {
    switch winner {
    case WinnerResult.user:
        startMookZziPpa(winner: winner)
    case WinnerResult.computer:
        startMookZziPpa(winner: winner)
    case WinnerResult.noWinner:
        print("\(turn)의 승리!")
    default:
        print("게임종료")
    }
}
```