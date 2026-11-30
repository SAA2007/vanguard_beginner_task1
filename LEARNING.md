# GuessQuest Learning Notes

## 1. What does CMake do, and how is it different from a compiler?
CMake does not compile C++ code itself. It reads `CMakeLists.txt` to see which source files and header folders belong to the project, then generates build files for my system. The compiler then turns the `.cpp` files into machine code. My first error (`Cannot find source file: src/games.cpp`) came from CMake before the compiler even started.

## 2. How do `git add`, `git commit` and `git push` differ?
`git add` stages the changes I want to include in my next snapshot. `git commit` saves those staged changes to my local repository history. `git push` uploads my local commits to my fork on GitHub (`origin`) so I can open a pull request.

## 3. Why did the conflict happen, and how did you resolve it?
Both `feature/limited-attempts` and `feature/hints` changed the same lines at the bottom of `src/game.cpp` after a wrong guess. When I merged `main` into `feature/hints`, Git added conflict markers. I kept the `attemptsRemaining` countdown and loss check first, replaced `"Try again!"` with the `"Too low!"` and `"Too high!"` check, removed the markers, and committed the merge.

## 4. Which error took longest to understand, and what did you learn?
The linking error for `randomNumber` took the longest to understand. After I added `target_include_directories`, `game.cpp` compiled fine, so I was confused why the build still failed. I learned that `game.h` only declares `randomNumber`, while its actual code is in `src/random.cpp`, which also had to be listed in `add_executable`.
