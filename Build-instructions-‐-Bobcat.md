```dockerfile
# Dockerfile
FROM continuumio/miniconda3:23.5.2-0

RUN apt-get update \
	&& apt-get install -y build-essential wget git unzip python3 sudo file python3-vcstools libboost-dev vim cpio binutils \
	&& apt-get clean \
	&& rm -rf /var/lib/apt/lists/*

RUN conda install conda-lock=1.4

RUN git clone https://github.com/tenstorrent/chipyard /chipyard
WORKDIR /chipyard

COPY ./stage.sh ./stage.sh
RUN bash ./stage.sh 1 ; sed 's/conda activate/source activate/g' -i ./env.sh
RUN bash ./stage.sh 2
RUN bash ./stage.sh 3
RUN bash ./stage.sh 5

COPY ./build.sh ./build.sh
RUN bash ./build.sh

COPY ./build-bench.sh ./build-bench.sh
RUN bash ./build-bench.sh
```

```sh
#!/usr/bin/env bash
# stage.sh

[ $1 -gt 1 ] && source ./env.sh

case $1 in
        1)  ./build-setup.sh -f riscv-tools -s 2 -s 3 -s 4 -s 5 -s 6 -s 7 -s 8 -s 9 -s 10 -s 11 ;;
        2)  ./build-setup.sh -f riscv-tools -s 1 -s 3 -s 4 -s 5 -s 6 -s 7 -s 8 -s 9 -s 10 -s 11 ;;
        3)  ./build-setup.sh -f riscv-tools -s 1 -s 2 -s 4 -s 5 -s 6 -s 7 -s 8 -s 9 -s 10 -s 11 ;;
        5)  ./build-setup.sh -f riscv-tools -s 1 -s 2 -s 3 -s 4 -s 6 -s 7 -s 8 -s 9 -s 10 -s 11 ;;
esac
```

```sh
#!/usr/bin/env bash
# build.sh

CONF=MegaBobcatConfig

source env.sh

sed '/WithBoomDebugHarness/d' -i generators/chipyard/src/main/scala/config/BobcatConfigs.scala

make -C sims/verilator CONFIG=$CONF USE_FSDB=1 -j$(nproc)

awk '{print $0;if($0 ~ /bits\(scoreboard_entry\)\)/)print("tt_ffs_"++c);}' /chipyard/sims/verilator/generated-src/chipyard.TestHarness.$CONF/gen-collateral/tt_scoreboard_ovi.sv > /tmp/tmp.sv
mv /tmp/tmp.sv /chipyard/sims/verilator/generated-src/chipyard.TestHarness.$CONF/gen-collateral/tt_scoreboard_ovi.sv

cat <<EOF >> /chipyard/sims/verilator/generated-src/chipyard.TestHarness.$CONF/chipyard.TestHarness.$CONF.debug/VTestHarness.cpp
extern "C" {
void monitor_instr(char*,int,uint64_t,uint64_t,uint64_t,uint64_t,uint32_t){}
void monitor_gpr(char*,int,uint64_t,uint32_t,uint64_t){}
void monitor_fpr(char*,int,uint64_t,uint32_t,uint64_t){}
void monitor_vr(char*,int,uint64_t,uint32_t,uint64_t*,uint8_t){}
void monitor_csr(char*,int,uint64_t,uint32_t,uint64_t){}
void env_init() {}
void env_final() {}
}
EOF

make -C sims/verilator CONFIG=$CONF USE_FSDB=1 -j$(nproc)
make -C tests

echo "source env.sh" >> $HOME/.bashrc
echo "echo \"make -C /chipyard/sims/verilator run-binary CONFIG=$CONF BINARY=/chipyard/tests/hello.riscv\"" >> $HOME/.bashrc
```

```sh
#!/usr/bin/env bash
# build-bench.sh

source env.sh
cd tests
git clone --recursive https://github.com/camel-cdr/rvv-bench
cd rvv-bench
cat <<EOF >config.mk
CC=riscv64-unknown-elf-gcc
CFLAGS=-static -fno-common -fno-builtin-printf -march=rv64gcv_zicsr -specs=htif_nano.specs -O3
EOF
cd bench
sed 's/f(\w*autovec)\|f(libc)//g' *.c -i
cat <<EOF >config.h
#define HAS_E64 (__riscv_v_elen >= 64)
#define HAS_F16 0
#define MAX_MEM (4024*8)
#define NEXT(c) (c + c/2 + 3)
#define MIN_REPEATS 1
#define MAX_REPEATS 1
#define STOP_CYCLES 1
#define VALIDATE 0
#define SCALE_mandelbrot(N) ((N)/10)
#define SCALE_mergelines(N) ((N)/10)
#define mandelbrot_ITER 100
EOF
make -j$(nproc)
```

```sh
$ docker build -t bobcat . --progress=plain
$ docker run --rm -it bobcat
$ make -C /chipyard/sims/verilator run-binary CONFIG=MegaBobcatConfig TIMEOUT_CYCLES=999999999999999999 BINARY=/chipyard/tests/rvv-bench/bench/memcpy
```