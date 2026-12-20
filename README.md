# Tower of Hanoi with 3 Stacks (SWE210 Data Structures project)

A simple Tower of Hanoi game in C++ with SFML 2.6.2.
The only data structure is our own **Stack** class (array implementation). Each of the 3 pegs is one stack.
The game can be **saved to and loaded from a file** (`save.txt`).

## Files
Everything is in **one file**, `HanoiStacks/main.cpp` (242 lines):
- Lines 10-62: Part 1, the Stack class (`push`, `pop`, `top`, `empty`, `full`, `size`, `at`, `clear`)
- Lines 64-131: Part 2, game rules (`newGame`, `canMove`, `moveDisk`, `isWon`) and file I/O (`saveGame`, `loadGame`)
- Lines 133-242: Part 3, the GUI (drawing, mouse, keyboard, `main`)

## Controls
- Click a peg to pick up its top disk, click another peg to drop it
- **R** restart, **S** save, **L** load (always 3 disks)

## How the stacks are used
- Start: disks 3, 2, 1 are pushed on peg 0, so the biggest is at the bottom.
- A move = `top()` of the source, `pop()` it, `push()` it on the target.
- A move is legal only if the target is `empty()` or its `top()` is bigger.
- Win: all disks on peg 1 or peg 2 (`pegs[1].size() == diskCount || pegs[2].size() == diskCount`).
- Minimum number of moves = 2^3 - 1 = 7.

## save.txt format
```
5            <- moves
1 3          <- peg 0: size, then disks from bottom to top
1 2          <- peg 1
1 1          <- peg 2
```

## Build (Visual Studio, x64)
SFML 2.6.2 (Visual C++ 17, 64-bit) extracted to `C:\SFML\SFML-2.6.2`. Open `HanoiStacks.slnx`, choose x64, run.

---

## Use case scenario

**Users:** Students in a first Data Structures course (and their teaching assistants), plus primary/middle school students in a math or logic club.

**Where and when:** In the university computer lab during the lab session on Stacks (Chapter 3), and at home while studying for the midterm. A school math club can also use it during its weekly puzzle hour.

**The problem without the project:** Stacks are abstract. Students memorize "push, pop, top, LIFO" but cannot *see* them working. The TA draws stacks on the board, erases them and redraws them after every step, which is slow and confusing. Physical Hanoi toys are not available for every student, and they cannot save progress or count moves.

**Step by step:**
1. The TA opens the program on the projector. Three pegs appear; the left peg holds 3 disks.
2. The TA explains: "Each peg is a Stack. Only the top disk can be taken, this is `top()` and `pop()`."
3. A student clicks the left peg (the top disk lifts up, the rod turns yellow), then clicks the right peg. The disk is `push`ed there and the move counter becomes 1.
4. The student tries to put a big disk on a small one. The program refuses and shows "Not allowed!", which shows the stack rule in action.
5. The screen shows "Best: 7" (2^3 - 1) so the student can compare their moves with the optimal number.
6. The lab ends before they finish, so the student presses **S**. The 3 stacks are written into `save.txt`.
7. At home, the student opens the program and presses **L**. The stacks are read back from the file and they continue exactly where they stopped.
8. When all disks reach the middle or the right peg, "YOU WIN!" appears with the final move count.

**Result:** Students understand LIFO, push, pop and top by playing, the TA saves time explaining, and progress is kept in a file between sessions.

---

## Team task distribution
All lines are in `main.cpp`. Full line-by-line explanation: `docs/Team_Guide.pdf`.

| Member | Logic | GUI |
|---|---|---|
| Zaid | 10-30 (class, constructor, empty, full) | 223-242 (main) |
| Seif | 32-62 (push, pop, top, size, at, clear) | 171-187 (drawPegs) |
| Yassin | 64-77, 97-100 (pegs, newGame, isWon) | 189-200 (drawInfo) |
| Omar | 79-95 (canMove, moveDisk) | 133-142, 150-155, 202-214 |
| Mahmoud | 102-131 (saveGame, loadGame) | 1-8, 144-148, 157-169, 216-221 |

