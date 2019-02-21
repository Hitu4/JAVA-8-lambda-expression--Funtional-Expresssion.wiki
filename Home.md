Lambdas
====================
1.It deal with the functional programming.
2.Readable ans consise code .

Problems of the JAVA oop
=============================
1.Everting is the object .
2.All block of the code are associated with classes and object.


Lambda Expression
==============================
public void perform(){
System.out.prinln("Hello World");
}


InLine Lamda Function
=========================

greetingFunction = ()-> System.out.prinln("Hello World");

Two way to do it
----------------------------
1:greeting(()-> System.out.prinln("Hello World"));

2:greeting(greetingFunction);(Inline lambda Expresssion);


Type inteference
==============================

public class TesingLamda {

    //Example for anoynomous interface class.
    public static void main(String[] args) {

        LamdaInterface lamdaInterface = (int a) -> a * a;

        System.out.println("Value" + lamdaInterface.perform(10));
    }

    interface LamdaInterface {

        int perform(int a);
    }
}


Functional interface
=============================
:A interface that have only one abstract method is called as Functional interface.

::For an interface to be declared as the type of the lambda fuction.

:It can have the interface with only one abstract interface and rest can have default implementation.


::Anoynomous Class
============================
::A implementation of the of the interface without giving it a name inside a class is called Anoynomous Class.


Example of That comparing JAVA 7 and JAVA 8.
===================================================




