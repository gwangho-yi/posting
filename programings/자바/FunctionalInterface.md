## 개요

함수형 인터페이스 어노테이션은 자바에 람다가 등장하면서 나왔다.

람다를 자바에 넣기 위한 장치라고 보면된다.

자바 8이전에는 메서드만 따로 넘길 방법이 없어서 메서드를 객체에 담아 넘겨야했다.

```java
// 자바 7까지
list.sort(new Comparator<String>() {
    @Override
    public int compare(
        String a,
        String b
    ) {
        return a.length() - b.length();
    }
});
```

`a.length() - b.length()` 이 식만 필요하면 되는데 넘기는게 너무 많아서 불편하다.

하지만 자바는 기본적으로 타입을 사용한다. 모든 값에 타입이 필요한데 자바 개발진들은 인터페이스를 재활용하는 방법을 선택했다. → 추상 메서드가 하나인 인터페이스라면 람다가 그 메서드를 채우는걸로 본다.

[Brian Goetz, "State of the Lambda"](https://cr.openjdk.org/~briangoetz/lambda/lambda-state-final.html)  

`Comparator<String> f = (a, b) -> a.length() - b.length();`  


An informative annotation type used to indicate that an interface type declaration is intended to be a functional interface as defined by the Java Language Specification. 
유용한 어노테이션인데 사용된다 드러내는것에 인터페이스 타입 정의는 의도된다 함수형 인터페이스가 되기 위해 자바 언어 사양에 정의된 대로

Conceptually, a functional interface has exactly one abstract method.
개념적으로, 함수형 인터페이스는 정확히 하나의 추상 메서드를 가진다.

Since default methods have an implementation, they are not abstract. 
디폴트 메서드들은 구현을 가지기 때문에 이 메서드들은 추상 메서드가 아니다.

if an interface declares an abstract method overriding one of the public methods of java.lang.Object, that also does not count toward the interface's abstract method count since any implementation of the interface will have an implementation from java.lang.Object or elsewhere.

만약 인터페이스가 Object의 메서드들 중 하나를 오버라이딩한 추상 메서드를 선언했다면, 이 추상 메서드는 인터페이스가 가진 추상 메서드 숫자에  포함되지 않는다. 이 인터페이스를 구현한 구현체(클래스)는 자바의 Object의 구현을 가지고 있기 때문이다. 여기서 elsewhere가 나오는데 Object의 equels 같은 메서드를 Overriding으로 구현한 클래스를 가리킨다.

Note that instances of functional interfaces can be created with lambda expressions, method references, or constructor references.
함수형 인터페이스의 인스턴스는 람다 표현식, 메서드 참조 또는 생성자 참조와 같이 생성된다는 점에 유의한다.

  
If a type is annotated with this annotation type, compilers are required to generate an error message unless:
이 어노테이션이 붙은 타입이 있다면, 컴퍼일러는 다음 조건을 만족하지 않는 한 에러메세지를 생성해야한다 :  
 The type is an interface type and not an annotation type, enum, or class.

 타입은 인터페이스 타입이며 어노테이션, 이넘, 클래스는 불가능  
 The annotated type satisfies the requirements of a functional interface.

 어노테이션이 붙은 타입은 함수형 인터페이스를 충족한다.  

However, the compiler will treat any interface meeting the definition of a functional interface as a functional interface regardless of whether or not a FunctionalInterface annotation is present on the interface declaration.
그러나 컴파일러는 함수형 인터페이스 정의를 만족하는 어떤 인터페이스든지  함수형 인터페이스 어노테이션이 붙어있던 없던 함수형 인터페이스로 다룬다

```java
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface FunctionalInterface {}
```



`@FunctionalInterface` 이거 붙인다고 함수형 인터페이스인게 아니라, 추상 메서드가 하나거나 함수형 인터페이스의 조건을 만족하면 그냥 함수형 인터페이스로 인식하는거고, 이 어노테이션 붙인 상태로 함수형 인터페이스의 조건이 아니면 에러 메세지를 띄운다.

  

## Object 클래스를 구현한 것은 카운트 하지 않는 이유

```java
list.sort(new Comparator<String>() {
    @Override
    public int compare(
        String a,
        String b
    ) {
        return a.length() - b.length();
    }
});

@FunctionalInterface
public interface Comparator<T> {
    int compare(T o1, T o2);
    boolean equals(Object obj);
}
```



  

  

