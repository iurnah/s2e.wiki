## How to use the branch - mem-analysis-stack-types-v1

1. Clone the branch,
```bash
$ git clone -b mem-analysis-stack-types-v1 https://github.com/iurnah/s2e.git
```
2. Complie by following the instruction in the doc of S2E master branch, then run make in side newly created /build/ directory
```bash
./build$ make -f ../Makefile
```
3. Use the correct configuration file in the /s2e/conf/ directory
```bash
$ ./build/qemu-release/i386-s2e-softmmu/qemu-system-i386 -m 512M -net none ./s2e-discs/s2e_disk.raw.s2e -loadvm 1 -s2e-config-file ./config/testing.lua -s2e-verbose
```
4. In QEMU, first copy the testing program from local directory
```bash
$ ./guest/build/s2eget prog1.c #copy test program from host machine
$ gcc -O3 prog1.c -o prog2 #get the executable
$ LD_PRELOAD=./guest/build/init_env.so ./prog1 --select-process-code --sym-args 0 1 1; ./guest/build/s2ecmd kill 0 "message to output"
```
5. Use the parser to generate results from the memory.txt file in the s2e-out-*dd* directory.

## List of folders/files
Show the purpose of added directory and file

| Directory/Files | Purpose |
|--------------------|-------------|
|1. parser/          | code to parse the results to generate the wanted matrices for evaluation |
|2. syscall-table/   | code to generate the system table, DataStructureMonitor take it as input |
|3. conf/			 | the configuration files |
|4. guest-prog/      | prog1.c is the little program for testing and debugging |

