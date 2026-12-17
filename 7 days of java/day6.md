12/12/2026               SATURDAY



\---------------------------------------1108------------------------------------------------------

VIDUL S 25CB060

9:25 AM

Given a valid (IPv4) IP address, return a defanged version of that IP address.



A defanged IP address replaces every period "." with "\[.]".



&#x20;



Example 1:



Input: address = "1.1.1.1"

Output: "1\[.]1\[.]1\[.]1"

Example 2:



Input: address = "255.100.50.0"

Output: "255\[.]100\[.]50\[.]0"

&#x20;



Constraints:



The given address is a valid IPv4 address.

\----------------------------------------------------------

return address.replace(".","\[.]");



\-----------------------------------------------------------------

wrapper class



import java.util.Scanner;

public class Main{

&#x20;   public static void main(String\[]args){

&#x20;       Scanner sc = new Scanner(System.in);

&#x20;       System.out.println("Enter a: ");

&#x20;       String a= sc.next();



&#x20;       System.out.print("Enter b : ");

&#x20;       String b = sc.next();



&#x20;       int Ans=Integer.parseInt(a) + Integer.parseInt(b);

&#x20;       System.out.println("Answer is :" +Ans);

&#x20;   }

}

\---------------------------------------------------------------------

import java.util.Scanner;

public class Main{

&#x20;   public static void main(String\[]args){

&#x20;       Scanner sc = new Scanner(System.in);

&#x20;       System.out.println(Integer.sum(10,20));

&#x20;       System.out.println(Integer.max(10,20));

&#x20;       System.out.println(Integer.min(10,20));

&#x20;   }

}

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_443\_\_\_\_\_\_\_\_\_\_string compression\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



class Solution {

&#x20;   public int compress(char\[] chars) {

&#x20;       int i=0; int idx=0;



&#x20;       while(i<chars.length){

&#x20;           char ch =chars\[i];

&#x20;           int cnt=0;

&#x20;           while(i<chars.length \&\& chars\[i]==ch){

&#x20;               cnt++;

&#x20;               i++;

&#x20;

&#x20;           }

&#x20;           chars\[idx++]=ch;

&#x20;           if(cnt>1){

&#x20;               String s= String.valueOf(cnt);

&#x20;               for (int j=0;j<s.length();j++){

&#x20;                   chars\[idx++]=s.charAt(j);

&#x20;               }

&#x20;           }

&#x20;       }return idx;

&#x20;   }

}

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_wrapper class\_\_\_\_\_\_\_\_\_\_\_\_\_auto\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

import java.util.Scanner;

public class Main{

&#x20;   public static void main(String\[]args){

&#x20;       Scanner sc = new Scanner(System.in);

&#x20;       System.out.println("Auto Boxing :");

&#x20;       int i=20;

&#x20;       Integer i1 = new Integer(i);

&#x20;       System.out.println(i1);



&#x20;       float f= 12.12f;

&#x20;       Float f1= new Float(f);

&#x20;       System.out.println(f1);





&#x20;       char c='N';

&#x20;       Character c1 = new Character(c);

&#x20;       System.out.println(c1);

&#x20;   }

}

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_wrapper class\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_un\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

import java.util.Scanner;

public class Main{

&#x20;   public static void main(String\[]args){

&#x20;       Scanner sc = new Scanner(System.in);

&#x20;       System.out.println("Auto UnBoxing :");

&#x20;

&#x20;       Integer i1 = new Integer(12);

&#x20;       int i=i1 ;

&#x20;       System.out.println(i1);

&#x20;       Float f1= new Float(12.50f);

&#x20;       float f= f1;

&#x20;       System.out.println(f1);



&#x20;       Character c1 = new Character('d');

&#x20;       char c=c1;

&#x20;

&#x20;       System.out.println(c1);

&#x20;   }

}



Auto unBoxing :

12

12.5

d

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       int i = 0;

&#x20;       long l = 0L;

&#x20;       float f = 0.0f;

&#x20;       double d = 0.0D;

&#x20;       System.out.println("Narrowing");

&#x20;       Float f1= new Float("23.50");

&#x20;       i=f1.intValue();

&#x20;       Double d1= new Double("26.45698687");

&#x20;       l=d1.longValue();

&#x20;       System.out.println(i);

&#x20;        System.out.println(l);

&#x20;

&#x20;   }

}

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_





class Main

{

public static void main(String args\[]) {



&#x20;       Integer i1=new Integer(100);

&#x20;       Integer i2=new Integer("100");

&#x20;

&#x20;       Float f1=new Float(100.50F);

&#x20;       Float f2 = new Float("100.50");

&#x20;

&#x20;       Double d1=new Double (100.50);

&#x20;       Double d2=new Double("100.50d");

###### &#x20;

&#x20;       Character c1=new Character('N');

&#x20;       Character c2 = new Character("NGP");

}

}

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_leetcode 66\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

class Solution {

&#x20;   public int\[] plusOne(int\[] digits) {

&#x20;       for(int i=digits.length-1;i>=0;i--){

&#x20;           if(digits\[i]<9){

&#x20;               digits\[i]++;

&#x20;               return digits;



&#x20;           }digits\[i]=0;

&#x20;

&#x20;       }

&#x20;       int res\[]=new int\[digits.length+1];

&#x20;       res\[0]=1;

&#x20;       return res;

&#x20;   }

}

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_exception handling\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



###### compile time error

###### 

###### 1\. Missing semicolon.

###### 2\. Missing brackets in classes or methods.

###### 3\. Missing double quotes in strings.

###### 4\. Use of undeclared variables.

###### 5\. Incompatible types in assignments/initialization.

###### 6\. Bad reference to objects.

###### 7\. Use of = in place of ==operator.

###### 8\. An attempt to access a nonexisting file(FileNotFoundException).



###### II.Run-time Error:

###### &#x20;Sometimes a program may compile successfully creating the .clas file but may not run properly.

###### Such programs may produce wrong results due to wrong logic. 

###### 1\. Dividing by zero(ArithmeticException).

###### 2\. Accessing an element that is out of bounds of an array (ArrayIndexOutOfBoundsException).

###### 3\. Trying to store a value an array of an incompatible class or type(ArrayStoreException).

###### 4\. Passing a parameter that is not a valid range or value for a method.

###### 5\. Converting invalid string to a number.\*/



Logical

1\. age >120

2\. Average >100



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

import java.util.Scanner;

class Main{

&#x20;         public static void main(String args\[]){

&#x20;             Scanner sc= new Scanner(System.in);

&#x20;             System.out.println("Enter No : ");

&#x20;             int a=sc.nextInt();

&#x20;             try{

&#x20;                 int n=a/0;

&#x20;                 System.out.println("Answer is ; " +n);

&#x20;                 

&#x20;             }

&#x20;             catch(Exception ex){

&#x20;                 System.out.println(ex.getMessage());

&#x20;                 int n=a/2;

&#x20;                 System.out.println("Answer 2 : "+n);

&#x20;                 

&#x20;             }finally{

&#x20;                 System.out.println("finaly done the program");

&#x20;             }

&#x20;             

}

}



output:

Enter No : 

12

/ by zero

Answer 2 : 6

finaly done the program

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



import java.util.Scanner;

class Main{

&#x20;         public static void main(String args\[]){

&#x20;             Scanner sc= new Scanner(System.in);

&#x20;             int inv=0; int val=0; int num;

&#x20;             for(int i=0;i<args.length;i++){

&#x20;                 try{

&#x20;                     num=Integer.parseInt(args\[i]);

&#x20;                     val++;

&#x20;                 }

&#x20;                 catch(Exception ex){

&#x20;                     inv++;

&#x20;                     continue;

&#x20;                 }

&#x20;             }

&#x20;             System.out.println("Valid numbers :  " +val);

&#x20;                           System.out.println("Invalid numbers :  " +inv);

&#x20;             

&#x20;             

&#x20;             

}

}



output:

Valid numbers :  0

Invalid numbers :  0

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



class Main

{

public static void main(String args\[])

{

try

{

int b = 5;

int arr\[]={10,5};     

int c=arr\[0]/(arr\[2]-b); System.out.println("c is: " + c);

}

catch(ArrayIndexOutOfBoundsException ex)

{

System.out.println("Indexxxx Error");

}

catch(ArithmeticException ex)

{

System.out.println("Divide by zeroooo error");

}

}

}

output:

Indexxxx Error

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



class Main{

public static void main(String args\[])

{

try

{

int a = 10;

int b = 0;

int c=a/b;

System.out.println("c is: " + c);

}

catch(ArithmeticException ex)

{

System.out.println("Divide by zeroooo error");

}

finally

{

System.out.println("After Catch Block");

}

}



}

output



Divide by zeroooo error

After Catch Block

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_/\*

If method returns a value and also has try, catch and finally blocks in it, then following two rules need to follow.

1\) If finally block returns a value then try and catch blocks may or may not return a value.

I 2) If finally block does not return a value then both try and catch blocks must return a value.

\-> If try-catch-finally blocks are returning a value according to above rules, then you should not keep any statements after finally block. Because they become unreachable and in Java.

\-> finally block overrides any return values from try and catch blocks.

\*/



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



class Main

{

public static void main(String args\[])

{

char c='A';

System.out.println(c-'0');

c='a';

System.out.println(c-'0');

c='1';

System.out.println(c-'0');

c='A';

System.out.println(c-'B');

c='a';

System.out.println(c-'c');

}}



output:



49

1

\-1

\-2



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_leetcode415\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

class Solution {

public String addStrings(String num1, String num2) {



StringBuilder sb=new StringBuilder();

int i=num1.length()-1;

int j=num2.length()-1;

int c = 0;

while(i>=0 || j>=0 || c>0)

{

int v1= i>=0?num1.charAt(i--) -'0' : 0;

&#x20;int v2= j>=0?num2.charAt(j--) -'0' : 0;   

&#x20;   int sum = v1+v2+c;

&#x20;   sb.append(sum%10);

&#x20;   c=sum/10;

&#x20;   

}return sb.reverse().toString();  

}

}

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



67\. Add Binary

Medium

Topics

premium lock icon

Companies

Given two binary strings a and b, return their sum as a binary string.



&#x20;



Example 1:



Input: a = "11", b = "1"

Output: "100"

Example 2:



Input: a = "1010", b = "1011"

Output: "10101"

&#x20;



Constraints:



1 <= a.length, b.length <= 104

a and b consist only of '0' or '1' characters.

Each string does not contain leading zeros except for the zero itself.



**answer**







\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



