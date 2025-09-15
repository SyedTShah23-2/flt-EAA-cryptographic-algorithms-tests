Modular Arithmetic and Inverse Computation in C

This project implements modular reduction and multiplicative inverse operations in C using multiple algorithms. It also validates correctness against a provided test bank file.

📌 Features

Modular reduction functions

modp1(a) → Computes a mod (2^17 - 1) efficiently using bit operations.

modp2(a) → Computes a mod (2^26 * 5 - 5) using folding and reduction.

modb(a) → Computes a mod (2^16) using bitwise AND.

Multiplicative inverse functions

FLT(a) → Uses Fermat’s Little Theorem to compute modular inverse under prime modulus p1.

EEA(a) → Uses the Extended Euclidean Algorithm to compute modular inverse under prime modulus p1.

Validation

Compares outputs against expected results from assignment_1_bank (a binary test bank file).

Prints mismatches if any occur, otherwise confirms success with bank_passed = 1.

📂 File Requirements

Main source file:
assignment_1.c (or equivalent)

Test bank file:
assignment_1_bank (must be in the same directory when running the program)

🛠️ Compilation

To compile using gcc:

gcc -o assignment_1 assignment_1.c


For extra warnings and debugging:

gcc -Wall -Wextra -O2 -o assignment_1 assignment_1.c

▶️ Execution

Run the program:

./assignment_1


Expected sample output:

###############################
Exercise 1:
###############################
a modulo p1 = 1fee
a modulo p2 = 3e
a modulo b = ffee
###############################

###############################
Exercise 2:
###############################
Multiplication inverse of 51 using FLT = 1f5f5
Multiplication inverse of 51 using EEA = 1f5f5
###############################

###############################
Test Bank:
###############################
bank_passed = 1

📖 Implementation Notes

Modular Reduction (modp1, modp2, modb)

Uses bit manipulation instead of % for efficiency.

Repeatedly folds upper and lower parts of the number until it fits within modulus bounds.

Inverse via Fermat’s Little Theorem (FLT)

Relies on property:

a^(p-1) ≡ 1 (mod p)
=> a^(p-2) ≡ a^(-1) (mod p)


Implements modular exponentiation through repeated multiplication and reduction.

Inverse via Extended Euclidean Algorithm (EEA)

Uses the iterative Euclidean process to find coefficients satisfying:

ax + by = gcd(a, b)


Ensures correct normalization into [0, p-1].

Test Bank Validation

Reads pairs of (input, expected_result) values from assignment_1_bank.

Tests all modular reduction and inverse functions.

Halts on the first failure with detailed mismatch output.

✅ Summary: This program demonstrates efficient modular arithmetic and modular inverse computation in C, tested against a supplied bank of values to ensure correctness.
