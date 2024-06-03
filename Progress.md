## May 23
- Finished porting the ant build to a gradle build
- Used Jackson in order to parse the JSON file internally
- Made the changes as requested in [#8](https://github.com/yde773786/bumblebench-for-jitserver-benchmarking/pull/8#issue-2303436467)
- Removed unnecessary instrumentation from the base repository to make the benchmark run the kernel only once
- Ran tests between JITserver and client to check the order requests are made and received 


JITserver vlogs detailing compilation order between two identical runs of bumblebench
configurations: 

**Compiler config**
```
{
    "JIT: method_configs": [
        {"method_signature": "java/lang/System.getSysPropBeforePropertiesInitialized(I)Ljava/lang/String;", "temperature": "hot", "invocation_count_till_compiled": 0}
    ],
    "JIT: global_invocation_count_till_compiled": 5,
    "JIT: log_file": "vlog_file",
    "JIT: enable_JIT": true,
    "JIT: JIT_server_log": true,
    "AOT: enable_AOT": false,
    "AOT: AOT_count": 0,
    "VM: use_JIT_server": true,
    "VM: JIT_server_port": 38400,
    "VM: JIT_server_address": "10.70.1.95",
    "VM: number_of_compilation_threads": 1
}
```
**Kernel config**
```
{
    "threads": [
        {
            "kernels": [
                {"kernel_name": "TrigBench", "invoc_count": 4},
                {"kernel_name": "TardyBench", "invoc_count": 3}
            ]
        },
        {
            "kernels": [
                {"kernel_name": "TrigBench", "invoc_count": 2},
                {"kernel_name": "TardyBench", "invoc_count": 1}
            ]
        }
    ]
}
```
**Server arguments**

`
./linux-x86_64-server-release/jdk/bin/jitserver -XX:+JITServerLogConnections -XX:+JITServerMetrics -Xjit:verbose=\{JITServer\},vlog=vlogfile -XcompilationThreads1
`

[run1.txt](https://github.com/yde773786/bumblebench-for-jitserver-benchmarking/files/15421934/filea.txt)
[run2.txt](https://github.com/yde773786/bumblebench-for-jitserver-benchmarking/files/15421935/fileb.txt)

## Jun 3

- Created wrapper to run benchmarks
- Use environment variables to switch between different implementations of the server queue
- Getting initial data on efficiency of queues
- Recording and saving server logs as well


- Note: RSA bench does not currently work with multiple instances because of static variables