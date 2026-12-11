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



⚡ Digital Electronics Projects


🔹 Project 01: Design and Verification of a 1-Bit Half Adder

• Objective: Arithmetic addition using binary logic.
• Components Used:
	• Two digital toggle switches (Inputs A & B)
	• One 2-input XOR gate
	• One 2-input AND gate
	• Two digital output LEDs (Sum and Carry)

📖 Theory

• XOR Gate (Exclusive OR): Outputs a high state (1) only when inputs are distinct (0, 1 or 1, 0). If both inputs are identical, it outputs 0. In binary arithmetic, this produces the Sum bit.
• AND Gate: Outputs a high state (1) only when both inputs are simultaneously high (1, 1). In binary arithmetic, this detects an overflow or Carry bit when 1 + 1 is calculated.

📊 Observation (Truth Table)


Input 1 (A)	Input 2 (B)	Sum (Output 1)	Carry (Output 2)	Binary Arithmetic
0
	0	0	0	0 + 0 = 00
1
	0	1	0	1 + 0 = 01
0
	1	1	0	0 + 1 = 01
1
	1	0	1	1 + 1 = 10


🧮 Boolean Equations

• Sum: \(S = A \oplus B = \bar{A}B + A\bar{B}\)
• Carry: \(C = A \cdot B\)
• Decimal Result: \(\text{Result} = 2(A \cdot B) + (A \oplus B)\)

🔴 Live Interactive Simulation

👉 Click here to run and test the 1-Bit Half Adder live on CircuitVerse
