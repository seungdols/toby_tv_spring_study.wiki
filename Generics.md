# Chapter: Generics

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
//        List<Number> numberList = integerList; //compile error.

        ArrayList<Integer> arrayList = new ArrayList<>();
//        Quiz2)
//        List<Integer> integers = arrayList; // Ok.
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

위 코드 상에서 중요한 점은 `List<Object>`로 선언한 메소드 경우 `List<Integer> list = Arrays.asList`로 생성한 변수를 넣어주면 에러가 발생하게 된다. 이유는 `List<Integer>`는 `List<Object>`의 `subtype`이 아니다.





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



```java
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1,2,3,4,5,6,7);
//        System.out.println(isEmpty(list));

        System.out.println(frequency(list, 3));
    }

    //generics
//    static <T> long frequency(List<T> list,  T elem) {
//        return list.stream().filter(s -> s.equals(elem)).count();
//    }

    //wildcards
    static long frequency(List<?> list,  Object elem) {
        return list.stream().filter(s -> s.equals(elem)).count();
    }

    //generics
//    private static <T> boolean isEmpty(List<T> list) {
//        return list.size() == 0;
//    }

    //wildcards
//    private static boolean isEmpty(List<?> list) {
//        return list.size() == 0;
//    }
```

`Java` 사상에서는 위의 예시에 있어서는 `Wildcards`로 작성하는 것이 더 맞다고 한다. `generics`로 작성하면 설계가 노출 될 수 있다. 

```java
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList();
        System.out.println(max(list));
    }

//    static <T extends Comparable<T>> T max(List<T> list) {
//        return list.stream().reduce((a, b) -> a.compareTo(b) > 0 ? a : b).get();
//    }

    //wildcards
    static <T extends Comparable<? super T>> T max(List<? extends T> list) {
        return list.stream().reduce((a, b) -> a.compareTo(b) > 0 ? a : b).get();
    }
```

`method` 내부에서 사용 되는 경우는 상위 경계, 외부에서 사용 되는 경우는 하위 경계로 선언을 해준다. 

