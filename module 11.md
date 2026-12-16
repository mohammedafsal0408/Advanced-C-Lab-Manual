

EXP NO:21 C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER
Aim:
To write a C program to create a function to find the greatest number

Algorithm:
1.	Include the necessary header #include <stdio.h>.
2.	Use a series of if and else if statements to compare the values and return the maximum among them.
3.	Declare variables n1, n2, n3, n4, and greater to store user input and the result.
4.	Use scanf to take four integers as input.
5.	Call the max_of_four function with the input integers and store the result in the greater variable
 
Program:
~~~
#include <stdio.h>
int max_of_four(int a, int b, int c, int d)
{
    int max=a;
    if(b>max)
    {
        max=b;
    }
    else if(c>max)
    {
        max=c;
    }
    else if(d>max)
    {
        max=d;
    }
    return max;
}
int main()
{
    int a,b,c,d;
    scanf("%d%d%d%d",&a,&b,&c,&d);
    printf("%d",max_of_four(a,b,c,d));
    return 0;
}
~~~

Output:
<img width="272" height="269" alt="725388922-c7c18d78-6c8d-46d4-8f7b-07fc15d4a6af" src="https://github.com/user-attachments/assets/e12394f1-1d40-4e94-9a73-8153ee5ea613" />


Result:
Thus, the program  that create a function to find the greatest number is verified successfully.


 

