# Itransition internship tasks

Tasks I solved during the selection for the Itransition internship in 2024. Node.js, no frameworks.

## Task 3. A fair game with HMAC

A console game like rock-paper-scissors, but with any odd number of moves (3 or more).

The point of the task is to prove the computer doesn't cheat. Before you choose, the computer picks its move, generates a random 256-bit key and shows you only the HMAC-SHA256 of its move. After your move it reveals the key, so you can check the HMAC yourself and see that the computer didn't change its move after seeing yours.

Also inside: argument validation (at least 3 moves, an odd number, no duplicates) and a help table showing which move beats which (enter `?`).

```bash
npm install
node tasks/task3/main.js rock paper scissors lizard Spock
```

## Task 2. SHA3-256 of 256 files

Calculates SHA3-256 for each of 256 files, sorts the hashes, joins them, adds an email and hashes the result again. The script compares it with the expected value. The 256 input files came with the assignment and aren't in the repository.

## Longest common substring

`tasks/lcs.js` finds the longest substring shared by all strings passed as arguments.

```bash
node tasks/lcs.js abcdef xbcdy zbcdq
```
