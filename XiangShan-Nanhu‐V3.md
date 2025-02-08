This requires about 64 GB of RAM, so make sure to allocate enough swap space if you don't have that much. I only have 16 GB and can build it with 64 GB swap on a HDD. It takes a few hours, but it works.

```Dockerfile
# Dockerfile

FROM ubuntu:22.04
RUN apt-get update && apt-get install -y \
	build-essential g++ gcc clang libclang-dev llvm llvm-dev \
	time curl vim git wget tmux make cmake flex autoconf bison python3 perl perl-doc help2man \
	default-jre default-jdk openjdk-11-jre device-tree-compiler \
	libspdlog-dev proxychains4 shadowsocks-libev libreadline6-dev \
	sqlite3 libsqlite3-dev libgoogle-perftools-dev numactl libfl2 libfl-dev \
	zstd libzstd-dev zlib1g zlib1g-dev gcc-riscv64-linux-gnu \
	python3-tqdm python3-tabulate \
	&& apt-get clean \
	&& rm -rf /var/lib/apt/lists/*

RUN curl -fsSL https://xmake.io/shget.text | bash

RUN git clone https://github.com/Siudya/Nanhu \
	&& git clone --depth=1 https://github.com/OpenXiangShan/NEMU \
	&& git clone --depth=1 https://github.com/OpenXiangShan/nexus-am
ENV NOOP_HOME /Nanhu
ENV NEMU_HOME /NEMU
ENV AM_HOME /nexus-am
ENV _JAVA_OPTIONS -Xmx80000m

WORKDIR /Nanhu
RUN make init

RUN curl -sSLf https://scala-cli.virtuslab.org/get | sh
RUN curl -L https://repo1.maven.org/maven2/com/lihaoyi/mill-dist/0.13.0-M0/mill -o mill && chmod +x mill
RUN cp ./mill /usr/bin/mill && echo "0.11.2" > .mill-version

RUN git clone https://github.com/chipsalliance/espresso --depth=1 \
	&& cd espresso \
	&& cmake -B build -DBUILD_DOC=OFF -DCMAKE_BUILD_TYPE=Release \
	&& make -C build install -j$(nproc)

RUN git clone --depth=1 https://github.com/verilator/verilator; cd verilator; autoconf; ./configure; make -j$(nproc); make install

RUN sed 's/EMU_THREADS=16/EMU_THREADS=1/g' -i Makefile
RUN make emu -j$(nproc)


# We need an older ubuntu version to get the old java version, but we want newer compilers
RUN echo "deb http://archive.ubuntu.com/ubuntu noble main universe" >> /etc/apt/sources.list \
	&& apt-get update \
	&& apt-get install -y -t noble gcc-riscv64-linux-gnu clang \
	&& apt-get clean && rm -rf /var/lib/apt/lists/*

RUN sed 's/unknown-//g;s/rv64gc/rv64gcv/g' -i $AM_HOME/am/arch/*.mk $AM_HOME/am/arch/isa/*.mk \
	&& sed 's/define MSTATUS_FS.*$/define MSTATUS_FS 0x6600/g' -i $AM_HOME/am/src/*/isa/riscv/boot/*.S

WORKDIR nexus-am/apps/hello

RUN git clone --recursive https://github.com/camel-cdr/rvv-bench \
	&& cp -r rvv-bench/nolibc.h rvv-bench/thirdparty rvv-bench/bench/* . \
	&& sed -e '2a#include <klib.h>' -e 's/\(memwrite(.*\)}/\1printf("%.*s",len,ptr);}/g' -i nolibc.h \
	&& sed 's/main/nolibc_main/g;s/_start/main/g;s/nolibc_main();/\0\n#define main nolibc_main/g' -i nolibc.h \
	&& sed 's/\.\.\/nolibc/nolibc/g' -i bench.h; sed 's/\.\.\/thirdparty/thirdparty/g' -i *.c *.S

COPY <<EOF config.h
#define HAS_E64 (__riscv_v_elen >= 64)
#define HAS_F16 0
#define MAX_MEM (4024*16)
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

RUN printf 'echo "export NAME=memcpy; make clean; make ARCH=riscv64-xs && $NOOP_HOME/build/emu --no-diff -i ./build/\$NAME-riscv64-xs.bin 2>/dev/null"' >> $HOME/.bashrc
```