https://java.com/en/download/manual.jsp

Then
https://github.com/junit-team/junit/wiki/Download-and-Install 

cd
mkdir java
 cp ~/Downloads/junit-4.10.jar ~/java/
 cp ~/Downloads/hamcrest-core-1.3.jar ~/java/
r) $ 
(base) student@MacBook-Air ~ (master) $ export JUNIT_HOME="$HOME/java"
(base) student@MacBook-Air ~ (master) $ export PATH="$PATH:$JUNIT_HOME"
(base) student@MacBook-Air ~ (master) $ export CLASSPATH="$CLASSPATH:$JUNIT_HOME/junit-4.10.jar:$JUNIT_HOME/hamcrest-core-1.3.jar"

C:\JUNIT_WORKSPACE>javac TestJunit.java TestRunner.java
Now run the Test Runner to see the result as follows −

C:\JUNIT_WORKSPACE>java TestRunner
true


junit - This is the package I am using to unit test my Java
I downloaded it from here... `https://github.com/junit-team/junit5/`


export JAVA_HOME=/Library/Java
export JUNIT_HOME=/Library/JUNIT
export CLASSPATH=$CLASSPATH:$JUNIT_HOME/junit5.jar:.


To learn how to use it I read this...
https://www.tutorialspoint.com/junit/junit_quick_guide.htm
