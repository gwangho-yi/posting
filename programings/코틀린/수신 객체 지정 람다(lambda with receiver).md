
특정 타입의 객체를 `this` 로 갖고 실행되는 람다.

달리 말하면, **이름 없는 확장 함수** 라고 할 수 있다.

  

일반 람다 

(String) -> Int // String을 인자로 받고 안에서 it으로 String을 참조, Int를 반환

  

수식 객체 지정 람다

String.() -> Int // String이 수신 객체 -> 안에서 this로 String을 참조, Int를 반환 
String.(Int) -> Int // String이 수신 객체이며 Int를 인자로 하나 받음 -> this로 String 참조, Int 반환

  

  

## 특정 타입의 객체를 this로 갖고 실행

실행 되는 함수 내부에서는 바깥에서 선언된 람다에 객체를 넘겨주고, 바깥에서는 this로 수신 받은 객체를 참조할 수 있다.

  

## 예제

### 일반 람다

fun lambda(action: (StringBuilder) -> Unit): String {
    val sb = StringBuilder()
    action(sb) // sb를 action에 넘김
    return sb.toString()
}

val a = lambda { sb -> 
    sb.append("Hello Kotlin") 
}

  

  

### 수신 객체 지정 람다

fun lambda(action: StringBuilder.() -> Unit): String {
    val sb = StringBuilder()
    sb.action() // sb를 action에 넘김.수신객체 지정
    return sb.toString()
}

val b = lambda {
    this.append("Hello ") // this 참조
    append("Kotlin") // this 생략 가능
}

println(b)

  

`lambda` 함수를 보면 `action`을 실행 할 때, 수신 객체 `sb`를 지정한다. 그리고 바깥에서 실행 될 때는 지정된 `sb`를 `this` 참조 가능하다.

  

## 이름 없는 확장 함수

수신 객체 지정 람다가 이름 없는 확장 함수라고도 불리는 이유를 보자.

  

### 확장 함수

// 1. 확장 함수: 함수 이름이 있음
fun String.shout(): String = this.uppercase() + "!"
"안녕하신가".shout()

  

// 2. 수신 객체 지정 람다: 함수 이름 없이 값으로 다룸
val shout: String.() -> String = { uppercase() + "!" }

"안녕하신가".shout()
shout("하이")

확장 함수와 생긴건 비슷한데, 함수의 이름은 존재하지 않지만 프로퍼티의 값으로 선언 시에 확장 함수와 동일 한 방식으로 사용 가능하다.