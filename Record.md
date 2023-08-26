# crash
1. callback(nullptr). callback不为空，但是传给回调的参数为nullptr时，在callback中访问回调参数就会导致SIGSEGV段访问错误null pointer dereference，这种在callback中crash的堆栈偏移量大概率和行号对不上，add2line等工具也无法解析；只能在native代码中打断点，在debug模式下触发crash来看堆栈崩在哪一行。
> ![image](https://github.com/axinn/dayDayUp/assets/55628204/a3433a4a-ce83-4b4b-be71-f9f2f0847129)
