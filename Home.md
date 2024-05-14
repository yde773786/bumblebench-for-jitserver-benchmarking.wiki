# BumbleBench for JITServer Benchmarking

Follow the [BumbleBench Wiki](https://github.com/adoptium/bumblebench/wiki/BumbleBench-and-HumbleBench#quick-start) to get familiarized with the functionality of the **BumbleBench** microbenchmarking tool.

## JITServer Benchmarking

To benchmark the **JITServer**, create a file named JITServerArgs.txt in the same directory as the jar, and populate it with the classes and the number of times you want to invoke each class.

Example population of the txt file:
```
BumbleBench.classesToInvoc=TrigBench 1 TardyBench 3
```