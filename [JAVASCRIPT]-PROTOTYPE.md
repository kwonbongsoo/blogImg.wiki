# Prototype 개념
- 자바스크립트는 Ecma6가 나오기 전에는 Class라는 개념이 없습니다. Ecma6 Class 문법 자체도 프로토타입 기반으로 동작합니다. 자바스크립트는 기존의 원시 객체를 복사(cloning)하여 객체를 생성하는 프로토타입 기반의 언어이다. 프로토타입은 객체를 확장하고 객체 지향적인 프로그래밍을 하도록 도와줍니다. 그리고 프로토타입은 크게 2가지로 분류 됩니다. **Prototype Object**와 **Prototype link**로 구성 되어 있습니다.

# 객체는 함수로 부터 시작
```
 function Person() {};
 var bongsoo = new Person();
```
 ![obj는 일반 객체이며 function으로 정의 된게 아니라 new(생성자 자격이 없음)](https://github.com/kwonbongsoo/blogImg/blob/master/proto/1.png?raw=true)

 이 코드에서 Person()이라는 함수를 통해 bongsoo라는 객체를 생성하였습니다. 이 때 Person 함수는 **생성자(constructor)** 입니다. 생성자는 새로 생성된 객체를 초기화 하는 역할을 합니다. 하지만 두번째 사진에서는 일반 객체로 new를 사용하지만 에러를 내뿜습니다. function으로 new 구문을 사용하지 않아 생성자 기능이 없기 때문입니다. 그리고 코어 자바스크립트에서는 기본 타입에 대한 생성자를 내장 하고 있습니다.

다음 코드로 확인 할 수 있습니다.

```
 var obj = {};
 var obj1 = new Object();
```
> 리터럴: 코드 상에서 데이터를 표현하는 방식


첫번째는 리터럴 방식을 사용하여 객체를 생성 하였고, 두번째는 Object라는 함수(생성자)를 이용하여 객체를 생성하였습니다. 얼핏 보면 다른거 같지만 같은 코드입니다. 자바스크립트 엔진이 해당 리터럴을 Object함수를 통해서 객체를 생성하도록 합니다. 객체는 이렇게 함수로 시작 됩니다.



# 함수 정의 시 발생하는 일

- 자바스크립트에서 **function**이 정의 될때는 2가지 현상이 일어납니다.

1. 해당 함수에 Constructor 생성자 자격 부여<br>

2. 해당 함수의 Prototype Object 생성되고 연결이 됩니다.<br>
  ![](https://github.com/kwonbongsoo/blogImg/blob/master/proto/2.png?raw=true)
  ![함수 생성 시  다이어그램](https://github.com/kwonbongsoo/blogImg/blob/master/proto/3.png?raw=true)

함수를 정의하면 함수만 생성되는게 아니라 그림처럼 Prototype Object도 같이 생성이 됩니다.
그리고 생성된 함수는 prototype이라는 속성을 통해 Prototype Object에 접근 할 수 있습니다. Prototype Object는 일반 객체와 같고 기본적인 속성으로 **proto**와 **constructor**를 가지고 있습니다.
**constructor**는 생성 해준 함수를 참조 하고 있습니다.<br>
**__proto__**는 prototype Link 입니다. 밑에 설명하겠습니다.<br>

# 객체 정의 시 발생하는 일
![](https://github.com/kwonbongsoo/blogImg/blob/master/proto/4.png?raw=true)<br><br>
함수(생성자)를 선언 하고 이 함수를 통해 생성된 jsBook 객체는 **proto**프로퍼티를 가집니다.
여기서 **proto**는 **Prototype Link**이며, 객체를 생성 해준 생성자 함수의 Prototype Object를 참조하고 있습니다. 왜냐면 cover프로퍼티가 존재하는 것을 이유로 들수 있습니다. 아래 그림으로 보시면 이해 하기 쉽습니다.
![](https://github.com/kwonbongsoo/blogImg/blob/master/proto/5.png?raw=true)<br>

# 프로토타입 객체는 다른 객체로 변경이 가능하다.
- 프로토타입 객체는 함수가 생성될 때 같이 생성되며, 함수의 프로토타입 프로퍼티에 연결된다. 이러한 특징을 이용해서 객체 지향의 상속을 구현한다.
여기서 주의 할 점이 있다. 생성자 함수의 프로토타입 객체가 변경되면, 변경된 시점 이후에 생성된 객체들은 변경된 프로토타입 객체로 프로토타입 링크를 연결한다는 점을 기억해야 한다. 이에 반해 생성자 함수의 프로토타입이 변경되기 이전에 생성된 객체들은 기존 프로토타입 객체로의 프로토타입 링크를 그대로 유지한다. 예제는 내 코드로..


# 프로토타입 체인
- 객체의 property를 접근 할 때 해당 property가 존재 하지 않는 다면, prototype link를 이용해 자신을 생성한 함수의 Prototype object에서 해당 property를 접근 하려 합니다. 그래도 존재 하지 않는다면 또 다시 prototype link를 통해 property를 접근 하려 합니다. 최상위 객체가 나올 때 까지 반복 합니다. 찾는다면 값을 리턴 하고, 찾지 못하면 undefined를 리턴합니다. 이렇게 **prototype link (__proto__)**를 통해 상위 객체와 연결된 형태를 **프로토타입 체인**이라고 합니다. 그림과 코드로 보면 쉽습니다.<br><br>
![](https://github.com/kwonbongsoo/blogImg/blob/master/proto/6.png?raw=true)<br>
![](https://github.com/kwonbongsoo/blogImg/blob/master/proto/7.png?raw=true)

# 프로토타입 활용 성능 차이

## 프로토타입을 사용하지 않은 코드와 힙메모리.
```
    function phone (name) { // 생성자
        this.name = name;

        this.parts = [];

        for(var i = 0; i < 10000; i++) {
            this.parts.push('부품'+ i + '번');
        }
    }

    var lg_phone = [];

    for (var i = 0; i < 20; i++) {
        lg_phone[i] = new phone('V50_'+ i);
    }
```

![](https://github.com/kwonbongsoo/blogImg/blob/master/proto/9.PNG)
<br>
힙메모리를 9.2MB를 사용하였습니다. 이젠 공통된 배열 parts를 프로토타입으로 활용하여 구현 해보겠습니다.
<br>

## 프로토타입을 활용한 코드와 힙메모리.

```
    function phone (name) { // 생성자
        this.name = name;
    }

    phone.prototype.parts = [];
    for(var i = 0; i < 10000; i++) {
        phone.prototype.parts.push('부품'+ i + '번');
    }

    var lg_phone = [];

    for (var i = 0; i < 20; i++) {
        lg_phone[i] = new phone('V50_'+ i);
    }
```
![](https://github.com/kwonbongsoo/blogImg/blob/master/proto/10.PNG)
<br>
힙메모리를 약 2MB를 사용하였습니다. 당연한 결과지만 공통된 배열을 prototype 객체를 통하여 참조하여 사용하기 때문에 훨씬 적은 메모리로 생성할 수 있습니다.


# 프로토타입 객체 코드를 같이 그려보자.
- ㄱㄱ
```
function Person () {};
var bong = new Person();

Person.prototype.city = 'Seoul';

var wanzargen = new Person();

Person.prototype = {
   country: 'korea'
};

var seongmin = new Person();

```

위의 코드를 같이 그려보자 나도 머릿속으로만 생각 해놓음.

다음시간에는 실행컨텍스트를 다시 해보려함.
