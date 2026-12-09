###Classes and Object-Oriented Programming

###Student Class

##Student.java

package day2;

public class Student {
        String name;
        int rollNo;
        int marks;
        public void display(){
            System.out.println("Name : "+name);
            System.out.println("Roll number : "+rollNo);
            System.out.println("Marks : "+marks);

        }

}


##StudentMain.java

package day2;

public class StudentMain {
    public static void main(String[] args) {
        Student s1 = new Student();
        s1.name = "Divya";
        s1.rollNo = 100;
        s1.marks = 500;
        System.out.println("student 1 details :" );
        s1.display();
    }
}






### Two Student Objects

##StudentMain.java

 package day2;

public class StudentMain {
    public static void main(String[] args) {
        Student s1 = new Student();
        s1.name = "Divya";
        s1.rollNo = 100;
        s1.marks = 500;
        System.out.println("student 1 details :" );
        s1.display();
        Student s2 = new Student();
        s2.name = "sita";
        s2.rollNo = 101;
        s2.marks = 600;
        System.out.println("student 2 details : ");
        s2.display();
    }
}






###Calculator


##Calulator.java


package day2;

public class Calculator {
    public int add(int a, int b){
        return a+b;
    }
    public int subtract(int a, int b){
        return a-b;
    }
    public int multiply(int a, int b){
        return a*b;
    }
    public int divide(int a, int b){
        return a/b;
    }
}



##CalculatorMain.java


package day2;

public class CalculatorMain {
    public static void main(String[] args) {
        Calculator c = new Calculator();
        System.out.println(c.add(10,20));
        System.out.println(c.subtract(50,35));
        System.out.println(c.multiply(20,50));
        System.out.println(c.divide(80,10));
    }
}




###Method Overloading


##Area.java

package day2;

public class Area {
    public int area(int length ,int breadth){
        return length * breadth;
    }
    public double area(double radius){
        return 3.14 * radius * radius;
    }
}



##AreaMain.java


package day2;

public class AreaMain {
    public static void main(String[] args) {
        Area a = new Area();
        System.out.println(a.area(10,15));
        System.out.println(a.area(5.6));
    }
}





### Employee Class


##Employee.java


package day2;

public class Employee {
    int employeeId;
    String name;
    double salary;
    public Employee(int employeeId,String name, double salary){
        this.employeeId = employeeId;
        this.name = name;
        this.salary = salary;
    }
    public double annualsalary(){
        return salary * 12;
    }
}




##EmployeeMain.java


package day2;

public class EmployeeMain {
    public static void main(String[] args) {
        Employee e = new Employee(101,"Divya",40000);
        System.out.println("Annual salary is : "+e.annualsalary());
    }
}




###this Keyword



##Customer.java


package day2;

public class Customer {
    int customerId;
    String customerName;
    public Customer(int customerId,String customerName){
        this.customerId = customerId;
        this.customerName = customerName;
    }
    public void display(){
        System.out.println(customerId);
        System.out.println(customerName);
    }
}



##CustomerMain.java


package day2;

public class CustomerMain {
    public static void main(String[] args) {
        Customer c = new Customer(102,"Divya");
        c.display();
    }

}




###Encapsulation


##BankAccount.java


package day2;

public class BankAccount {
    private double balance;
    public BankAccount(double balance){
        this.balance = balance;
    }
    public void deposit(double amount){
        if(amount <= 0){
            System.out.println("Enter valid balance");
        }
        else{
            balance = balance + amount;
            System.out.println("successful");
        }
    }
    public void display(){
        System.out.println("Balance : "+balance);
    }

}



##BankAccountMain.java


package day2;

public class BankAccountMain {
    public static void main(String[] args) {
        BankAccount b = new BankAccount(1000);
        b.deposit(1000);
        b.display();
        b.deposit(-200);
        b.display();
    }
}




###Inheritance



##Person.java


package day2;

public class Person {
    String name;
    int age;
    public void displayDetails(){
        System.out.println("Name : "+name);
        System.out.println("Age : "+age);
    }
}



##Teacher.java



package day2;

public class Teacher extends Person{
    String subject;
    void displayTeacherDetails(){
        displayDetails();
        System.out.println("Subject : "+subject);
    }

}





##TeacherMain.java



package day2;

public class TeacherMain {
    public static void main(String[] args) {
        Teacher teacher = new Teacher();
        teacher.name = "Divya";
        teacher.age = 22;
        teacher.subject = "English";
        teacher.displayTeacherDetails();
    }
}






###Method Overriding


##Person.java


package day2;

public class Person {
    String name;
    int age;
    public void displayDetails(){
        System.out.println("Name : "+name);
        System.out.println("Age : "+age);
    }
    public void displayRole(){
        System.out.println("Iam a Person");
    }
}



##Student.java


package day2;

public class Student extends Person{
        int rollNo;
        int marks;
        public void display(){
            System.out.println("Name : "+name);
            System.out.println("Roll number : "+rollNo);
            System.out.println("Marks : "+marks);

        }
        @Override
        public void displayRole(){
            System.out.println("Role : Student");
        }

}




##Teacher.java



package day2;

public class Teacher extends Person{
    String subject;
    void displayTeacherDetails(){
        displayDetails();
        System.out.println("Subject : "+subject);
    }
    @Override
    public void displayRole(){
        System.out.println("Role : Teacher");
    }

}




##TeacherMain.java


package day2;

public class TeacherMain {
    public static void main(String[] args) {
        Teacher teacher = new Teacher();
        teacher.name = "Divya";
        teacher.age = 22;
        teacher.subject = "English";
        teacher.displayTeacherDetails();
        teacher.displayRole();

        Student s = new Student();
        s.name = "Sita";
        s.rollNo = 120;
        s.marks = 345;
        s.display();
        s.displayRole();


    }
}




###Abstract class


##Shape.java


package day2;

public abstract class Shape {
    public abstract double area();
}



##Circle.java


package day2;


public class Circle extends Shape {
    double radius;
    public double area(){
        return 3.14 * radius * radius;
    }
    public Circle(double radius) {
        this.radius = radius;

    }

}




##Rectangle.java



package day2;


public class Circle extends Shape {
    double radius;
    public double area(){
        return 3.14 * radius * radius;
    }
    public Circle(double radius) {
        this.radius = radius;

    }

}




##ShapeMain.java


package day2;

public class ShapeMain {
    public static void main(String[] args) {
        Shape s = new Circle(6.4);
        System.out.println(s.area());
        Shape s2 = new Rectangle(5,7);
        System.out.println(s2.area());

    }
}




###interface



##Vehicle.java


package day2;

public interface Vehicle {
    public void start();
}




##Car.java



package day2;

public class Car implements Vehicle{

    @Override
    public void start() {
        System.out.println("Car started");
    }
}




##Bike.java



package day2;

public class Bike implements Vehicle{
    @Override
    public void start() {
        System.out.println("Bike started");
    }
}




##VehicleMain.java 


package day2;

public class VehicleMain {
    public static void main(String[] args) {
        Car car = new Car();
        car.start();
        Bike bike = new Bike();
        bike.start();
    }
}




###Interface



##PaymentMethod.java


package day2;

public interface PaymentMethod {
    public void pay(double amount);
}



##UpiPayment.java


package day2;

public class UpiPayment implements PaymentMethod{
    @Override
    public void pay(double amount) {
        System.out.println("Paid through UPI : "+amount);
    }
}



##CardPayment.java



package day2;

public class CardPayment implements PaymentMethod{
    @Override
    public void pay(double amount) {
        System.out.println("Paid through card : "+amount);
    }
}





##PaymentMain.java


package day2;

public class PaymentMain {
    public static void main(String[] args) {
        UpiPayment upiPayment = new UpiPayment();
        upiPayment.pay(1000);
        CardPayment cardPayment = new CardPayment();
        cardPayment.pay(5000);
    }
}




