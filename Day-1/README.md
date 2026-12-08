## Day 1 - Core Java Basics


### Program 1: Print Personal Details

package day1;

public class PersonalDetails {
    public static void main(String[] args) {
        System.out.println("Name : Divya");
        System.out.println("College :Nalla Narsimha Reddy ");
        System.out.println("Branch : CSE");
    }
}




### Program 2: Arithmetic Operations

package day1;

import java.sql.SQLOutput;
import java.util.Scanner;

public class Arithmetic {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter number1 : ");
        int a = sc.nextInt();
        System.out.println("Enter number2 : ");
        int b = sc.nextInt();
        System.out.println("sum : "+(a + b));
        System.out.println("Difference : "+(a - b));
        System.out.println("Product : "+(a * b));
        System.out.println("Quotient : "+(a / b));

    }
}


### Program 3: Area of Circle

package day1;

import java.util.Scanner;

public class Circle {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter radius : ");
        double radius = sc.nextDouble();
        double area = 3.14159 * radius * radius;
        System.out.println("Area is "+ area);
    }
}




### Program 4: Celsius to Fahrenheit

package day1;

import java.util.Scanner;

public class Celsius {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter temperature in celsius : ");
        double celsius = sc.nextDouble();
        double fahrenheit = ((9.0 / 5.0) * celsius) + 32;
        System.out.println("Temperature in Fahrenheit is "+fahrenheit);
    }
}




### Program 5: Find Last Digit


package day1;

import java.util.Scanner;

public class LastDigit {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a number : ");
        int number = sc.nextInt();
        int lastDigit = number % 10;
        System.out.println("Last digit is "+lastDigit);
    }
}




### Program 6: Average Marks


package day1;

import java.util.Scanner;

public class Average {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter subject1 marks : ");
        int subject1 = sc.nextInt();
        System.out.println("Enter subject2 marks : ");
        int subject2 = sc.nextInt();
        System.out.println("Enter subject3 marks : ");
        int subject3 = sc.nextInt();
        double average = (subject1 + subject2 + subject3) / 3.0;
        System.out.println("Average is "+ average);
    }
}





### Program 7: Swap Two Numbers


package day1;

import java.util.Scanner;

public class Swapping {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter number1 : ");
        int num1 = sc.nextInt();
        System.out.println("Enter number2 : ");
        int num2 = sc.nextInt();
        int temp = num1;
        num1 = num2;
        num2 = temp;
        System.out.println("Number1 : "+num1);
        System.out.println("Number2 : "+num2);
    }
}




### Program 8: Convert Minutes to Hours


package day1;

import java.util.Scanner;

public class Hours {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter minutes : ");
        int minutes = sc.nextInt();
        int hours = minutes / 60;
        int remaining = minutes % 60;
        System.out.println("Hours : "+hours);
        System.out.println("Remaining minutes : "+remaining);
    }
}




### Program 9: Character to Integer Code


package day1;

import java.util.Scanner;

public class TypeConversion {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a character : ");
        char ch = sc.next().charAt(0);
        int value = (int) ch;
        System.out.println("Integer code : "+value);

    }
}




### Program 10: Tax Calculation

package day1;

import java.util.Scanner;

public class TaxRate {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter tax rate : ");
        final double taxRate = sc.nextDouble();
        System.out.println("Enter Amount : ");
        double amount = sc.nextDouble();
        double taxAmount = (taxRate/100) * amount;
        System.out.println("Tax amount is "+taxAmount);
    }
}

