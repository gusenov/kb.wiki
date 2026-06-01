# Curriculum, roadmaps

- [roadmap.sh/shell-bash](https://roadmap.sh/shell-bash)

# misc.

- **[bash Idioms. Write Powerful, Flexible, Readable Shell Scripts](https://www.oreilly.com/library/view/bash-idioms/9781492094746/)** by *Carl Albing and JP Vossen* - 200 pages
- [Effective Shell](https://dwmkerr.github.io/effective-shell/)
- [Amber](https://amber-lang.com/)  *The Programming Language compiled to Bash.*
   - SecurityLab.ru / [Amber: ваша новая суперсила в мире непонятных bash-скриптов](https://www.securitylab.ru/news/549212.php)
- freeCodeCamp.org / [Bash Array – How to Declare an Array of Strings in a Bash Script](https://www.freecodecamp.org/news/bash-array-how-to-declare-an-array-of-strings-in-a-bash-script/)
- exercism / [Bash](https://exercism.org/tracks/bash)

# Wikipedia

- [Shebang (Unix)](https://en.wikipedia.org/wiki/Shebang_(Unix))

# LOLZ

- [This second form (```function_name () { command... }```) will cheer the hearts of C programmers.](https://tldp.org/LDP/abs/html/functions.html)

## Pipelines

Dr. Donald Knuth, the legendary computer scientist and Stanford University Professor was asked to write a program that:

- Reads a text file and determines n frequently used words
- Prints out a sorted list of words along with their frequencies

Knuth's solution was a ten-page Pascal program! 
[Doug McIlroy](https://en.wikipedia.org/wiki/Douglas_McIlroy) realized the same with just the following shell script:

```tr -cs A-Za-z ' n ' | tr A-Z a-z | sor t | uniq -c | sort -rn | sed ${1}q```

So much for the power of command composition.
