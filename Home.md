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

do-while loop
   one or more repetitions 
   execute the do code, then check the while condition, then do it if it is true 
   execute's once before checking while loops
   basically, executes once and then acts like a normal while loop

while loop
   zero or more repetitions
   does statement over and over again until it is false 
   makes sure statement becomes false at some point or else it will be an infinite loop
 
for loop (an easier to type while loop)
   fancy while loop
   