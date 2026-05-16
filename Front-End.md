# History

- Хабр / [Почему нужно знать историю фронтенда, даже если просто пишешь на React](https://habr.com/ru/companies/netologyru/articles/907706/)

# misc.

- **Modern Front-end Architecture. Optimize Your Front-end Development with Components, Storybook, and Mise en Place Philosophy** by *Ryan Lanciaux*
- [**Modern Front-End Development for Rails. Hotwire, Stimulus, Turbo, and React**](https://pragprog.com/titles/nrclient/modern-front-end-development-for-rails/) by *Noel Rappin* - 396 pages
- **[Modern Frontend Development with Node.js](https://www.packtpub.com/product/modern-frontend-development-with-nodejs/9781804618295)** by *Florian Rappl* - 208 pages
- [**The Art of Micro Frontends. Build websites using compositional UIs that grow naturally as your application scales**](https://www.packtpub.com/product/the-art-of-micro-frontends/9781800563568) by *Florian Rappl* - 310 pages
- **[Frameworkless Front-End Development. Do You Control Your Dependencies Or Are They Controlling You?](https://link.springer.com/book/10.1007/978-1-4842-4967-3)** by *Francesco Strazzullo* - 248 pages
- [Школа веб-разработки WebCademy.ru](https://vk.com/webcademy)
   - [Оцените свой уровень знаний: дотягивает ли он до позиции Junior?](https://vk.com/wall-40137828_5760)
      - [PDF](webcademy-chek-list-uzhe-dzhunior-ili-esche-lamer.pdf)
- [frontend.turing.edu](https://frontend.turing.edu/)
- Хабр / [Что должен знать Junior Frontend разработчик в 2024 году](https://habr.com/ru/articles/855640/)
- freeCodeCamp.org
   - [Create a front end portfolio project with Next.js and Three.js](https://www.freecodecamp.org/news/create-a-front-end-portfolio-project-with-nextjs-and-threejs/)  *As a developer, you should have an eye-catching portfolio that helps demo your skills. And this course helps you build your own using Next.js and Three.js You'll add 3D elements, slick animations, dynamic stats, and more. Plus it'll be responsive, too.*
   - [The Micro-Frontend Architecture Handbook](https://www.freecodecamp.org/news/complete-micro-frontends-guide/)  *It's common to use single monolithic apps for frontend development. But there can be problems as projects grow. Here, Andrew dives into micro frontends, which break frontends into smaller apps for more flexibility.*
- devby.io / [Фронтендер — это фуллстак. Примите реальность. Разработчик рассказывает, как изменился рынок](https://devby.io/blogs/posts/how-to-be-frontend)
- [Frontend Development Tech Stack](https://www.linkedin.com/posts/shubham-soni-374a86175_connections-softwareengineer-linkedin-activity-7354003406891487234-i7eY/)
- [You no longer need JavaScript](https://lyra.horse/blog/2025/08/you-dont-need-js/)  *2025-08-28*
   - Хабр / [Вам больше не нужен JavaScript](https://habr.com/ru/articles/946498/)
- Хабр / [Просто о сложном: архитектура фронта для техлида](https://habr.com/ru/companies/oleg-bunin/articles/918502/)
- dev.to / [I built an app in every frontend framework](https://dev.to/lissy93/i-built-an-app-in-every-frontend-framework-4a9g)
- roadmap.sh / [Frontend Performance Best Practices](https://roadmap.sh/frontend-performance-best-practices)

# Interview Prep

- **[De-Coding The Technical Interview Process. Tips and resources for nailing you next techinal interview](https://technicalinterviews.dev/)** by *Emma Bostian*
- [Самые тупые вопросы, которые мне задавали на фронтенд собесах](https://www.threads.com/@ulios_/post/DRMVV5CDPKG)

# YouTube

- [Академия Яндекса / Фронтенд](https://www.youtube.com/channel/UCMtlICYxr6Dz_PG9_SVqRYQ)

# Vue.js

- [roadmap.sh/vue](https://roadmap.sh/vue)
- **[Jump Start Vue.js](https://www.sitepoint.com/premium/books/jump-start-vue-js-2nd-edition/)** by *Nilson Jacques* - 164 pages

# Problems, open problems

- [Problems I no longer have by using Server-side rendering](https://www.wimdeblauwe.com/blog/2024/12/31/problems-i-no-longer-have-by-using-server-side-rendering/) by *Wim Deblauwe*
   - Хабр / [Проблемы, которых у меня больше нет, потому что я использую рендеринг на стороне сервера](https://habr.com/ru/companies/spring_aio/articles/899832/)
      - **Версионирование API.** Я слышал истории о людях, которые никогда не закрывают свой компьютер или браузер и держат одно и то же SPA открытым месяцами. Они никогда не получают обновленную версию клиента, потому что никогда не обновляют страницу.
      - **Валидация.** Если вы пользуетесь SPA, вам необходимо дублировать правила, уже заданные языком программирования, на котором написан ваш бэкенд, в JavaScript или TypeScript.
      - **Безопасность.** При использовании SPA клиентское приложение вынуждено решать, какой HTML отображать, на основании входных данных в формате JSON.
      - **Безопасное скачивание файлов.** Предоставление пользователю права на скачивание файла в приложении, использующем SPA — это на удивление нетривиальная задача.
      - **Документация.** При использовании SSR документация становится не нужна, поскольку HTML и CSS становятся частью серверной стороны приложения.
      - **Переводы.** Переводы можно сделать исключительно на фронтенде, и на первый взгляд это кажется логичным выбором. Однако, если вам потребуется сделать пагинацию на сервере, переводы тоже придется перенести на бэкенд.
      - **Медленная первая загрузка.** В случае с рендерингом на сервере, отправляется только тот HTML код, который необходим для отображения страницы.
      - **Реализация поведения браузера заново.** При использовании SPA (будь это React, Angular или Vue), кнопка Back из коробки не работает.
      - **Моментальные появления неверных состояний.** Вы когда-нибудь встречали веб приложение, где изначально появляется что-то одно, но через секунду или две, появляется что‑то другое или что‑то одно заменяется на что‑то другое? Скорее всего, это приложение является SPA.
      - **Состав команды.** При работе над приложением с рендерингом на стороне сервера людям проще работать над всем приложением в целом. Специализация все еще будет присутствовать, в том смысле, что кого-то всегда будут просить проконсультировать по сложным проблемам с CSS, по тому же принципу, что кто-то в команде всегда помогает другим решать проблемы с базой данных.
      - **Публичные и приватные API.** Если вы разрабатываете веб приложение с рендерингом на сервере, и у вас есть выделенный API только для мобильного приложения, становится очевидно, какая часть должна считаться приватной, а какая является публичным API. Если вы следуете практике написания кода, при которой контроллеры являются очень тонким слоем и просто делегируют сервисам или сценариям использования, тогда никакого дублирования происходить не должно.
      - **Добавляйте сложность только тогда, когда она нужна.** Если вы используете SSR с htmx, вы можете начать с простого HTML и CSS.

# Curriculum, roadmaps

- [roadmap.sh/frontend](https://roadmap.sh/frontend)

# Project ideas

- roadmap.sh / [Frontend Projects](https://roadmap.sh/frontend/projects)
- YouTube / [Fireship](https://www.youtube.com/@Fireship) / [Frontend Mini Projects](https://www.youtube.com/playlist?list=PL0vfts4VzfNjfHKRKkMjm_xUXglH6HtL1)

# AI

- Claude
   - [frontend-design skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design)
   - [github.com/anthropics/skills/tree/main/skills/web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder)