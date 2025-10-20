# Program-5-c
## C-Module 5
## EX_NO-05)c)-Arrays & Its Operations
### Date: 19-10-2025
### Name: Anish D
### Register Number:25010086
## AIM:
Write a C Program to displays the lower triangular and its sum of a matrix
## ALGORITHM:
1. Start the program.
2. Declare two integer variables to store the number of rows and columns.
3. Read the values of rows and columns from the user using scanf.
4. Declare a two-dimensional array with the given number of rows and columns.
5. Print a message "matrix is".
6. Use nested for loops to read elements into the matrix:

    a. Outer loop iterates over rows.

    b. Inner loop iterates over columns.

    c. Read each element using scanf.
7. Use nested for loops to display the matrix in proper format:
 
    a. Print each element followed by a space.

   b. Move to a new line after each row.

8. Initialize a variable sum to 0.
9. Use nested for loops to find and print elements of the lower triangle:

   a. Check if the current element position satisfies the lower triangle condition 
       (i == 3) or (i == 2 && j != 3) or (i == 1 && j == 1).

    b. If true, print the element and add it to sum.

10. After processing all elements, print the total sum of the lower triangle.
11. End the program.

## PROGRAM:
```
#include<stdio.h>
int main()
{
    int row,col;
    scanf("%d%d",&row,&col);
    int arr[row][col];
    printf("matrix is\n");
    for(int i=1;i<=row;i++)
    {
        for(int j=1;j<=col;j++)
        scanf("%d",&arr[i][j]);
    }
    for(int i=1;i<=row;i++)
    {
        for(int j=1;j<=col;j++)
        printf("%d ",arr[i][j]);
        printf("\n");
    }
    int sum=0;
    printf("\n");
    for(int i=1;i<=row;i++)
    {
        for(int j=1;j<=col;j++)
        {
            if(i==3||(i==2&&j!=3)||(i==1&&j==1))
            {
                printf("%d ",arr[i][j]);
                sum+=arr[i][j];
            }}
            printf("\n");
    }
    printf("Sum of Lower Triangle is %d",sum);
}
```
## OUTPUT:
<img width="837" height="620" alt="Screenshot 2025-10-20 084241" src="https://github.com/user-attachments/assets/1ed2762d-a812-44d5-8fa7-2e3ecdce5401" />

## RESULT:
Thus the program to displays the lower triangular and its sum of a matrix has been executed successfully
