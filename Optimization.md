# misc.

- [Denis Bakhvalov | Performance explained easy](https://easyperf.net/)
   - [Book: "Performance Analysis and Tuning on Modern CPUs"](https://book.easyperf.net/perf_book)
- [The Mature Optimization Handbook (Carlos Bueno, Facebook’s Performance team)](https://carlos.bueno.org/optimization/)
- [wiki.c2.com/?PrematureOptimization](https://wiki.c2.com/?PrematureOptimization)
- [Software optimization resources](https://www.agner.org/optimize/)
- Building a Continuous Profiler
   - [Part 1: An Intro to App Profiling](https://blog.px.dev/cpu-profiling/)
   - [Part 2: A Simple eBPF-Based Profiler](https://blog.px.dev/cpu-profiling-2)
   - [Part 3: Optimizing for Prod Systems](https://blog.px.dev/cpu-profiling-3)
- ByteByteGo / [What are the top 𝐜𝐚𝐜𝐡𝐞 strategies?](https://www.linkedin.com/posts/bytebytego_systemdesign-coding-interviewtips-activity-7248188205756219392-d1zc/)
- Хабр / [Конвейеризация: универсальный способ повышения пропускной способности](https://habr.com/ru/articles/863198/)
- [Python, C, Assembly - 2'500x Faster Cosine Similarity 📐](https://ashvardanian.com/posts/python-c-assembly-comparison/) by *Ash Vardanian*
- [How CPU cache lines impact your program performance?](https://www.linkedin.com/posts/vivekx08_performanceengineering-cplusplus-lowlevelprogramming-activity-7383923695460868096-6UYu/)
- [egraphs-good](https://github.com/egraphs-good)  *Using e-graphs to build cool stuff*
   - computerra.ru / [Библиотека egg с открытым исходным кодом оптимизирует программы и упрощает их разработку](https://www.computerra.ru/355442/biblioteka-egg-s-otkrytym-ishodnym-kodom-optimiziruet-programmy-i-uproshhaet-ih-razrabotku/)
      - оптимизаторы или синтезаторы — решают схожую фундаментальную задачу. Им необходимо преобразовывать сложные и объемные исходные программы в упрощенные эквиваленты.
      - В основе egg лежат структуры данных, известные как графы равенства (e-графы). Они позволяют системе сопоставлять различные варианты построения программы, которые ведут к одному и тому же результату. Когда инструментарий находит критическую массу возможных конфигураций (процесс, называемый «насыщением равенством»), система определяет наиболее эффективный вариант.

# Wikipedia

- [Category:Computer performance](https://en.wikipedia.org/wiki/Category:Computer_performance)
- [Category:Computer optimization](https://en.wikipedia.org/wiki/Category:Computer_optimization)
- [Category:Software optimization](https://en.wikipedia.org/wiki/Category:Software_optimization)
- [CPU cache](https://en.wikipedia.org/wiki/CPU_cache)
- [Category:Cache (computing)](https://en.wikipedia.org/wiki/Category:Cache_(computing))
- [False sharing](https://en.wikipedia.org/wiki/False_sharing)  *is a performance-degrading usage pattern that can arise in systems with distributed, coherent caches at the size of the smallest resource block managed by the caching mechanism.*
- [Locality of reference (principle of locality)](https://en.wikipedia.org/wiki/Locality_of_reference)  *is the tendency of a processor to access the same set of memory locations repetitively over a short period of time.*
   - *Locality is a type of predictable behavior that occurs in computer systems. Systems that exhibit strong locality of reference are great candidates for performance optimization through the use of techniques such as the [caching](https://en.wikipedia.org/wiki/CPU_cache), [prefetching](https://en.wikipedia.org/wiki/Prefetch_instruction) for memory and advanced [branch predictors](https://en.wikipedia.org/wiki/Branch_predictor) at the [pipelining](https://en.wikipedia.org/wiki/Pipeline_(computing)) stage of a processor core.*
- [Распараллеливание программ](https://ru.wikipedia.org/wiki/%D0%A0%D0%B0%D1%81%D0%BF%D0%B0%D1%80%D0%B0%D0%BB%D0%BB%D0%B5%D0%BB%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC)
- [Instrumentation (computer programming)](https://en.wikipedia.org/wiki/Instrumentation_(computer_programming))  *refers to the measure of a product's performance, in order to diagnose errors and to write trace information.*
- [DynInst](https://ru.wikipedia.org/wiki/DynInst)  *может быть весьма полезной при разработке инструментов измерения производительности, отладчиков и симуляторов.*
- [Performance measurement](https://en.wikipedia.org/wiki/Performance_measurement)
- [Performance management](https://en.wikipedia.org/wiki/Performance_management)
- [Program optimization](https://en.wikipedia.org/wiki/Program_optimization)
- [Optimizing compiler](https://en.wikipedia.org/wiki/Optimizing_compiler)
   - [Types of optimization](https://en.wikipedia.org/wiki/Optimizing_compiler#Types_of_optimization)
- [Template:Compiler optimizations - Wikipedia](https://en.wikipedia.org/wiki/Template:Compiler_optimizations)
- [Partial evaluation](https://en.wikipedia.org/wiki/Partial_evaluation)  *is a technique for several different types of program optimization by specialization. The most straightforward application is to produce new programs that run faster than the originals while being guaranteed to behave in the same way.*
- [Inline expansion](https://en.wikipedia.org/wiki/Inline_expansion)  *is a manual or compiler optimization that replaces a function call site with the body of the called function.*
- [Zero-copy](https://en.wikipedia.org/wiki/Zero-copy)  *describes computer operations in which the CPU does not perform the task of copying data from one memory area to another or in which unnecessary data copies are avoided.*
- [Cache-oblivious algorithm](https://en.wikipedia.org/wiki/Cache-oblivious_algorithm)  *(or cache-transcendent algorithm) is an algorithm designed to take advantage of a processor cache without having the size of the cache (or the length of the cache lines, etc.) as an explicit parameter.*

# Mechanical Sympathy

- Martin Thompson
  - [mechanical-sympathy.blogspot.com](https://mechanical-sympathy.blogspot.com/)
     - [Why Mechanical Sympathy?](https://mechanical-sympathy.blogspot.com/2011/07/why-mechanical-sympathy.html)
     - [False Sharing](https://mechanical-sympathy.blogspot.com/2011/07/false-sharing.html)
  - [Build Stuff 2013](https://www.infoq.com/build-stuff-2013/)
     - [Mechanical Sympathy](https://www.infoq.com/presentations/mechanical-sympathy/)
- [Google Группы / mechanical-sympathy](https://groups.google.com/g/mechanical-sympathy/)
- [bugzmanov/mechanical_sympathy: Curated list of resources dedicated to hardware and low level design](https://github.com/bugzmanov/mechanical_sympathy)
- YouTube
   - [How Fast is Your Computer? | DESIGNING FOR HIGH PERFORMANCE (Mechanical Sympathy)](https://www.youtube.com/watch?v=0reMVgn6kRo)

# Data-oriented design

- Wikipedia
   - [Data-oriented design](https://en.wikipedia.org/wiki/Data-oriented_design)  *is a program optimization approach motivated by efficient usage of the CPU cache, often used in video game development.*
- GitHub
   - [dbartolini/data-oriented-design](https://github.com/dbartolini/data-oriented-design)  *A curated list of data oriented design resources.*

# Intel

- [Twitter / @IntelDevTools](https://twitter.com/IntelDevTools)
- [Intel® Power Gadget](https://www.intel.com/content/www/us/en/developer/articles/tool/power-gadget.html)  *is a software-based power usage monitoring tool enabled for Intel® Core™ processors (from 2nd Generation up to 10th Generation Intel® Core™ processors).*

# Quotes

- *"Programmers waste enormous amounts of time thinking about, or worrying about, the speed of noncritical parts of their programs, and these attempts at efficiency actually have a strong negative impact when debugging and maintenance are considered. We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil. Yet we should not pass up our opportunities in that critical 3%." (Donald Knuth)* 

# Courses

- [MIT OpenCourseWare](https://ocw.mit.edu/)
   - Performance Engineering of Software Systems
      - [Fall 2018](https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/)
- [CO 339 – Performance Engineering](https://co339.pages.doc.ic.ac.uk/) by *Holger Pirk*
   - Slides
      - [Performance Tracing & Profiling](https://co339.pages.doc.ic.ac.uk/decks/Profiling.pdf)
- [Enhancing Program Performance with Logic Models](https://logicmodel.extension.wisc.edu/)

# I/O

- [jrtechs.net: Multi Threaded File IO](https://jrtechs.net/programming/multi-threaded-file-io)
   - **multiple threads don’t increase file throughput**
      - HHD can only read one file at a time. Adding more CPU cores into the mix would actually slow down the file ingest because the HHD would have to take turns between reading fragments of different files. The seek speed of the HHD would heavily degrade the performance.
   - **using the same number of threads as your computer has is the most efficient way to read in files**
      - using more threads will decrease the idle time of the HHD.
      - If you use more threads than your CPU has, you will obviously suffer performance wise because the threads will be idle while they wait for each other to finish.
