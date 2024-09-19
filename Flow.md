- [Paul Morrison](https://github.com/jpaulm)  *inventor/discoverer of Flow-Based Programming (FBP)*
   - [General web site on Flow-Based Programming](https://jpaulm.github.io/fbp/)  *Everything flows*
   - [jpaulm/fbp: Flow-Based Programming (backbone repository)](https://github.com/jpaulm/fbp)
- [wiki.c2.com/?FlowBasedProgramming](https://wiki.c2.com/?FlowBasedProgramming)
- [The state of Flow-based Programming - A system brought to life](https://blog.kodigy.com/post/state-of-flow-based-programming/)
   - [Hacker News](https://news.ycombinator.com/item?id=32635336)
- [Apache Flink](https://flink.apache.org/)  *Stateful Computations over Data Streams*
- [Bitspark / What the hell is dataflow programming?](https://bitspark.de/blog/what-the-hell-is-flow-based-programming) by *Julian Matschinske*
   - *what is the purpose of programming languages?*
      - *allow humans to write programs that have to be executed on the computer*
   - *The complexity and power of software systems today could only be achieved by one brilliant approach that is characteristic to the evolution of programming languages ever since: abstraction.*
      - *Abstraction is the concept of hiding unneeded details.*
      - *true task of programming languages — hide details of implementation so that you can focus on what matters*
   - *part of imperative programming:*
      - *sequencing of instructions*
      - *unconditional and conditional jumps*
   - *Von-Neumann computer*
      - *Simply speaking, it has a global memory consisting of billions of single cells and a processing unit. When we assign values to a variable, the Von-Neumann computer will write this value into a memory cell and remember what memory cell is linked with the variable. When adding two variables, the computer has to look up the variable values from these cells, calculate the sum, and write it back into another cell.*
   - *functional programming paradigm*
      - *functions in a mathematical sense*
      - *They cannot change the state of our program like reading from or writing to a global variable in the memory.*
      - *All they can do is take the values we give them and return a value.*
      - *possibility of treating functions as values*
         - *How can a function be a value? But what is a function after all? It is a mapping from one value to another — just like a map! And a map is… right, a piece of data and hence something that can be treated as a value.*
      - *freedom of unintended side-effects and unpredictable behavior*
      - *The order of statements in functional programming is not equivalent with the order of execution on the machine.*
   - *flow-based programming*
      - *The flow-based paradigm tries to have a natural way of abstracting logic and an obvious way of visualizing each of its elements.*
      - *Unlike imperative programming, FBP does not operate on a global memory. In that regard it is very similar to functional programming. But unlike functional programming, the order of its elements is important and has a meaning.*
      - *Abstraction in FBP is achieved by packaging several operators together into one new operator. What you get is a more powerful piece of logic that you can use in your programs or share with others. The more you abstract the operators the closer you get to the software architectural view of your program. That’s right! You don’t need to grab a pencil and draw the software architecture to get an understanding how your program works — it is already there!*
- [FutureOfCoding.org / Advances in Dataflow Programming Languages](https://futureofcoding.org/notes/dataflow/advances-in-dataflow-programming-langauges.html)
   - *Many of the original dataflow langauges, particularly in academia, were designed to take advantage of the new hardware by making data dependencies explicit.*
   - *dataflow and von Neumann techniques were not mutually exclusive and irreconcilable concepts, but simply the two extremes of a continuum of possible computer architectures*
      - *Fine-grained dataflow could now be seen as a multithreaded architecture in which each machine-level instruction was executed in a thread on its own.*
      - *von Neumann architectures could now be regarded as a multithreaded architecture in which there was only one thread—the program itself*
   - *freedom from side effects*
   - *locality of effect*
   - *data dependencies equivalent to scheduling*
   - *single assignment of variables*
   - *unusual notation for iterations*
   - *lack of history sensitivity in procedures*
   - *J Paul Morrison’s flow-based programming is “reminiscent of dataflow” programming but does not obey the dataflow firing rules.*
      - *flow-based programming using dataflow semantics, particually a visual directed graph, for the control flow of a program, but that much of the computation happens inside nodes in traditional imperitive code* 

# Wikipedia

- [Flow-based programming](https://en.wikipedia.org/wiki/Flow-based_programming)
- [Dataflow programming](https://en.wikipedia.org/wiki/Dataflow_programming)
   - [Languages](https://en.wikipedia.org/wiki/Dataflow_programming#Languages)
- [Анализ потока управления](https://ru.wikipedia.org/wiki/%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7_%D0%BF%D0%BE%D1%82%D0%BE%D0%BA%D0%B0_%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F)
- [Граф потока управления](https://ru.wikipedia.org/wiki/%D0%93%D1%80%D0%B0%D1%84_%D0%BF%D0%BE%D1%82%D0%BE%D0%BA%D0%B0_%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F)
- [Категория:Управление потоком](https://ru.wikipedia.org/wiki/%D0%9A%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D1%8F:%D0%A3%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5_%D0%BF%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BC)
- [Поток работ](https://ru.wikipedia.org/wiki/%D0%9F%D0%BE%D1%82%D0%BE%D0%BA_%D1%80%D0%B0%D0%B1%D0%BE%D1%82)
- [Information flow (information theory)](https://en.wikipedia.org/wiki/Information_flow_(information_theory))
- [Apache Flink](https://en.wikipedia.org/wiki/Apache_Flink)  *executes arbitrary dataflow programs in a data-parallel and pipelined (hence task parallel) manner.*
- [Yet Another Workflow Language (YAWL)](https://en.wikipedia.org/wiki/YAWL)  *is a workflow language based on workflow patterns.*
- [Workflow pattern](https://en.wikipedia.org/wiki/Workflow_pattern)  *is a specialized form of design pattern as defined in the area of software engineering or business process engineering.*
- [Data dependency](https://en.wikipedia.org/wiki/Data_dependency)  *is a situation in which a program statement (instruction) refers to the data of a preceding statement.*
   - *A Flow dependency, also known as a data dependency or true dependency or read-after-write (RAW), occurs when an instruction depends on the result of a previous instruction: also known as name dependency*
   - [Зависимость данных](https://ru.wikipedia.org/wiki/%D0%97%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D1%8C_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
- [Dependence analysis](https://en.wikipedia.org/wiki/Dependence_analysis)  *produces execution-order constraints between statements/instructions.*
   - *there are two classes of dependencies--control dependencies and data dependencies*
   - *Dependence analysis determines whether it is safe to reorder or parallelize statements.*
- [Node-RED](https://en.wikipedia.org/wiki/Node-RED)  *is a flow-based development tool for visual programming developed originally by IBM for wiring together hardware devices, APIs and online services as part of the Internet of Things.*

# GitHub

- [cross-platform/dspatch: The Refreshingly Simple Cross-Platform C++ Dataflow / Pipelining / Stream Processing / Reactive Programming Framework](https://github.com/cross-platform/dspatch)
- [ideos/gloe](https://github.com/ideos/gloe)  *A general-purpose library designed to guide developers in expressing their code as a flow.*

# Stack Exchange

- Stack Overflow
   - [Dataflow Programming Languages](https://stackoverflow.com/questions/461796/dataflow-programming-languages)
   - [c++ - Dataflow Programming - Patterns and Frameworks](https://stackoverflow.com/questions/71979/dataflow-programming-patterns-and-frameworks)
   - [clojure - Has anyone used dataflow programming in a real project with a mainstream language?](https://stackoverflow.com/questions/4565995/has-anyone-used-dataflow-programming-in-a-real-project-with-a-mainstream-languag)
