Welcome to the CPSC5001 wiki!

WEEK 1 NOTES
Monday, 6/19/17

When logging into terminal from home search for: cs1.seattleu.edu
From school computer, open PuTTY > login and password

Computer prompts with $, then open "Vim Hello.java"
"i" to insert characters
Escape key to exit insert mode and enter command model in command mode, type ":wq" to save and quit 
structure symbols examples: {}, (), []
string literal in double quotations: "text in here"

PROGRAM (Hello.java; is a source code) --> 
COMPILER (javac makes the byte code hello.class, which makes the executable file) --> 
EXECUTABLE FILE (java Hello) 
Java creates a java byte code and it will run anywhere that has a JVM

To VIEW the sample program:
$ cat Hello.java
  This shows what is in the file

To COMPILE the sample program: 
$ javac Hello.java
   If errors occur during compiling, they will be listed on screen, you must fix by opening file, and then re-compile
   No news is good news because that means there were no syntax errors
   This created a new file called Hello.class

To EXECUTE the sample program: 
$ java Hello

To VERIFY that you have compiled unit by typing the list command 
$ ls

Key words 
   ex: public, static, class, void
   all lower  case 
   specific to java 

Variables 
   a place in memory
   ex: int length = 72

mkdir bc1 - to create a new directory/folder
cd - to change directory

-----------------------------------------------------------------------------
Tuesday 6/20/17

Chapter 2 
Variables
String frequency;
double interestRate = 0.045;
int numberOfMonths = 12 * 30;
   first word is a data type
   second word is a variable, a piece of memory that stores info 
   both words are a variable declaration 
   message after = signs is initialization, starts the value out at this point
   double precision floating point holds a decimal point 
   int means integer which is a number w/o a decimal point 

Comments
   // line comment
   /* comment */ everything in between is ignored by compiler 

Console output
   System.out --> will go to terminal window 
   System.in
   Java API 

Println vs. print
   println -- causes the next statement to be written on the next line
   print -- does not move cursor to next line
   the first characters says "I'm a special character" 
   \n --- special character that says new line, forces cursor to go to next line
   \t -- special tab character 
   \\ -- writes a "\", an escape sequence 
   \" -- to enter a double quote

variables and literals 
   human readable name for an address in memory
   print ("blah"); -- this is a string literal 
   print (value);
   do not need to put quotation around variable names 

The + operator 
   two uses: addition and concatenation (adds two strings together), makes strings longer 
   this makes code easier to for humans, doesn't matter to java 

identifiers
   programmer-defined names for class, variables and methods
   cannot be a java keyword AKA reserved words
   must start with a letter
   can have _

Variable names 
   should begin with a lowercase letter, that's how you know it is a variable! 
   (vs. an upper case letter is a class) 
   ex: caTaxRate 

primitive data types
   8 built in types
   byte, short, int, long, float, double, boolean, char 

boolean
  holds one of two things: true or false 

characters
   char is interpreted as a  unicode character 
   unicode characters, has a unicode number that correspond to ALL characters 
   ex: char letter; -- a variable named letter holds a char 
   System.out.print(letter);

Floating point data types 
   double and int assumed 

Floating point literals 
   number = 2.35F --- says that it is actually is float and not a double 
   literals cannot contain currency symbols or commas 
   scientific notation, replace x10 to E 

Division 
   if you divide an integer by an integer, you will get an integer
   divide two floats to get the decimal 
   or use the % operator to find the remainder 
   ex: 11/3 = 3, 11%3 = 2

combined assignment operators
   x +=5 is the same thing as x = x+ 5 

Constants
   use the final keyword to keep a variable at a set number. 
   ex: final int MONTHS_PER_YEAR = 12; --this enforces that once 12 is put in there, it does not change 
   then you can use it in the future, ex: int numberOfMonths = MONTH_PER_YEAR *30;

The String class
   an object (with a capital letter) 
   string methods ex: message.length(); it will solve for the length
   ex: message.toUpperCase, message.toLowerCase, message.charAt(2);
   charAt starts counting at zero (for example, in "Hello" the "H" is char number 0).
   
The Scanner class 
   you need the import line and to connect it to keyboard 
   System.in is how to let input from the keyboard (the stupid cousin) -- need to help him out with a Scanner (wheelchair)
   Scanner(System.in) - System.in needs the Scanner class 
   import java.util.Scanner; --(put this right under comments) 
   Scanner keyboard = new Scanner(System.in); --(put this between variable declaration and initialization) 
   System.out.print("What is your name? ");
   name = keyboard.nextLine();
   System.out.print ("How many hours did you work? ");
   hours = keyboard.nextInt();

----------------------------------------------------------------------------------------------------------------------
Week 1 Wednesday 6/21/2017

If statement
   import java.util.Scanner
   String name;
   Scanner terminal = new Scanner(System.in);
   name = termial.nextLine();  <-- terminal is an reference variable because it has a . after it 
   char initial = name.charAt(0); <-- it want the first character of the name variable
   if(initial == 'K')  <-- NO SEMICOLON here b/c the next line is part of the statement that you want to execute if true
      System.out.println("Your favorite color is Fuchsia")
   NOTE: if the ; is after the if statement, there is an empty statement, put ; only after statement and don't forget 
   curly brackets when needed 

  General format
  if (boolean)
      statement;

Relational operators (>,<,<=,>=, ==, !=)
   most boolean expressions use if statement with relational operators 
   work mostly for numbers
   binary operator needs two operands on each side 

if-else
   if (a<b)
     statement; 
   else
      statement;
   NOTE: in this above code, if boolean is true the first statement will execute, if it is false, the second statement 
   will execute 

Nest if statement (loan example) - not the preferred style (see below) 
   if
      if
      else
   else
      if
      else 

The above statement can be formats like this to make it easier to read: THIS IS THE PREFERRED STYLE  
   if 
   else if 
   else 

logical operators
   || (means or), && (means and), ! (means not and goes before operand, "if not that") 
   letter=='y' || letter=='Y' <-- where the || reads as "or"
   check out truth tables for each of these 
   you can use short-circuiting to your advantage by put the "harder question" first 
   use parentheses if you are not sure 

comparing string objects
   usually doesn't work because string variable have different address even if their contents are the same 
   instead do this: 
   if(x.equals(y)) <-- USE THIS
   a common problem!! 
   if(x.comparedTo(y))  <-- compares two strings 

System.out.printf Method
   System.out.printf(FormatSTring, ArgList); <-- use %d for integer and %f for float points, %s for strings
   f stands for format

------------------------------------------------------------------------------------------------------------------------
Week 1, Thursday 6/22/17

Random random = new Random ();
   First Random is the class name
   second random is the variable name
   new is asking java to create a new object
   the last Random is an object that is created to produce random numbers in the program 

More about random (do something like this for Project1) 
   you get to choose range and tell user range 
   final int RANGE_HI = 100 ; <--- use constants for high and low
   final into RANGE_LO =1;
   random.nextInt(); <--- i will give you a random number between these numbers, this always starts at zero, you will 
   always have to add or subtract numbers to get your correct range, you have to add in low value! 

number = Random.nextInt(100);
   assigns a new random integer to number variable
   anywhere between 1-99

While statements 
   like an if statement, expect after statements. it loops back up to while 
   when it is false, the while loop is done 

Adding a counter
   int count = 0
   count++;
   System.out.print("It took" + count + "times to find" + TARGET);

do-while loop (needed in homework)
   one or more repetitions 
   execute the do code, then check the while condition, then do it if it is true 
   execute's once before checking while loops
   basically, executes once and then acts like a normal while loop
   } while <-- use this format for the while!

while loop
   zero or more repetitions
   does statement over and over again until it is false 
   makes sure statement becomes false at some point or else it will be an infinite loop
 
for loop (an easier to type while loop)
   fancy while loop
   for (initialization; test; update) 
   {
      statement;
   }

   initialization <--what number is set to at first, any statement, multiple initialization separated by commas
   test <-- the condition
   update <-- any statement, even an empty statement
   note there are only two semi colons, there is NOT one after the update
   "I'll start at this number, and go until I reach this number, and add this each round" 

infinite loops
   when if you don't change anything in the conditions
   Don't forget brace! forgetting them is a common mistake that causes an infinite loop

Running tools
   used to add up numbers, or count a number of things 
   similar to accumulators
   must start at a zero 
   if you are multiplying, then set accumulator to 1
 
Sentinel Value
   a special value that notifies the program to stop
   ex: type in "-99" when you are done entering your sales 

Nested loops
   clock example 

break statement (don't use them yet) 
   gets out of loop or switch statement no matter what
   it will take you out of the most closely enclosed bracket 
   makes loop hard to break and maintain, bad form 
 
continue 
   don't do the rest of the loop and continue with the next loop please

Repeating
  create the while
  only when that is done, then indent the while, and add a do at the front and a while at the beginning
   then set the last while to repeating 

-----------------------------------------------------------------------------------------------------------------------
WEEK 2 
Monday, 6/26/17

throws IOException
   whenever we have import java.io.*, you will write "throws IOException" phrase after the method header
   just do it, will go over it more later on in boot camp
   with more complicated java programming, exceptions possibly are thrown (things did not go the way you planned)
   when you have "throws IOException", it means that we are accepting the issue in the method

File 
   final String SECRET = "www.blahblah.com";
   ex: File secretFile = new File(SECRET);
   the word after a new is called a "constructor"
      
.hasNext
   if you call next something, the next things must be true
   "this will return true if I am not at the end of a file"
   next line will check if there is more stuff that has yet to be returned

secret.close();

file 
   a series of bytes 
   the bytes can be a sequence of char, int, etc. 
   for our class, think of it as a stream of chars (all in order) 

writing a text to a file 
   PrintWriter class
   PrinterWriter outputFile = new PrintWriter("StudentData.txt");
   allows you to write data with the print and println methods 
   1)open the file, 2) write data in file, 3) close file 
   import it at top with: import java.io.*;
   * means all of the class in java.io, import them all! 

Exceptions 
   put it in when you are reading or writing a file
   throws IOException

FileWriter
   FileWriter fw = new FileWriter(filename, true);
   the true tells the program to append more info instead of replacing it 

Reading data from a file 
   you need the File class and Scanner class to read data from a file 

Detecting the end of a file
   while(inputfile.hasNext())
   it will return true if there is another item to read 

Methods
   aka functions or procedures 
   void - it will go do work, but wont return anything 
   value-returning - returns something back like a String 
   Two parts of method declaration: header (ends with parentheses) and body (surrounded by curlies) 

calling a method
   main method is automatically called when a program starts 
   displayMesage();  <-- general call format
   you can call a method in a loop too

Week 2, Wednesday 6/28/2017
midterm review 
-nested if and loops
-expect to know what breaks do - be able to trace code with breaks in them**
-math, boolean
-accumulator - updating a value in loops**
-sentinel**
-user validation with while loop
-repeat of a program if user
-know how to average something (sum of all data, divided by number of data) 

------------------------------------------------------------------------------------------------------------------------
Week 3 
Monday, 6/3/17

ARRAYS
   individual values in array are called elements
   elements start at zero 
   keep track of elements by indexing aka subscript 
   scores[2] = scores sub 2 

creating arrays
   int[] numbers; --> nothing in the [] in declaration 
   an array is an object 
   numbers = new int[6]; --> a number ALWAYS goes in the [] after the 'new' 
   you can combine them as: int[] numbers = new numbers[6];
   array size, if know, is usually declared as a constant
   you can't change the size of an array after it has been created,  
   But you can initialize it to change it's contents 
   numbers[0] --> is talking about a certain element in the numbers sub zero position 
   check out the arraydemo2.java to see the basics of for loops and indexes for arrays 
   you always have one sub than total, (because subs start at zero), if you have 3 values, you have 0-2 subs 
   off-by-one errors, remember to have index < 100 and not index x <= 100

array initialization 
   when relatively few items need to be initialized, you can use a list to initialize 
   int[] days = {31, 28, 31};
   If you do this, you do not need the "new" because java will create the new list automatically 

array length
   since arrays are objects, you can use methods, such as .length
   scores.length
   you can use the .length method to see how large an array is 

Enhanced for loop
   simplified array processing(read only) 
   general format - see below 
      for (datatype elementVariable : array) 
         statement; 

-----------------------------------------------------------------------------------------------------------------------
Wednesday - 6/5/17

ARRAY PRACTICE
Ask user how many numbers they want to enter
howMany = kybd.nextDouble();
double[] perfectArray = new double[50]

perfectArray = new double[howMany]; - creating a new array the size which the user specified 

for (int i =  0; i< perfectArray.length; i++)
   perfectArray[i] = myArray[i]; --> copy each element of myArray to perfect Array 

sum = 0; 
for (int i = 0; i < perfectArray.length; i++;)
   sum += perfectArray[i];

average = sum/perfectArray.length;
System.out.println("average: " +average);

//print array 
for (int i = 0; i <perfectArray.lenght; i++);
   System.out.print(perfectArray[i] + " ");
System.out.println(); //new line at the very end 

-----------------------------------------------------------------------------------------------------------------------
Thursday 6/6/17 - Lab review and sorting

Linear search (Lab8 notes(=)
   result = linear search (a, count, target)

Chutes and Ladders - P3
   -players start off the board

Sorting - SELECTION SORT
   int temp;
   int a = 73, b=6, c=12
   //put them in ascending order 
   //start with a
   if(b<a && b<=c) 
   {
      //swap a and b
      temp = a; 
      a=b; 
      b=temp; 
   }
   else if (c<a) 
   {
      //swap a and c
      temp = a; 
      a=c; 
      c= temp; 
   //get right value in b 
   else if (b>c)
   {
      //swap b and c 
   }

-----------------------------------------------------------------------------------------------------------------------
WEEK 4 - Monday 6/10/17  

big Oh       doubling n takes this much time 
---------------------------------------------
O(n)         big O notation 
O(n^2)       x4
O(n)         x2 (linear search) 
O(logn)     +1 (binary search) 
O(1)         x1

Binary search 
   every time you do a search, you are halving the number of possible values 
   the array MUST BE SORTED 

   Notes for the the algorithm (assume sorted in increasing order) 
      keep track of low and high 
      find middle by taking average of low and high (use an integer to find average in case it falls on a decimal #)

      1. figure out the middle element 
      2. if target is less than middle element
            look in first half - go back to step one with the smaller array 
         else target is greater than middle element
            look in second half - go back to step one with the smaller array 
         else
            success, return index 
      ** make sure to terminate if not found on small range 

-------------------------------------------------------------------------------------------------------------------------
WEEK 4 - Tuesday 6/11/17

ternary operator for an inline if expression -->  ? :
   (true of false condition) ? (value if condition is true) : (value if condition is false) 
   Example: (found >1 ? "s" : "");

the ArrayList Class 
   automatically expands  the size of arrays when a new item is added and when an item is removed 
   import java.util.ArrayList; 
   only works with classes 
   to access values in an array list must use methods (no more of this notation when dealing with arraylists x[0])
   first step is to create an ArrayList to hold some values
      ArrayList<String> nameList = new ArrayList<String>();
         //to add names to the list
         nameList.add("James");
         //to display items in nameList
         for (int index = 0; index <nameList.size(); index++);
         --didn't catch the rest of these notes 
         //the remove method
         nameList.remove(1) -- this takes out the name at index 1 and replaces it, and the other names change places 
         // the .set method is used to replace an existing item 
 
