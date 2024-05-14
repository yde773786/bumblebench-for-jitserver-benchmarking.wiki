# BumbleBench for JITServer Benchmarking

Follow the [BumbleBench Wiki](https://github.com/adoptium/bumblebench/wiki/BumbleBench-and-HumbleBench#quick-start) to get familiarized with the functionality of the **BumbleBench** microbenchmarking tool.

## JITServer Benchmarking

To benchmark the **JITServer**, pass the arguments for which benchmarks are to be run with their corresponding invocation counts.
Example:
```
java -jar BumbleBench.jar JITserver TrigBench 5 TardyBench 3
```