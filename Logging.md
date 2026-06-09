# misc.

- freeCodeCamp.org / [What Are Logs in Programming?](https://www.freecodecamp.org/news/what-are-logs-in-programming/)  *If you've ever had a program crash silently with no error message, then you know how important good logging is. Logs help you keep track of what your program is doing so that, if something goes wrong, you know where to look first.*
- Honeycomb.io / [Logging Best Practices: An Engineer’s Checklist](https://www.honeycomb.io/blog/engineers-checklist-logging-best-practices)
   - Хабр / [10 лучших приёмов логирования для разработчиков](https://habr.com/ru/companies/netologyru/articles/861800/)
- Dash0.com / [A Programmer's Guide to Logging Best Practices](https://www.dash0.com/guides/logging-best-practices)
- Skillbox Media / [Лог-файлы (log): что это простыми словами, зачем нужно логирование, как читать логи](https://skillbox.ru/media/code/log-fayly-kak-otyskat-oshibku-v-sisteme/)

# Versus

- [*Tracing* is often compared to logging. However, tracers and loggers are two different tools, serving two different purposes. Tracers are designed to record much lower-level events that occur much more frequently than log messages, often in the range of thousands per second, with very little execution overhead. Logging is more appropriate for a very high-level analysis of less frequent events: user accesses, exceptional conditions (errors and warnings, for example), database transactions, instant messaging communications, and such. Simply put, logging is one of the many use cases that can be satisfied with tracing.](https://lttng.org/docs/#doc-nuts-and-bolts)

# Grafana Loki

- [Grafana](https://grafana.com/) / [Open Source](https://grafana.com/oss/) / [Loki](https://grafana.com/oss/loki/)
   - [docs](https://grafana.com/docs/loki/latest/)
- YouTube / [@Grafana](http://youtube.com/@Grafana)
   - [Zero to Hero: Loki](https://www.youtube.com/playlist?list=PLDGkOdUX1Ujr9QOsM--ogwJAYu6JD48W7)
      - [How to Get Started with Loki](https://www.youtube.com/watch?v=1uk8LtQqsZQ)
   - [Grafana Loki](https://www.youtube.com/playlist?list=PLDGkOdUX1UjpIWD3wTGGsiN4adkOq3LzQ)
   - [Grafana Loki Community Calls](https://www.youtube.com/playlist?list=PLDGkOdUX1Ujr17u1Z9NCen4pE4iEywA2S)
- [grafana/loki](https://github.com/grafana/loki)  *Like Prometheus, but for logs.*
- [All you need to know About Loki!](https://www.kubeblogs.com/all-you-need-to-know-about-loki/)
   - [r/devops](https://www.reddit.com/r/devops/comments/1g0bhhb/all_you_need_to_know_about_grafana_loki/)
- Хабр
   - [Собираем логи с Loki](https://habr.com/ru/companies/badoo/articles/507718/)
