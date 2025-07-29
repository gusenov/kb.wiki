# [Key|core|essential] concepts, terminology, nomenclature

- Хабр / [Ключевые понятия LLM](https://habr.com/ru/companies/bothub/articles/928752/)

# History, evolution

- [For all the fuss about LLMs, Language Models were invented over 110+ years ago by Andrey Markov of the Markov probability and Markov chains fame.](https://www.linkedin.com/posts/activity-7340001229697085440-pvID/)
- [The Big LLM Architecture Comparison](https://magazine.sebastianraschka.com/p/the-big-llm-architecture-comparison) by *SEBASTIAN RASCHKA, PHD*
   - Хабр / [Эволюция архитектур больших языковых моделей: от GPT-2 к современным решениям](https://habr.com/ru/articles/931382/)

# misc.

- [Cake](https://github.com/evilsocket/cake)  *is a Rust framework for distributed inference of large models like LLama3 based on Candle.*
- YouTube / @TheOfficialACM / [Understanding the LLM Development Cycle: Building, Training, and Finetuning](https://www.youtube.com/watch?v=fONQAsQ2Nn4)
- middleware.io / [What is LLM Observability?](https://middleware.io/blog/llm-observability/) By *Vivek Tilva*
- Hackaday.com / [An Animated Walkthrough Of How Large Language Models Work](https://hackaday.com/2024/11/20/an-animated-walkthrough-of-how-large-language-models-work/)
- [A ChatGPT clone, in 3000 bytes of C, backed by GPT-2](https://nicholas.carlini.com/writing/2023/chat-gpt-2-in-c.html) by *Nicholas Carlini*
   - Хабр / [Клон ChatGPT в 3000 байтах на C, основанный на GPT-2](https://habr.com/ru/articles/879662/)
- Хабр / [Google представили Titan: архитектуру нейросетей, которая может стать новой серебряной пулей LLM](https://habr.com/ru/news/874170/)
   - *Все современные LLM построены на архитектуре трансформера. GPT-4o от OpenAI, Gemini от Google, Claude Sonet от Anthropic, Grok от xAI...*
- [Ollama](https://ollama.com/)
   - [ollama/ollama](https://github.com/ollama/ollama)  *Get up and running with Llama 3.3, DeepSeek-R1, Phi-4, Gemma 3, Mistral Small 3.1 and other large language models.*
- [darrenburns/elia](https://github.com/darrenburns/elia?tab=readme-ov-file)  *A snappy, keyboard-centric terminal user interface for interacting with large language models. Chat with ChatGPT, Claude, Llama 3, Phi 3, Mistral, Gemma and more.*

# MCP (Model Context Protocol)

- HuggingFace.com / [Learn](https://huggingface.co/learn) / [MCP Course](https://huggingface.co/learn/mcp-course/)
- The GitHub Blog / [What the heck is MCP and why is everyone talking about it?](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)  *TL;DR: It’s an open standard for connecting LLMs to data and tools.*
- GitHub / [tadata-org/fastapi_mcp](https://github.com/tadata-org/fastapi_mcp)  *A zero-configuration tool for automatically exposing FastAPI endpoints as Model Context Protocol (MCP) tools.*
   - [Turn any FastAPI app into an MCP server!](https://www.linkedin.com/posts/akshay-pachaar_turn-any-fastapi-app-into-an-mcp-server-activity-7317169010377216000-XmlQ/)
- KDnuggets.com / [Building A Simple MCP Server](https://www.kdnuggets.com/building-a-simple-mcp-server)  *Give your LLMs the extra ability to fetch live stock prices, compare them, and provide historical analysis by implementation tools within the MCP Server.*

# From scratch, reinventing a wheel

- freeCodeCamp.org
   - [Train Your Own LLM](https://www.freecodecamp.org/news/train-your-own-llm/)
   - [Understand and Code DeepSeek V3](https://www.freecodecamp.org/news/understand-and-code-deepseek-v3/)  *DeepSeek V3 is a popular Large-Language Model that's a good one to learn if you're interested in AI. And in this course, you'll learn how it works. It covers DeepSeek's Multi-Head Latent Attention mechanism, Mixture of Experts architecture, and lots more.*
- YouTube / [Build a Large Language Model (From Scratch)](https://www.youtube.com/playlist?list=PLTKMiZHVd_2IIEsoJrWACkIxLRdfMlw11) by *Sebastian Raschka*
- TowardsDataScience.com / [Training LLM, from Scratch, in Rust](https://towardsdatascience.com/training-llm-from-scratch-in-rust-03381bbd7204/)
- Medium / Towards Data Science / [How to Build Your Own AI: Creating an LLM from Scratch 🤯](https://web.archive.org/web/20250122140703/https://towardsdatascience.com/how-to-build-your-own-ai-creating-an-llm-from-scratch-3b26b9a84b10) by *Leo Anello*
- GitHub
   - [naklecha/llama3-from-scratch](https://github.com/naklecha/llama3-from-scratch)  *llama3 implementation one matrix multiplication at a time*
      - [Someone implemented Llama 3 from scratch in Python. Explained step-by-step, one matrix multiplication at a time.](https://www.linkedin.com/posts/eric-vyacheslav-156273169_someone-implemented-llama-3-from-scratch-activity-7231299406627508226-Dk2e/)
   - [jaymody/picoGPT](https://github.com/jaymody/picoGPT)  *An unnecessarily tiny implementation of GPT-2 in NumPy.*
      - [This tutorial walks you through how to implement GPT from scratch in just 60 lines of numpy. You will then load the trained GPT model weights released by OpenAI into the implementation and generate some text.](https://www.linkedin.com/posts/eric-vyacheslav-156273169_this-tutorial-walks-you-through-how-to-implement-activity-7229487287577784320-OUit/)
      - [GPT in 60 Lines of NumPy](https://jaykmody.com/blog/gpt-from-scratch/) by *Jay Mody*

# Evaluation, metrics, benchmarks

- [SWE-bench](https://www.swebench.com/)  *Can Language Models Resolve Real-World GitHub Issues?*
- SuperAnnotate.com / [LLM Evaluation: Metrics, Frameworks, and Best Practices](https://www.superannotate.com/blog/llm-evaluation-guide)  *July 18, 2024*
- ITC.ua / [Математики разработали сложные задачи для проверки мышления Gemini, Claude и GPT-4o — они провалили почти все тесты](https://itc.ua/news/matematyky-razrabotaly-slozhnye-zadachy-dlya-proverky-myshlenyya-gemini-claude-y-gpt-4o-ony-provalyly-pochty-vse-testy/)  *20.11.2024*
- Confident-AI.com / [Evaluating LLM Systems: Essential Metrics, Benchmarks, and Best Practices](https://www.confident-ai.com/blog/evaluating-llm-systems-metrics-benchmarks-and-best-practices)  *April 22, 2025*
   - LLMARENA / [Оценка систем LLM: основные метрики, бенчмарки и лучшие практики](https://llmarena.team/blog/ocenka-sistem-llm-osnovnye-metriki-benchmarki-i-luchshie-praktiki)
- Хабр / [Языковые модели ИИ тестируют на способность рассуждать в игре «Phoenix Wright: Ace Attorney»](https://habr.com/ru/companies/bothub/news/904828/)  *27 апр 2025*
- Хабр / [Mistral AI публикует первую комплексную оценку жизненного цикла большой языковой модели](https://habr.com/ru/companies/bothub/news/931600/)  *2025-07-28*

# Courses

- HuggingFace.com / [Learn](https://huggingface.co/learn) / [LLM Course](https://huggingface.co/learn/llm-course/)
- TowardsDataScience.com / [The Large Language Model Course](https://towardsdatascience.com/the-large-language-model-course-b6663cd57ceb/)
- DeepLearning.AI / [Getting Structured LLM Output](https://www.deeplearning.ai/short-courses/getting-structured-llm-output/)
   - [Andrew Ng](https://www.linkedin.com/posts/andrewyng_new-short-course-getting-structured-llm-activity-7313238215203725312-0mlo/)

# Interview Prep

- [Top 50 LLM Interview Questions](https://www.linkedin.com/posts/daily-dose-of-ds_top-50-llm-interview-questions-great-resource-activity-7349293884620840960-6gFJ/)
