- Rosetta Code / [Print debugging statement](https://rosettacode.org/wiki/Print_debugging_statement)
- [HyperDbg Debugger](https://hyperdbg.org/)  *State-of-the-art native debugging tool*
   - [GitHub](https://github.com/HyperDbg/HyperDbg)
- [Sun Studio 11 Product Library Documentation](https://docs.oracle.com/cd/E19422-01/)
   - Sun Studio 11 Collection
      - [Debugging a Program With dbx](https://docs.oracle.com/cd/E19422-01/819-3683/)  *HTML*
         - [7. Using the Call Stack](https://docs.oracle.com/cd/E19422-01/819-3683/call_stack.html)
            - The call stack represents all currently active routines--routines that have been called but have not yet returned to their respective caller. A stack frame is a section to the call stack allocated for use by a single function.
            - Because the call stack grows from higher memory (larger addresses) to lower memory, **up** means going toward the caller's frame (and eventually ```main()```) and **down** means going toward the frame of the called function (and eventually the current function). The frame for the routine executing when the program stopped at a breakpoint, after a single-step, or when a fault occurs and produces a core file, is in lower memory. A caller routine, such as ```main()```, is located in higher memory.
- [JetBrains](https://www.jetbrains.com/) / [Guide](https://www.jetbrains.com/guide/) / [Debugging](https://www.jetbrains.com/guide/tags/debugging/)
- Хабр / [Как стать властелином отладчика: помогут ELF, DWARF и много магии](https://habr.com/ru/companies/yadro/articles/878974/)

# Wikipedia

- [Debug code](https://en.wikipedia.org/wiki/Debug_code)
- [Core dump](https://en.wikipedia.org/wiki/Core_dump)  *consists of the recorded state of the working memory of a computer program at a specific time, generally when the program has crashed or otherwise terminated abnormally.*
- [Категория:Отладка программ](https://ru.wikipedia.org/wiki/%D0%9A%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D1%8F:%D0%9E%D1%82%D0%BB%D0%B0%D0%B4%D0%BA%D0%B0_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC)
- [Стековый кадр](https://ru.wikipedia.org/wiki/%D0%A1%D1%82%D0%B5%D0%BA%D0%BE%D0%B2%D1%8B%D0%B9_%D0%BA%D0%B0%D0%B4%D1%80)  *механизм передачи аргументов и выделения временной памяти (в процедурах языков программирования высокого уровня) с использованием системного стека.*
- [Stack trace](https://en.wikipedia.org/wiki/Stack_trace)  *is a report of the active stack frames at a certain point in time during the execution of a program.*
   - [Трассировка стека](https://ru.wikipedia.org/wiki/%D0%A2%D1%80%D0%B0%D1%81%D1%81%D0%B8%D1%80%D0%BE%D0%B2%D0%BA%D0%B0_%D1%81%D1%82%D0%B5%D0%BA%D0%B0)  *это отчёт о действующих кадрах стека в определённый момент времени во время выполнения программы.*
- [Call stack](https://en.wikipedia.org/wiki/Call_stack)  *is a stack data structure that stores information about the active subroutines of a computer program.*
   - [Стек вызовов](https://ru.wikipedia.org/wiki/%D0%A1%D1%82%D0%B5%D0%BA_%D0%B2%D1%8B%D0%B7%D0%BE%D0%B2%D0%BE%D0%B2)  *в теории вычислительных систем, LIFO-стек, хранящий информацию для возврата управления из подпрограмм (процедур, функций) в программу (или подпрограмму, при вложенных или рекурсивных вызовах) и/или для возврата в программу из обработчика прерывания (в том числе при переключении задач в многозадачной среде).*

# Books

- [The Debugging Book](https://www.debuggingbook.org/)
   - [YouTube](https://www.youtube.com/playlist?list=PL6dh-k4faL8ok2aD64kEm6zmUPbfTznJy)
   - [GitHub](https://github.com/uds-se/debuggingbook/)
   - [Twitter](https://twitter.com/Debugging_Book)

# AI

- Хабр / [Исследование Microsoft показывает, что модели AI по-прежнему испытывают трудности с отладкой программного обеспечения](https://habr.com/ru/companies/bothub/news/899770/)  *11 апр 2025*

# LOLZ

- [Debugging is like solving an escape room where you built the room yourself and forgot all the clues.](https://www.linkedin.com/posts/googledevelopers_a-moment-every-developer-knows-all-too-well-activity-7388922489407475712-qfce/)
- [Debugging is just a socially acceptable form of talking to yourself. 🦆](https://www.threads.com/@googlefordevs/post/DRNvHcCD0x-)
