# misc.

- A [compiler](https://en.wikipedia.org/wiki/Compiler) and an [interpreter](https://en.wikipedia.org/wiki/Interpreter_(computing)) usually consist of two parts:
   - a [lexical analyzer](https://en.wikipedia.org/wiki/Lexical_analysis)
   - and a [parser](https://en.wikipedia.org/wiki/Parsing#Computer_languages).
      - [Wikipedia / Comparison of parser generators](https://en.wikipedia.org/wiki/Comparison_of_parser_generators)
      - Usually the language to be parsed conforms to the rules of some grammar.
         - [This is Grammar For Robots. What? Why? 🤖](https://youtu.be/rSPwOeX46UA)
- [**Your Program as a Transpiler: Applying Compiler Design to Everyday Programming** by *Edoardo Vacchi*](https://www.infoq.com/presentations/transpiler-compiler-design/)
   - YouTube
      - [Devoxx](https://youtu.be/x-xTDfyMZCI)
      - [InfoQ Brasil](https://youtu.be/BUrY6On1SxM)
- [wiki.c2.com/?TranslatorPattern](https://wiki.c2.com/?TranslatorPattern)
- [Programming Utilities Guide](https://docs.oracle.com/cd/E19504-01/802-5880/index.html)
   - [Lexical Analysis](https://docs.oracle.com/cd/E19504-01/802-5880/6i9k05dgg/index.html)
   - [yacc -- A Compiler Compiler](https://docs.oracle.com/cd/E19504-01/802-5880/6i9k05dgt/index.html)
   - [m4 Macro Processor](https://docs.oracle.com/cd/E19504-01/802-5880/6i9k05di4/index.html)
- [Grammar: The language of languages (BNF, EBNF, ABNF and more)](https://matt.might.net/articles/grammars-bnf-ebnf/)
- [GCC MELT](https://web.archive.org/web/20180326182201/http://gcc-melt.org/)  *is a high-level domain specific language for extending or customizing the Gnu Compiler Collection (i.e. gcc, g++, gfortran, gnat, gccgo, gobjc, ...).*
   - [bstarynk/bismon: persistent monitor (for static source code analysis, GCC based)](https://github.com/bstarynk/bismon)  *might later become a successor to GCC MELT*
- [You should make a new programming language](https://ntietz.com/blog/you-should-make-a-new-terrible-programming-language/)
   - Хабр / [Вам следует написать новый (ужасный) язык программирования](https://habr.com/ru/companies/ruvds/articles/835974/)
- LinkedIn / [Graphs are fundamental in compilers](https://www.linkedin.com/posts/compilers-lab_graph-compiler-theory-activity-7319048830363037696-4_MP/)
   - *Almost every major stage of a modern compiler leverages graph algorithms: control flow graphs, data flow analyses, register allocation, dependence graphs...*
- [rui314/chibicc](https://github.com/rui314/chibicc)  *A small C compiler*
- The Chip Letter / [Compiler Explorer](https://thechipletter.substack.com/p/compiler-explorer) by *Babbage*
   - Хабр / [Compiler Explorer — уникальный проект для исследования компилируемого кода](https://habr.com/ru/companies/ruvds/articles/815675/)
- [Programming Language Design and Implementation Stack Exchange](https://langdev.stackexchange.com/)
   - [parsing - Why do compilers typically convert code into abstract syntax/parse trees before the final product?](https://langdev.stackexchange.com/questions/3662/why-do-compilers-typically-convert-code-into-abstract-syntax-parse-trees-before)
- [gingerBill/titania](https://github.com/gingerBill/titania)  *This is designed to be a language to teach compiler development with.*
- [CraftingInterpreters.com](https://craftinginterpreters.com/) by *Robert Nystrom*
- [ghaiklor/awesome-internals](https://github.com/ghaiklor/awesome-internals)
   - [awesome-internals](https://ghaiklor.github.io/awesome-internals/#interpreterscompilers)
- BBC
   - [Compilers, interpreters and assemblers](https://www.bbc.co.uk/bitesize/guides/zmthsrd/revision/2)
   - [How interpreters and compilers differ in how they translate](https://www.bbc.co.uk/bitesize/guides/zkcck2p/revision/3)

# Books

- **Compilers: Principles, Techniques, and Tools** by *Alfred V. Aho, Monica S. Lam, Ravi Sethi, and Jeffrey D. Ullman*
   - [Wiki](https://en.wikipedia.org/wiki/Compilers:_Principles,_Techniques,_and_Tools)
      - [Вики](https://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%82%D0%BE%D1%80%D1%8B:_%D0%BF%D1%80%D0%B8%D0%BD%D1%86%D0%B8%D0%BF%D1%8B,_%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D0%B8_%D0%B8_%D0%B8%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B)
   - [Compilers: Principles, Techniques, and Tools (commonly known as the Dragon Book)](https://suif.stanford.edu/dragonbook/)
- [**Implementing a Custom Language** by *Vassili Kaplan*](https://www.syncfusion.com/succinctly-free-ebooks/implementing-a-custom-language/)
- [**flex & bison** by *John Levine*](https://www.oreilly.com/library/view/flex-bison/9780596805418/)
- [**Language Implementation Patterns: Create Your Own Domain-Specific and General Programming Languages** by *Terence Parr*](https://pragprog.com/titles/tpdsl/language-implementation-patterns/)
- [**The Definitive ANTLR 4 Reference**](https://pragprog.com/titles/tpantlr2/the-definitive-antlr-4-reference/) by *Terence Parr* - 328 pages
- [**Build Your Own Programming Language. A programmer's guide to designing compilers, interpreters, and DSLs for solving modern computing problems**](https://www.packtpub.com/product/build-your-own-programming-language/9781800204805) by *Clinton L. Jeffery* - 494 pages
- Modern Compiler Implementation in
   - [ML](https://www.cs.princeton.edu/~appel/modern/ml/)
   - [Java](https://www.cs.princeton.edu/~appel/modern/java/)
   - [C](https://www.cs.princeton.edu/~appel/modern/c/)
- [IUCompilerCourse/Essentials-of-Compilation](https://github.com/IUCompilerCourse/Essentials-of-Compilation)  *A book about compiling Racket and Python to x86-64 assembly*

# LLVM

- [Clang](https://clang.llvm.org/)  *a C language family frontend for LLVM*
   - [JSON Compilation Database](https://clang.llvm.org/docs/JSONCompilationDatabase.html)  *[Один из способов представления структуры C++ проекта. Это файл, в котором записаны параметры компиляции, необходимые для создания объектных файлов из исходного кода проекта. Обычно он имеет имя 'compile_commands.json'. База данных компиляции в JSON-формате состоит из массива "командных объектов", где каждый объект определяет один из способов компиляции единицы трансляции в проекте. Файл 'compile_commands.json' может использоваться для компиляции проекта или для анализа сторонними утилитами.](https://pvs-studio.ru/ru/docs/manual/6557/)*
   - [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
   - [Clang-Tidy Checks](https://clang.llvm.org/extra/clang-tidy/checks/list.html)
      - [modernize-return-braced-init-list](https://clang.llvm.org/extra/clang-tidy/checks/modernize/return-braced-init-list.html)
- [clangd](https://clangd.llvm.org/)  *understands your C++ code and adds smart features to your editor: code completion, compile errors, go-to-definition and more.*
- [Clang Static Analyzer](https://clang-analyzer.llvm.org/)
- [documentation](https://llvm.org/docs/)
   - XRay
      - [XRay Instrumentation](https://llvm.org/docs/XRay.html)
      - [XRay Flight Data Recorder Trace Format](https://llvm.org/docs/XRayFDRFormat.html)
      - [Debugging with XRay](https://llvm.org/docs/XRayExample.html)
- [MLIR](https://mlir.llvm.org/)  *Multi-Level IR Compiler Framework*
   - [Dialects](https://mlir.llvm.org/docs/Dialects/)
- YouTube / [LLVM](https://www.youtube.com/@LLVMPROJ) / [“XRay in LLVM: Function Call Tracing and Analysis”](https://www.youtube.com/watch?v=jyL-__zOGcU) by *D. Michael*
- [reviews.llvm.org](https://reviews.llvm.org/)
- [Google Группы / LLVM Development](https://groups.google.com/g/llvm-dev/)
   - [[llvm-dev] How to dynamically turn on/off XRay tracing?](https://groups.google.com/g/llvm-dev/c/UVjY5_G1nhs)
- **LLVM Techniques, Tips, and Best Practices Clang and Middle-End Libraries. Design powerful and reliable compilers using the latest libraries and tools from LLVM** by *Min-Yih Hsu*
- **[Learn LLVM 12](https://www.packtpub.com/product/learn-llvm-12/9781839213502)** by *Kai Nacke* - 392 pages
   - Chapter 11: Debugging Using LLVM Tools
      - [Performance profiling with XRay](https://subscription.packtpub.com/book/cloud-and-networking/9781839213502/14/ch14lvl1sec77/performance-profiling-with-xray)
- [learn-llvm/awesome-llvm](https://github.com/learn-llvm/awesome-llvm)  *A curated list of awesome LLVM (including Clang, etc) related resources.*
- axic / [FRONTENDS.md](https://gist.github.com/axic/62d66fb9d8bccca6cc48fa9841db9241)  *LLVM Frontends*
- [A Complete Guide to LLVM for Programming Language Creators](https://mukulrathi.com/create-your-own-programming-language/llvm-ir-cpp-api-tutorial/)
   - [Hacker News](https://news.ycombinator.com/item?id=25539797)
- Хабр / [Я написал компилятор на C++ при помощи LLVM](https://habr.com/ru/articles/986218/)

# Courses

- Carnegie Mellon University
   - [15-411 Compiler Design](https://www.cs.cmu.edu/afs/cs/academic/class/15411-f21/www/)
- [Udacity / Intro to Computer Science](https://classroom.udacity.com/courses/cs101)
  - [Lesson 1. How Get Started](https://classroom.udacity.com/courses/cs101/lessons/48299949/concepts/last-viewed)
    - [10. Grammar](https://classroom.udacity.com/courses/cs101/lessons/48299949/concepts/487192400923)
    - [11. Backus Naur Form](https://classroom.udacity.com/courses/cs101/lessons/48299949/concepts/487134810923)
    - [12. Backus Naur Quiz ](https://classroom.udacity.com/courses/cs101/lessons/48299949/concepts/483118380923)
    - [13. Python Expressions](https://classroom.udacity.com/courses/cs101/lessons/48299949/concepts/487043110923)

# Community

- [Хабр / Компиляторы](https://habr.com/ru/hub/compilers/)

# Wikipedia

- [Category:Compiler construction](https://en.wikipedia.org/wiki/Category:Compiler_construction)
- [Binary-code compatibility](https://en.wikipedia.org/wiki/Binary-code_compatibility)
- [Template:Application binary interface](https://en.wikipedia.org/wiki/Template:Application_binary_interface)
- [Категория:Теория компиляторов](https://ru.wikipedia.org/wiki/%D0%9A%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D1%8F:%D0%A2%D0%B5%D0%BE%D1%80%D0%B8%D1%8F_%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%82%D0%BE%D1%80%D0%BE%D0%B2)
- [Категория:Технологии компиляторов](https://ru.wikipedia.org/wiki/%D0%9A%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D1%8F:%D0%A2%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D0%B8_%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%82%D0%BE%D1%80%D0%BE%D0%B2)
- [AOT-компиляция](https://ru.wikipedia.org/wiki/AOT-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F)
- [JIT-компиляция](https://ru.wikipedia.org/wiki/JIT-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F)
- [Syntax diagram](https://en.wikipedia.org/wiki/Syntax_diagram)
- [Abstract syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree)
- [Template:Formal languages and grammars](https://en.wikipedia.org/wiki/Template:Formal_languages_and_grammars)
- [Formal grammar](https://en.wikipedia.org/wiki/Formal_grammar)
- [Template:Metasyntax notations](https://en.wikipedia.org/wiki/Template:Metasyntax_notations)
- [Backus–Naur form](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form)
   - [Форма Бэкуса — Наура](https://ru.wikipedia.org/wiki/%D0%A4%D0%BE%D1%80%D0%BC%D0%B0_%D0%91%D1%8D%D0%BA%D1%83%D1%81%D0%B0_%E2%80%94_%D0%9D%D0%B0%D1%83%D1%80%D0%B0)
- [Extended Backus–Naur form](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form)
   - [Расширенная форма Бэкуса — Наура](https://ru.wikipedia.org/wiki/%D0%A0%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D0%B0%D1%8F_%D1%84%D0%BE%D1%80%D0%BC%D0%B0_%D0%91%D1%8D%D0%BA%D1%83%D1%81%D0%B0_%E2%80%94_%D0%9D%D0%B0%D1%83%D1%80%D0%B0)
- [Категория:Синтаксический анализ](https://ru.wikipedia.org/wiki/%D0%9A%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D1%8F:%D0%A1%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9_%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7)
- [Static single-assignment form (SSA form)](https://en.wikipedia.org/wiki/Static_single-assignment_form)  *is a property of an intermediate representation (IR) that requires each variable to be assigned exactly once and defined before it is used.*
- [Tombstone diagram](https://en.wikipedia.org/wiki/Tombstone_diagram)  *consist of a set of “puzzle pieces” representing compilers and other related language processing programs.*
- [Template:Executables](https://en.wikipedia.org/wiki/Template:Executables)
- [Mach-O](https://en.wikipedia.org/wiki/Mach-O)  *short for Mach object file format, is a file format for executables, object code, shared libraries, dynamically loaded code, and core dumps. It was developed to replace the a.out format.*
- [Binary File Descriptor library](https://en.wikipedia.org/wiki/Binary_File_Descriptor_library)  *mechanism for the portable manipulation of object files in a variety of formats.*
- [Бутстрэппинг (значения)](https://ru.wikipedia.org/wiki/%D0%91%D1%83%D1%82%D1%81%D1%82%D1%80%D1%8D%D0%BF%D0%BF%D0%B8%D0%BD%D0%B3_(%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D1%8F))
- [Bootstrapping (compilers)](https://en.wikipedia.org/wiki/Bootstrapping_(compilers))
   - [Раскрутка компилятора](https://ru.wikipedia.org/wiki/%D0%A0%D0%B0%D1%81%D0%BA%D1%80%D1%83%D1%82%D0%BA%D0%B0_%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%82%D0%BE%D1%80%D0%B0)
- [Cross compiler](https://en.wikipedia.org/wiki/Cross_compiler)  *is a compiler capable of creating executable code for a platform other than the one on which the compiler is running.*
   - [Кросс-компилятор](https://ru.wikipedia.org/wiki/%D0%9A%D1%80%D0%BE%D1%81%D1%81-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%82%D0%BE%D1%80)  *компилятор, производящий исполняемый код для платформы, отличной от той, на которой исполняется сам кросс-компилятор.*
- [Data dependency](https://en.wikipedia.org/wiki/Data_dependency)  *is a situation in which a program statement (instruction) refers to the data of a preceding statement.*
- [Reaching definition](https://en.wikipedia.org/wiki/Reaching_definition)  *for a given instruction is an earlier instruction whose target variable can reach (be assigned to) the given one without an intervening assignment*
- [Dead-code elimination](https://en.wikipedia.org/wiki/Dead-code_elimination)  *is a compiler optimization to remove dead code (code that does not affect the program results).*
- [Source-to-source compiler](https://en.wikipedia.org/wiki/Source-to-source_compiler)  *is a type of translator that takes the source code of a program written in a programming language as its input and produces an equivalent source code in the same or a different programming language.*
- [Category:Free compilers and interpreters](https://en.wikipedia.org/wiki/Category:Free_compilers_and_interpreters)
- [MLIR (software)](https://en.wikipedia.org/wiki/MLIR_(software))  *is a framework for compiler development. The project belongs to the LLVM ecosystem and aims to abstract intermediate representations through the concept of dialects.*

# Grammars

- [From Object Algebras to Attribute Grammars](https://www.informatik.uni-marburg.de/~rendel/oa2ag/rendel14object.pdf)
   - [Slides](https://ps.informatik.uni-tuebingen.de/2014/10/23/presentation-at-oopsla/slides.pdf)

# Python

- [Python Documentation](https://docs.python.org/)
   - [The Python Standard Library](https://docs.python.org/3/library/)
      - [Python Language Services](https://docs.python.org/3/library/language.html)
         - [ast — Abstract Syntax Trees](https://docs.python.org/library/ast.html)

# Go

- zupzup
   - [Basic AST Traversal](https://zupzup.org/go-ast-traversal/)
   - [Basic AST Manipulation](https://www.zupzup.org/ast-manipulation-go/)

# Object Algebras

- [From Object Algebras to Finally Tagless Interpreters](https://web.archive.org/web/20230525084828/https://oleksandrmanzyuk.wordpress.com/2014/06/18/from-object-algebras-to-finally-tagless-interpreters-2/) by *Oleksandr Manzyuk*
   - [slides](https://web.archive.org/web/20181207135940/http://kievfprog.net/talks/oleksandr-manzyuk.pdf)
   - [r/ProgrammingLanguages](https://www.reddit.com/r/ProgrammingLanguages/comments/7w7ew3/from_object_algebras_to_finally_tagless/)
- [Modular Interpreters for the Masses: Implicit Context Propagation using Object Algebras](https://pure.rug.nl/ws/portalfiles/portal/121025855/2814204.2814209.pdf) by *Inostroza, Pablo; van der Storm, Tijs*
- [Extensible Language Implementation with Object Algebras (Short Paper)](https://homepages.cwi.nl/~storm/publications/eli-oalg-gpce14.pdf) by *Maria Gouseti, Chiel Peters, Tijs van der Storm*
- [Evolving Languages with Object Algebras](https://inria.hal.science/hal-01110869) by *Pablo Inostroza, Tijs van Der Storm*

# AI

- Anthropic / [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler)
   - Хабр / [Claude Opus 4.6 написал свой полнофункциональный C-компилятор с нуля на языке Rust](https://habr.com/ru/news/993836/)
   - [The Most Expensive Crappy Toy Compiler Ever Built?](https://www.linkedin.com/posts/alrikvidstrom_the-most-expensive-crappy-toy-compiler-ever-share-7425963353996443648-E9Ep)
