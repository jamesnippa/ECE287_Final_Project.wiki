Repository for my ECE287 Matrix Multiplier Final Project.

YouTube Video Demo: https://youtu.be/Sp30geG_HyI?si=7r89aNpeSQMMIc9E

## Project Description

This final project performs matrix multiplication with fixed point numbers and then displays the resulting matrix on 5 seven segment displays (3 Integer and 2 decimal). The size of each index in the matrices is 16 bits. With the fixed point numbers there are 10 integer bits and 6 fractional bits. The largest number that can be displayed is 1023.98. 

The project was tested to be successful with 3x3 operations as well as 5x5 operations. It is designed to work for all nxn operations.

While nxn operations work, it remains untested whether the multiplication of non square matrices(mxn) work. I believe that by changing some parameters, this would be able to be implemented. 

## Algorithm

input matrices A and B

initialize C with zeros to be the appropriate size

for i =1 to n:

sum = 0 and equates C to sum

for j = [1:n]

sum = sum + (A(ij) * B(ij)

store C(ij) = sum

output C when the loop is finished

## Approach

Before I began work on this final project, I made a check list of things to complete. This checklist made the complicated problem of matrix multiplication easier to approach. 

I first started with turning the algorithm's pseudocode into an finite state machine. I then tested the FSM to make sure that the flow of the states was as designed. After concluding that it was working as intended, I created three individual memories for matrix A, B, and C. I then initialized numbers and confirmed that multiplication with integers worked. 

After I confirmed that matrix multiplication with integers was working, I implemented fixed point numbers. I learned how to perform basic addition and multiplication with these binary values. I decided to go with the 10 int bits and 6 fractional bits as I would be able to have big numbers as well as decimal accuracy. It took some trial and error but I was able to get the fixed point operations working. This accomplished my two major goals for this project. 


## Timeline

Over 40 hours of work

Began: Nov 21

Integer multiplication works: Dec 5

Fixed point multiplication works: Dec 7

Testing and documentation begins: Dec 8

Completed: Dec 13

## Citations

https://en.wikipedia.org/wiki/Matrix_multiplication_algorithm

