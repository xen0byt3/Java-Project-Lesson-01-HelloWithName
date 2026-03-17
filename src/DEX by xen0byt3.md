Detailed Explanation by xen0byt3



1\. import java.util.Scanner;

* This line allows the program to read input from the user.
* Scanner is a built-in Java class.
* Without this line, Java will not recognize Scanner.



2\. Scanner input = new Scanner(System.in);

* Creates a Scanner object named input.
* System.in means keyboard input.
* This allows the program to accept user input.



3\. String name = input.nextLine();

* Reads the full name typed by the user.
* Stores the input in a variable named name.
* String is used because names are text.



4\. System.out.println("Hello, " + name + "! Welcome to Java programming.");

* Displays a greeting message.
* Uses + to combine text and variable.
* Example output:

&nbsp;	Hello, Adonis! Welcome to Java programming.



5\. input.close();

* Closes the Scanner object.
* Good practice to free system resources.
