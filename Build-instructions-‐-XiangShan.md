This requires abput 64 GB of RAM, so make sure to allocate enough swap space if you don't have that much. I only have 16 GB and can build it with 64 GB swap on a HDD. It takes a few hours, but it works.

```dockerfile
# Dockerfile

FROM ubuntu:24.04
RUN apt-get update && apt-get install -y build-essential clang libclang-dev llvm-dev cmake libspdlog-dev vim git curl wget time default-jre default-jdk

RUN git clone --recursive https://github.com/OpenXiangShan/xs-env

WORKDIR /xs-env

RUN sed 's/apt\S* install/\0 -y/g;s/source /. /g;s/sudo //g' -i ./*.sh && echo 4
RUN . ./env.sh && sed 's/\/master/\/master/g;s/$/; cd \/xs-env/g' -i ./update-submodule.sh && ./update-submodule.sh


RUN . ./env.sh && ./setup-tools.sh
RUN . ./env.sh && . ./install-verilator.sh
RUN . ./env.sh && sed 's/^git submodule.*$//g;s/env.*$//g' -i ./setup.sh && . ./setup.sh

RUN . ./env.sh && make -C XiangShan init

RUN . ./env.sh && cd DRAMsim3 && mkdir build && cd build && cmake -D COSIM=1 .. && make -j 8

RUN . ./env.sh && make -C XiangShan emu CONFIG=KunminghuV2Config WITH_DRAMSIM3=1 MFC=1 -j 8
RUN . ./env.sh \
	&& sed 's/unknown-//g;s/rv64gc/rv64gcv_zfh_zvfh_zvbb/g' -i $AM_HOME/am/arch/*.mk $AM_HOME/am/arch/isa/*.mk \
	&& sed 's/define MSTATUS_FS.*$/define MSTATUS_FS 0x6600/g' -i $AM_HOME/am/src/*/isa/riscv/boot/*.S

WORKDIR nexus-am/apps/hello

RUN sed 's/\$(pwd)/\/xs-env/g' /xs-env/env.sh -i && echo 2 \
	&& git clone --recursive https://github.com/camel-cdr/rvv-bench \
	&& cp -r rvv-bench/nolibc.h rvv-bench/thirdparty rvv-bench/bench/* . \
	&& sed -e '4a#include <klib.h>' -e 's/\(memwrite(.*\)}/\1printf("%.*s",len,ptr);}/g' -i nolibc.h \
	&& sed 's/main/nolibc_main/g;s/_start/main/g;s/nolibc_main();/\0\n#define main nolibc_main/g' -i nolibc.h \
	&& sed 's/\.\.\/nolibc/nolibc/g' -i bench.h template.S; sed 's/\.\.\/thirdparty/thirdparty/g' -i *.c *.S

COPY <<EOF config.h
#define HAS_E64 (__riscv_v_elen >= 64)
#define HAS_F16 0
#define MAX_MEM (4096*16)
#define NEXT(c) (c+c + 2)
#define MIN_REPEATS 1
#define MAX_REPEATS 1
#define STOP_CYCLES (1024*1024*500)
#define VALIDATE 0
#define SCALE_mandelbrot(N) ((N)/2)
#define SCALE_mergelines(N) ((N)/5)
#define mandelbrot_ITER 100
EOF

COPY <<EOF Makefile
SRCS = $(NAME).c template.S
CFLAGS=-w -DCUSTOM_HOST
ASFLAGS=-DINC=$(NAME).S
include $(AM_HOME)/Makefile.app
EOF

RUN printf 'source /xs-env/env.sh\necho "export NAME=memcpy; make clean; make ARCH=riscv64-xs && $NOOP_HOME/build/emu --no-diff -i ./build/\$NAME-riscv64-xs.bin 2>/dev/null"' >> $HOME/.bashrc
```