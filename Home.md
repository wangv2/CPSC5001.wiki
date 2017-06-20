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
