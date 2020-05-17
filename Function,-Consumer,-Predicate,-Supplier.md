[metanit](https://metanit.com/java/tutorial/9.3.php)

Функциональный интерфейс** Predicate<T>** проверяет соблюдение некоторого условия. Если оно соблюдается, то возвращается значение true. В качестве параметра лямбда-выражение принимает объект типа T

`import java.util.function.Predicate;`
 
`public class LambdaApp {`
 
    `public static void main(String[] args) {`
         
        `Predicate<Integer> isPositive = x -> x > 0;`
         
        `System.out.println(isPositive.test(5)); // true`
        `System.out.println(isPositive.test(-7)); // false`
    `}`
`}`

Функциональный интерфейс **Function<T,R>** представляет функцию перехода от объекта типа T к объекту типа R