# Runoff Voting System (Instant-Runoff Election)

This program implements a **Runoff Voting** system, also known as **Instant-Runoff Voting**, as introduced in the CS50 course.

## 📌 Overview
In this voting system, each voter ranks the candidates in order of preference. The program repeatedly simulates rounds of voting until a winner is determined.

## 📝 How It Works

1. Each voter ranks all candidates (1st choice, 2nd choice, etc.).
2. In each round:
   - Every voter gives their vote to the **highest-ranked non-eliminated** candidate.
3. If a candidate earns **more than 50%** of the total votes, they win.
4. If no candidate wins:
   - The candidate(s) with the fewest votes are **eliminated**.
   - Votes for eliminated candidates are transferred to the next preferred candidate in each voter’s list.
5. The process repeats until:
   - A candidate wins, or  
   - All remaining candidates are tied (all are printed as winners).

## 📂 File Description
- `runoff.c` — The complete implementation of the runoff voting algorithm.

## 🛠 Features
- Supports up to 100 voters.
- Supports up to 9 candidates.
- Handles preference ranking for each voter.
- Automatically eliminates candidates with the fewest votes.
- Detects ties among remaining candidates.

## 🚀 How to Run

Compile:
make runoff

Run the program:
./runoff Alice Bob Charlie



Sample input:
Number of voters: 3
Rank 1: Alice
Rank 2: Bob
Rank 3: Charlie

Rank 1: Bob
Rank 2: Alice
Rank 3: Charlie

Rank 1: Bob
Rank 2: Charlie
Rank 3: Alice

makefile
Copy code

Output:
Bob

OMAR  ALMUGHAWISH 
