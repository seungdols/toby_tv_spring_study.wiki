# Chapter: Generics #1

## Raw Type

Generic으로 타입을 구었으나, 받을 때는 타입 정보를 명시 해주지 않는 경우 

```java
List list = new ArrayList<Integer>();
```



## Method Level Type Paramter

```java
<T> void print(T t){}
```



### static method일 경우

```java
static <T> void print(T t){}
```



## Class Level Type Parameter

```java
Class A <T> {}
```



## Bounded Type Parameter 예시

```java
    static <T extends Comparable<T>> long countGreaterThan(T [] arr, T elem) {
        return Arrays.stream(arr).filter(s -> s.compareTo(elem) > 0).count();
    }

    public static void main(String[] args) {
//        Integer[] arr = new Integer[] {1,2,3,4,5,6,7,8,9};
        String [] arr = new String[] {"a", "b", "c", "d","e"};
        System.out.println(countGreaterThan(arr, "c"));
    }
```

여기서 중요한 것은 Java code가 `JVM`에 의해 `Byte code`가 될 경우에는 `Generic Erasure`라고 하는 `Type` 정보를 날려버리는 경우가 발생한다. (C#에서는 이런 일이 발생하지 않는다.)

다만, 위 코드처럼 `Bounded Type Paramter`로 정의 하는 부분은 컴파일 이후에도 타입 정보가 존재한다. 



```java
List<? extends Object> list; 
```

`Object`에 정의 되어 있는 `method`를 가져와서 그것만 쓸때 사용 한다. 

```java
List<?> list;
```

 무엇이 올지 모르지만, `List`에 있는 `method`만 쓸때 사용 한다.



## SubType과 Generic Type 관계

```java
    public static void main(String[] args) {
        Integer integer = 10;
        Number number = integer;

        List<Integer> integerList = new ArrayList<>();
//        Quiz1)
//        List<Number> numberList = integerList;

        ArrayList<Integer> arrayList = new ArrayList<>();
//        Quiz2)
//        List<Integer> integers = arrayList;
    }
```



## Generic과 타입 추론

```java
    static <T> void method(T t,  List<T> list) {

    }


    public static void main(String[] args) {
      Generics.<Integer>method(1, Arrays.asList(1,2,3));

      List<String> str = new ArrayList<>(); //java7
      List<String> c = Collections.emptyList();//arguments가 없어도 알아서 타입을 추론 해줌.
    }
```



## WildCards에 대한 예시

```java
public class Generics {

    static void printList(List<Object> list) {
        list.forEach(s -> System.out.print(s));
    }

    static void printList2(List<?> list) {
        list.forEach(s -> System.out.print(s));
    }


    public static void main(String[] args) {
        printList(Arrays.asList(1,2,3,4,5,6));
        System.out.println();
        printList2(Arrays.asList(1,2,3,4,5,6));

        List<Integer> list = Arrays.asList(1, 2, 3);
        printList2(list);
    }

}
```







```java
public class Generics {

    static class A {}

    static class B extends A{
    }

    public static void main(String[] args) {
        List<B> listB = new ArrayList<B>();
//        List<A> listA = listB;
//        List<? extends A> listA = listB;
//        List<? super B> listA2 = listB;
//        List<? super A> listA = listB;

//        listA.add(new A());
//        listA.add(null);
    }

}
```

