# Hi, I’m Vardan 👋

I’m a third-year B.Tech student exploring developer tools and operating systems. I like starting with a question I can answer with a small, repeatable experiment.

### Can everyone on the team check out the same repo?

[**Pathproof**](https://github.com/Vardan1022/pathproof) · Python / GitHub Actions

Git can store both `Lab/stack.c` and `lab/stack.c`. A teammate’s laptop might see only one. Pathproof reads the Git index or a commit to catch conflicting names before a merge. I use it in [Ready Queue’s test workflow](https://github.com/Vardan1022/ready-queue/blob/main/.github/workflows/lab.yml).

[Try the CLI](https://github.com/Vardan1022/pathproof#try-it) · [See the tests](https://github.com/Vardan1022/pathproof/blob/main/tests/test_pathproof.py) · [Report a filename that trips it up](https://github.com/Vardan1022/pathproof/issues/new/choose)

### Who gets the CPU at tick 2?

[**Ready Queue**](https://github.com/Vardan1022/ready-queue) · JavaScript / Operating systems

[Run this two-process example](https://vardan1022.github.io/ready-queue/#p=rr&q=2&jobs=0-5,2-2). P2 arrives just as P1’s turn ends. Predict which one runs next, then change the quantum from 2 to 3 and compare their response times.

[Open the lab](https://vardan1022.github.io/ready-queue/) · [Read the scheduling code](https://github.com/Vardan1022/ready-queue/blob/main/site/scheduler.mjs)
