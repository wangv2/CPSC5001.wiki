Welcome to the CPSC5001 wiki!

When logging into terminal from home search for: cs1.seattleu.edu

PuTTY > login and password

Computer prompts with $, then "Vim Hello.java"
"i" to insert characters, escape to exit insert mode an enter command mode 
in command mode, type ":wq" to save and quit 
structure symbols: {}, (), []
string literal: "text in here"

program (Hello.java, a source code) --> compiler (javac makes the byte code hello.class file) --> Executable file (java Hello) 
Java creates a java byte code and it will run anywhere that has a JVM

$ cat Hello.java
  This shows what is in the file 

$ javac Hello.java
   This created a new file called Hello.class
   You want nothing to happen for the $ prompt sign to come up, but most of the time this will not happen because there 
   will be a mistake 

Key words 
ex: public, static, class, void
all lower  case 
specific to java 

Variables 
a place in memory
ex: int length = 72

mkdir bc1 - to create a new directory/folder
cd - to change directory
If you go in to change a syntax error, you must recompile it in order to execute it 