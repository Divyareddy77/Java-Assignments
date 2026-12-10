###Advanced Java Concepts



##Remove Duplicates from a List


package day4;

import java.util.LinkedHashSet;
import java.util.Scanner;
import java.util.Set;

public class ListOfNames {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Set<String> set = new LinkedHashSet<>();
        System.out.println("Enter number of names : ");
        int n = sc.nextInt();
        for(int i = 0; i < n; i++){
            String name = sc.next();
            set.add(name);
        }
        System.out.println(set);
    }
}






##Word Frequency Counter


package day4;

import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;

public class Frequency {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Map<String, Integer> map = new HashMap<>();
        System.out.println("Enter a sentence : ");
        String sentence = sc.nextLine();
        String[] words = sentence.split(" ");
        for (int i = 0; i < words.length; i++) {
            int count = map.getOrDefault(words[i], 0);
            map.put(words[i], count + 1);
        }
        map.entrySet().stream().sorted((a, b) -> b.getValue().compareTo(a.getValue()))
                .forEach(entry -> System.out.println(entry.getKey() + " : " + entry.getValue()));
    }
}






##Priority Queue


package day4;

import java.util.PriorityQueue;
import java.util.Scanner;

public class PriorityQueueJobs {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter number of jobs : ");
        int n = sc.nextInt();
        PriorityQueue<Integer> queue = new PriorityQueue<>();
        for(int i = 0; i < n; i++){
            int priority = sc.nextInt();
            queue.add(priority);
        }
        while(!queue.isEmpty()){
            System.out.println(queue.poll());
        }

    }
}






##Filter Employee Records




##Employee.java

package day4;

public class Employee {
    String name;
    String department;
    public Employee(String name, String department){
        this.name = name;
        this.department = department;
    }
}



##EmployeeStream.java



package day4;

import java.util.ArrayList;
import java.util.List;

public class EmployeeStream {
    public static void main(String[] args) {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee("Divya","IT"));
        employees.add(new Employee("Shravya","Finance"));
        employees.add(new Employee("Kavya","Finance"));
        employees.add(new Employee("Navya","IT"));
        employees.add(new Employee("Bhavya","HR"));
        employees.stream().filter(e -> e.department.equals("IT")).map(e -> e.name).forEach(System.out::println);
    }
}







##Group Words by First Character



package day4;

import java.util.*;
import java.util.stream.Collectors;

public class GroupByFirstCharacter {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        List<String> list = new ArrayList<>();
        System.out.println("Enter number of elements : ");
        int n = sc.nextInt();
        for(int i = 0; i < n; i++){
            list.add(sc.next());
        }
        Map<Character, List<String >> map = list.stream().collect(Collectors.groupingBy(word ->word.charAt(0)));
        System.out.println(map);
    }
}







##Find the Highest Score



package day4;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.Scanner;

public class HighestScore {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        List<Integer> list = new ArrayList<>();
        System.out.println("Enter number of scores : ");
        int n = sc.nextInt();
        for(int i = 0; i < n; i++){
            list.add(sc.nextInt());
        }
        Optional<Integer> highestScore = list.stream().max(Integer::compareTo);
        if(highestScore.isPresent()){
            System.out.println("Highest score is "+highestScore.get());
        }
        else {
            System.out.println("No highest scores");
        }
    }
}








##Callable and ExecutorService



package day4;

import java.util.Arrays;
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class CallableTasks {
    public static void main(String[] args) throws Exception{
        ExecutorService executorService = Executors.newFixedThreadPool(3);
        Callable<Integer> task1 = () -> 10 + 20;
        Callable<Integer> task2 = () -> 30 + 40;
        Callable<Integer> task3 = () -> 50 + 60;
        Callable<Integer> task4 = () -> 70 + 80;
        Callable<Integer> task5 = () -> 90 + 100;
        List<Future<Integer>> list = executorService.invokeAll(Arrays.asList(task1,task2,task3,task4,task5));
        for(Future<Integer> result : list){
            System.out.println(result.get());
        }
        executorService.shutdown();
    }
}






##Calculator Testing



##Calculator.java

package day4;

public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }

    public int multiply(int a, int b) {
        return a * b;
    }

    public int divide(int a, int b) {
        if (b == 0) {
            throw new ArithmeticException("Cannot divide by zero");
        }
        return a / b;
    }
}




##CalculatorTest.java




package day4;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;


public class CalculatorTest {
    @Test
    void TestAddition(){
        Calculator c = new Calculator();
        assertEquals(7,c.add(3,4));
    }
    @Test
    void testSubtraction() {
        Calculator c = new Calculator();
        assertEquals(5, c.subtract(10, 5));
    }

    @Test
    void testMultiplication() {
        Calculator c = new Calculator();
        assertEquals(20, c.multiply(4, 5));
    }

    @Test
    void testDivision() {
        Calculator c = new Calculator();
        assertEquals(5, c.divide(10, 2));
    }

    @Test
    void testDivisionByZero() {
        Calculator c = new Calculator();

        assertThrows(
                ArithmeticException.class,
                () -> c.divide(10, 0)
        );
    }
}


