# Digital-electronics-





Project #1


 Title: Design and Verification of a 1-bit Half Adder. 
Objective: Arithmetic adding through binary language. 
Components Used: Two digital toggle switches,
                 one 2-input XOR gate, 
                 one 2-input AND gate,
                 two digital output LED (named sum and carry). 

Theory: An XOR gate (exclusive OR gate) outputs a high state (1) if and only if inputs are distinct from one another. If both inputs are identical (both 0 or both 1), the XOR gate outputs a low state(0). In arithmetic, this provides the unit place sum (a + b). 

An AND gate outputs a high state (1) only when all inputs are simultaneously high (1). In arithmetic, this detects an overflow or carry out (a.b) when 1 + 1 is calculated.

Observation:
              input1.    input2.     Sum(output1).    Carry(output2).   Arithmetic 
                0.         0.            0.              0.                0+0
                1.         0.            1.              0.                0+1
                0.         1.            1.              0.                1+0
                1.         1.            0.              1.                1+1


Sum=A+B=ÁB+AB'
Carry=A•B 
Result= 2(A•B)+(A+B)


The Simulation: https://circuitverse.org/users/489699/projects/1-bit-half-adder-b93cfe25-1091-4865-89f6-038875498846/simulator/embed