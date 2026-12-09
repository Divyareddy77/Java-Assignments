###WORKING WITH DATA




##	Read and print array elements


package day3;

import java.util.Scanner;

public class Array {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter numbers : ");
        int[] arr = new int[5];
        for(int i = 0; i < arr.length; i++){
            arr[i] = sc.nextInt();
        }
        for(int i = 0; i < arr.length; i++){
            System.out.println(arr[i]);
        }
    }
}




##Sum and average of array


package day3;

import java.util.Scanner;

public class SumOfArray {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter numbers : ");
        int[] arr = new int[5];
        for(int i = 0; i < arr.length; i++){
            arr[i] = sc.nextInt();
        }
        int sum = 0;
        for(int i = 0; i < arr.length; i++){
            sum += arr[i];
        }
        double average = (double) sum / arr.length;
        System.out.println("Sum : "+sum);
        System.out.println("Average : "+average);
    }
}





##	Largest and smallest elements


package day3;

import java.util.Scanner;

public class LargestAndSmallest {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter numbers : ");
        int[] arr = new int[5];
        for(int i = 0; i < arr.length; i++){
            arr[i] = sc.nextInt();
        }
        int max = arr[0];
        int min = arr[0];
        for(int i = 0; i < arr.length; i++){
            if(arr[i] > max){
                max = arr[i];
            }
            if(arr[i] < min){
                min = arr[i];
            }
        }
        System.out.println("Largest element : "+max);
        System.out.println("Smallest element : "+min);
    }
}






##	Linear search


package day3;

import java.util.Scanner;

public class TargetValue {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter numbers : ");
        int[] arr = new int[5];
        for(int i = 0; i < arr.length; i++){
            arr[i] = sc.nextInt();
        }
        System.out.println("Enter target value : ");
        int target = sc.nextInt();
        int index = -1;
        for(int i = 0; i < arr.length; i++){
            if(arr[i] == target){
                index = i;
                break;
            }
        }
        if(index != -1){
            System.out.println("Index is "+index);
        }
        else{
            System.out.println("Element not found");
        }
    }
}






##	Sort an array


package day3;

import java.util.Arrays;
import java.util.Scanner;

public class Sorting {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter numbers : ");
        int[] arr = new int[5];
        for(int i = 0; i < arr.length; i++){
            arr[i] = sc.nextInt();
        }
        Arrays.sort(arr);
        System.out.println(Arrays.toString(arr));


    }
}




##	Addition of matrices


package day3;

import java.util.Scanner;

public class SumOfMatrices {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter number of rows : ");
        int rows = sc.nextInt();
        System.out.println("Enter number of columns : ");
        int columns = sc.nextInt();
        int[][] matrix1 = new int[rows][columns];
        int[][] matrix2 = new int[rows][columns];
        int[][] sum = new int[rows][columns];
        System.out.println("Enter matrix 1 elements : ");
        for(int i = 0; i < rows; i++){
            for(int j = 0; j < columns; j++){
                matrix1[i][j] = sc.nextInt();
            }
        }
        System.out.println("Enter matrix 2 elements : ");
        for(int i = 0; i < rows; i++){
            for(int j = 0; j < columns; j++){
                matrix2[i][j] = sc.nextInt();
            }
        }
        for(int i = 0; i < rows; i++){
            for(int j = 0; j < columns; j++){
                sum[i][j] = matrix1[i][j] + matrix2[i][j];
            }
        }
        for(int i = 0; i < rows; i++){
            for(int j = 0; j < columns; j++){
                System.out.print(sum[i][j] +" ");
            }
            System.out.println();
        }

    }
}






##	Reverse a String



package day3;

import java.util.Scanner;

public class StringReverse {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a string : ");
        String s = sc.nextLine();
        String reverse = "";
        for(int i = s.length() - 1; i >= 0; i--){
            reverse += s.charAt(i);
        }
        System.out.println("Reversed string is : "+reverse);
    }
}





##	String palindrome



package day3;

import java.util.Scanner;

public class StringPalindrome {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a string : ");
        String str = sc.nextLine();
        str = str.toLowerCase();
        String reverse = "";
        for(int i = str.length() - 1; i >= 0; i--){
            reverse += str.charAt(i);
        }
        if(str.equals(reverse)){
            System.out.println("Palindrome");
        }
        else{
            System.out.println("Not Palindrome");
        }
    }
}





##Count vowels, consonants, digits and spaces



package day3;

import java.util.Scanner;

public class Count {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a string : ");
        String str = sc.nextLine();
        int digit = 0;
        int spaces = 0;
        int vowels = 0;
        int consonants = 0;
        for(int i = 0; i < str.length(); i++){
            char ch = str.charAt(i);
            if(Character.isDigit(ch)){
                digit++;
            } else if (Character.isWhitespace(ch)) {
                spaces++;

            } else if (Character.isLetter(ch)) {
                if(ch == 'a' || ch == 'e' || ch == 'i' || ch =='o' || ch == 'u' || ch == 'A' || ch == 'E' || ch == 'I' || ch =='O' || ch == 'U'){
                    vowels++;
                }
                else{
                    consonants++;
                }

            }
        }
        System.out.println("Vowels : "+vowels);
        System.out.println("Consonants : "+consonants);
        System.out.println("Digits : "+digit);
        System.out.println("Spaces : "+spaces);
    }
}





##	Character frequency



package day3;

import java.util.Scanner;

public class Frequency {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enyter a string : ");
        String str = sc.nextLine();
        for(int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);
            boolean counted = false;
            for (int j = 0; j < i; j++) {
                if (str.charAt(j) == ch) {
                    counted = true;
                    break;
                }
            }
            int count = 0;
            if (!counted) {
                for (int k = 0; k < str.length(); k++) {
                    if (str.charAt(k) == ch) {
                        count++;
                    }
                }
                System.out.println(ch + " : " + count);
            }
        }
    }
}







##	Compare two Strings



    package day3;

    import java.util.Scanner;

    public class ComparingStrings {
        public static void main(String[] args) {
            Scanner sc = new Scanner(System.in);
            System.out.println("Enter string 1 : ");
            String s1 = sc.next();
            System.out.println("Enter string 2 : ");
            String s2 = sc.next();
            if (s1.equals(s2)) {
                System.out.println("Both strings are equal");
            }
            else{
                System.out.println("Strings are not equal");
            }
        }
    }





##	StringBuilder – comma-separated names



package day3;

import java.util.Scanner;

public class ListOfNames {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter number of strings : ");
        int n = sc.nextInt();
        StringBuilder sb = new StringBuilder();
        for(int i = 0; i < n; i++){
            String s = sc.next();
            sb.append(s);
            if(i < n-1){
                sb.append(", ");
            }
        }
        System.out.println(sb);
    }
}






##Exception handling using try-catch	




package day3;

import java.util.InputMismatchException;
import java.util.Scanner;

public class InvalidInput {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        try{
            int number = sc.nextInt();
            System.out.println("Number : "+number);
        }catch(InputMismatchException e){
            System.out.println("Enter valid number");
        }
    }
}






##Custom InvalidMarksException	


package day3;

import java.util.Scanner;

public class Marks {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        try {
            System.out.println("Enter marks : ");
            int marks = sc.nextInt();
            if (marks < 0 || marks > 100) {
                throw new InvalidMarksException("Marks must be between 0 and 100");
            }
            System.out.println("Marks : "+marks);
        }
        catch(InvalidMarksException e){
            System.out.println(e.getMessage());
        }
    }
}





##Read a text file and count lines	



package day3;

import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class ReadTextFile {
    public static void main(String[] args) {
        int count = 0;
        try{
            BufferedReader br = new BufferedReader(new FileReader("src/day3/sample.txt"));
            String line;
            while((line = br.readLine()) != null){
                System.out.println(line);
                count++;
            }
            br.close();
            System.out.println("Number of lines : "+count);
        }catch(IOException e){
            System.out.println(e.getMessage());
        }
    }
}



##Write student details using try-with-resources	



package day3;

import java.io.FileWriter;
import java.io.IOException;

public class TryWithResources {
    public static void main(String[] args) {
        try(FileWriter fw = new FileWriter("src/day3/sample.txt",true)){
            fw.write("Name : Divya\n");
            fw.write("RollNo : 101\n");
            fw.write("Department : CSE");
            System.out.println("Successful");
        }
        catch (IOException e){
            System.out.println(e.getMessage());
        }
    }
}




##Handle non-numeric input	



package day3;

import java.util.InputMismatchException;
import java.util.Scanner;

public class NonNumeric {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        try{
            System.out.println("Enter a number : ");
            int number = sc.nextInt();
            System.out.println("Number is "+number);
        }
        catch (InputMismatchException e){
            System.out.println("Enter valid number");
        }
    }
}



