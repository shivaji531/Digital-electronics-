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





Sum=A+B=ÁB+AB'
Carry=A•B 
Result= 2(A•B)+(A+B)


The Simulation: https://circuitverse.org/users/489699/projects/1-bit-half-adder-b93cfe25-1091-4865-89f6-038875498846/simulator/embed
































Project #2.
 Title: Design and verification of a 1-bit full adder. 

Objective: Design and verification of a 1-bit full adder.

Components used: 3 digital toggle switches, 
                 2 2-input XOR gates, 
                 2 2-input AND gates, 
                 1 2-input OR gate, 
                 2 digital LEDs. 


Theory: As of Project 1, if two inputs are high state 1, it carries A.B. Now, an OR gate outputs a high state 1 if at least one of its inputs is high. It only outputs 0 when all inputs are low.  
In a full adder, the OR gate combines the carry generated from the first addition, that is A+B, with carry generated from the second addition A+B+Cin. Since both half adders can never produce a carry simultaneously, an OR gate cleanly routes any generated carries to Cin. 



Sum=A+B+C=A'B'C+AB'C'+A'BC'
Carry=(A•B)+(Cin•(A+B))
                            Result=2(carry)+(sum)



The simulation: https://circuitverse.org/users/489699/projects/1-bit-full-adder-ce4d098c-c923-4f4f-ad0d-f07a0874a116/simulator/embed
























Project #3

 Title: 4-Bit Ripple Carry Adder.


 Components Used: 8-digit toggle switches (A0,A1,A2,A3,B0,B1,B2,B3),
                  1-digit ground switch,
                  4 1-bit full adder {sub-circuits}, 
                  5 digital output terminals (S0,S1,S2,S3,Cout).



 Theory: A multi-bit adder processes binary numbers bit by bit from the least significant bit (LSB) to the most significant bit (MSP), that is 0 to 15. 



Observation:(The Ripple Effect) The carry bit must sequentially ripple through each full adder. The most significant sum bit (S3) and final carry out settle to their correct values.






The simulation: https://circuitverse.org/users/489699/projects/4-bit-full-adder-1508d97a-9cc4-4b90-aa9b-b962eaa2be02/simulator/embed
























Project #4

Title: Digital 4-Bit Adder-Subtractor.

 Components Required: One input switch (Mode M),
                      Eight input switches(A0,A1,A2,A3)(B0,B1,B2,B3) ,
                      Four input XOR gates,
                      One 4-bit full adder (sub-circuit),
                      Five output bulbs(S0,S1,S2,S3)

Theory: (Can't explain in words therefore check out my video)
