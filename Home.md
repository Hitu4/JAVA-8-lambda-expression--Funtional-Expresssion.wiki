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
JAVA 7
=============
package demotestproject;

import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;

import java.util.List;

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
/**
 *
 * @author user
 */
public class UnitTestingForFunctionalInterfaceold7 {

    public static void main(String[] args) {
        List<Person> listOfPerson = Arrays.asList(new Person(1, "hitesh", "Mumbai"),
            new Person(2, "Giten", "Delhi"),
            new Person(3, "Hema", "Lucknow"),
            new Person(4, "Aama", "Noida"),
            new Person(5, "Mega", "Latur"));
        
        Collections.sort(listOfPerson, new Comparator<Person>(){
            
            
            @Override
            public int compare(Person o1, Person o2) {
               return o1.getPersonName().compareTo(o2.getPersonName());
            }
          
        });
        
        //************Printing all the Elments of the List**************
        printAll(listOfPerson);
        
        //Printing the Person that name start with G
        
        printingConditionally(listOfPerson,new Condition(){
            @Override
            public boolean test(Person person) {
             return person.getPersonName().startsWith("G");
            }
            
        });
        
        
     }
    
    private static void printAll(List<Person> personlist){
        
        for(Person person:personlist){
            System.out.println("Printing the List"+person);
        }
        
    }

    private static void printingConditionally(List<Person> listOfPerson,Condition condition) {
        for(Person person:listOfPerson){
            if(condition.test(person)){
                  System.out.println("printingAllPersonThatStartsWithD the List::"+person);
            }
            
        }
    }
    
    interface Condition{
        
        boolean test(Person person);
        
    }
    
}

JAVA 8
=======================

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package demotestproject;

import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

/**
 *
 * @author user
 */
public class UnitTestingForFunctionalInterfaceoldJava8 {
    
       public static void main(String[] args) {
        List<Person> listOfPerson = Arrays.asList(new Person(1, "hitesh", "Mumbai"),
            new Person(2, "Giten", "Delhi"),
            new Person(3, "Hema", "Lucknow"),
            new Person(4, "Aama", "Noida"),
            new Person(5, "Mega", "Latur"));

        Collections.sort(listOfPerson,(p1, p2)-> p1.getPersonName().compareTo(p2.getPersonName()) );
       
        //++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
        
        //************Printing all the Elments of the List**************
        printingConditionally(listOfPerson,p->true);

        printingConditionally(listOfPerson,(person)-> person.getPersonName().startsWith("G"));    
        
        
     }

    private static void printingConditionally(List<Person> listOfPerson,Condition condition) {
        for(Person person:listOfPerson){
            if(condition.test(person)){
                  System.out.println("=============");
                  System.out.println(person);
            }
            
        }
    }
    
    interface Condition{
        
        boolean test(Person person);
        
    }
    
}




