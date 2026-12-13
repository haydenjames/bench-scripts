# Bench Scripts

I started this list in 2017 when a benchmark script I'd used for quick VPS checks disappeared overnight. It's my running list of scripts and command-line tools for benchmarking Linux servers: CPU, disk, network and memory. The longer write-up is on my blog: [Linux Benchmark Scripts and Tools](https://linuxblog.io/linux-benchmark-scripts-tools/).

_Last reviewed: December 2026_

## Quick table

| Tool | Tests | Status |
|---|---|---|
| [YABS](#yabs) | CPU, disk, network | Active |
| [bench.sh](#benchsh) | disk, network | Active |
| [bench.monster](#benchmonster) | network (plus other tests) | Active |
| [nws.sh](#nwssh) | network | Active |
| [goecs](#goecs) | all | Active |
| [nench](#nench) | CPU, disk, network | Stale (last update 2019) |
| [vpsbench](#vpsbench) | CPU, disk, network | Stale (last update 2016) |
| [Linux Bench](#linux-bench) | CPU, memory | Stale (last update 2021) |
| [unixbench.sh](#unixbenchsh) | CPU | Stale (last update 2018) |
| [sysbench](#sysbench) | CPU, memory, disk | Maintained |
| [7-Zip](#7-zip) | CPU | Active |
| [openssl speed](#openssl-speed) | CPU | Active |
| [Geekbench](#geekbench) | CPU | Active |
| [UnixBench](#unixbench) | CPU | Active |
| [fio](#fio) | disk | Active |
| [ioping](#ioping) | disk | Maintained |
| [HDparm](#hdparm) | disk | Maintained |
| [Bonnie](#bonnie) (bonnie++) | disk | Maintained |
| [IOzone](#iozone) | disk | Maintained |
| [S](#s) | disk | Stale (last update 2021) |
| [Vdbench](#vdbench) | disk | Stale (date unconfirmed) |
| [Iometer](#iometer) | disk | Stale (last update 2014) |
| [dd](#dd) | disk | n/a (coreutils) |
| [iperf3](#iperf3) | network | Active |
| [Ookla Speedtest CLI](#ookla-speedtest-cli) | network | Active |
| [Phoronix Test Suite](#phoronix-test-suite) | all | Active |
| [PassMark PerformanceTest Linux](#passmark-performancetest-linux) | CPU, memory, disk | Active |
| [stress-ng](#stress-ng) | stress tester | Active |
| [Interbench](#interbench) | interactivity | Stale (last update 2016) |

"Stale" doesn't mean broken. Some of these still run fine; they just haven't changed in years.

## Before you run anything

Most of these scripts are shared as `curl ... | bash` one-liners. That runs whatever the server sends at that moment, often as root. The content can change after you last looked at it, and a cut-off download can run half a script. Many of them also install packages.

I download first, read it, then run it:

```bash
curl -fsSL -o bench.sh <url>
less bench.sh
bash bench.sh
```

Short domains like bench.sh, yabs.sh, nws.sh and bench.monster are just redirects to raw GitHub files. If you want repeatable results, pin the raw GitHub URL to a specific commit.

### Sends data off your server

- **YABS:** uploads Geekbench results to browser.geekbench.com (public result URL) unless you pass `-g`. It also queries ip-api.com with your server IP unless you pass `-n`.
- **nws.sh:** uploads your results to result.nws.sh by default.
- **goecs:** uploads results by default to generate a share link.
- **bench.sh:** contacts ipinfo.io and runs the Ookla speedtest, which sends your IP to Ookla. It auto-accepts the Ookla license and GDPR prompts for you.

Network tests can also move several GB. YABS runs iperf at full port speed for about 20 seconds per location. On a metered VPS, use YABS's `-r` (fewer locations) or `-i` (no iperf). Heavy disk or network tests on shared hosting can also trip a provider's abuse detection, so keep runs short.

## Benchmark scripts

### YABS

https://github.com/masonr/yet-another-bench-script - Yet-Another-Bench-Script. Runs fio disk tests, iperf3 network tests and Geekbench. My first pick today.

Status: Active (last commit November 2026).

```bash
curl -sL yabs.sh -o yabs.sh
less yabs.sh
bash yabs.sh
```

The project's own one-liner is `curl -sL yabs.sh | bash`, and flags go after `bash -s --`. Useful flags:

- `-g` skip Geekbench (and the upload)
- `-n` skip the network info lookup
- `-i` skip iperf
- `-r` reduced iperf locations
- `-f` or `-d` skip fio
- `-4`, `-5` or `-7` use Geekbench 4, 5 or 7 instead of 6
- `-j` print JSON, `-w file` write JSON to a file

For example, disk and CPU only, nothing uploaded:

```bash
bash yabs.sh -i -g -n
```

If fio or iperf3 aren't installed, YABS downloads its own pre-built binaries from its GitHub releases. If they are installed, it uses your local packages; `-b` forces the pre-built binaries instead.

### bench.sh

https://bench.sh - view system information and test the network and disk of your Linux server. It redirects to the script in [teddysun/across](https://github.com/teddysun/across).

Status: Active (script version v2026-01-31, last changed April 2026).

```bash
curl -fsSL -o bench.sh https://raw.githubusercontent.com/teddysun/across/master/bench.sh
less bench.sh
bash bench.sh
```

The official one-liner is `wget -qO- bench.sh | bash`. It uses the Ookla Speedtest CLI for its network tests.

![alt bench.sh screenshot](https://linuxblog.io/wp-content/uploads/2017/10/bench_sh_screenshot.png)

### bench.monster

https://github.com/laset-com/speedtest - bench.monster now redirects to this script (also at bench.laset.com). Network speed tests by region.

Status: Active (last commit September 2026).

```bash
curl -sL bench.laset.com -o speedtest.sh
less speedtest.sh
bash speedtest.sh -eu
```

Region flags include `-us`, `-eu` and `-me`. Use `-speed` for network tests only. It needs root and auto-installs wget, python3, bzip2, tar and smartmontools.

### nws.sh

https://github.com/su-haris/simple-network-speedtest - network-only speed test.

Status: Active (last commit December 2026).

```bash
curl -sL nws.sh -o nws.sh
less nws.sh
bash nws.sh -r eu
```

Add `-iperf` for iperf mode. Remember it uploads your results to result.nws.sh by default.

### goecs

https://github.com/oneclickvirt/ecs - the Go version of the ECS ("VPS Fusion Monster") script. Very thorough: CPU (sysbench and Geekbench), memory, disk, speedtests, routes and streaming checks. It's aimed mostly at the Chinese VPS market.

Status: Active (v0.2.40, December 2026).

```bash
curl -L https://raw.githubusercontent.com/oneclickvirt/ecs/master/goecs.sh -o goecs.sh
less goecs.sh
chmod +x goecs.sh && ./goecs.sh install && goecs
```

It uploads results by default to make a share link. Check its options before you run it if you don't want that.

### nench

https://github.com/n-st/nench - a script loosely based on the established freevps.us/bench.sh. CPU hashing and compression, ioping, dd and download speed tests.

Status: Stale (last update 2019). It still runs, but some download endpoints are gone (Leaseweb NL returns 404 and SoftLayer dal06 no longer resolves), so a few speed rows will fail.

```bash
curl -s wget.racing/nench.sh -o nench.sh
less nench.sh
bash nench.sh 2>&1 | tee nench.log
```

### vpsbench

https://github.com/mgutz/vpsbench - a script to run simple benchmarks on CPU, disk I/O and inbound network.

Status: Stale (last update 2016). The script still downloads.

```bash
curl -fsSL -o vpsbench https://raw.githubusercontent.com/mgutz/vpsbench/master/vpsbench
less vpsbench
bash vpsbench
```

The project README uses `--no-check-certificate`. You don't need it, so leave it off.

Sample output (the script hasn't changed since, so the format still matches):

    Benching I/O ... OK
    Benching CPU. Bzipping 25MB file ... OK
    Benching inbound network. Downloading 100MB file ... OK
    CPU model:  Common KVM processor
    Number of cores: 6
    CPU frequency:  2399.998 MHz
    Total amount of RAM: 3011 MB
    I/O speed:  910 MB/s
    Bzip 25MB: 4.22s
    Download 100MB file: 107MB/s

### Linux Bench

https://github.com/STH-Dev/linux-bench - a script that runs hardinfo, UnixBench 5.1.3, c-ray 1.1, STREAM, OpenSSL, sysbench (CPU), crafty, redis, NPB, NAMD and 7-Zip benchmarks.

Status: Stale (last update 2021). It runs as root and installs a lot of packages, so I'd only use it on a throwaway server.

```bash
wget https://raw.githubusercontent.com/STH-Dev/linux-bench/master/linux-bench.sh
less linux-bench.sh
chmod +x linux-bench.sh && ./linux-bench.sh
```

### unixbench.sh

https://github.com/teddysun/across/blob/master/unixbench.sh - auto-installs and runs UnixBench.

Status: Stale (last update 2018). It still downloads **UnixBench 5.1.3**, while upstream is now at 6.0.1. I'd build [UnixBench](#unixbench) from upstream instead.

```bash
wget https://github.com/teddysun/across/raw/master/unixbench.sh
less unixbench.sh
chmod +x unixbench.sh && ./unixbench.sh
```

## Command-line tools

If you'd rather test one thing at a time, these are the tools I reach for. Most are in your distro's package repos.

## CPU

For a quick Linux CPU benchmark from the command line, `sysbench cpu`, `7z b` and `openssl speed` are usually one package install away (openssl is probably already there). Geekbench gives you a score you can compare with other systems.

### sysbench

https://github.com/akopytov/sysbench - scriptable database and system performance benchmark. Also does memory and file I/O.

Status: Maintained (last release 1.0.20 in 2020, last commit 2025). Packaged in all the major distros.

```bash
sysbench cpu --threads=$(nproc) run
sysbench memory run
```

File I/O needs a prepare and cleanup step:

```bash
sysbench fileio --file-test-mode=rndrw prepare
sysbench fileio --file-test-mode=rndrw run
sysbench fileio --file-test-mode=rndrw cleanup
```

### 7-Zip

https://github.com/ip7z/7zip - the built-in benchmark gives a quick compression and decompression MIPS score.

Status: Active (26.06, November 2026).

```bash
7z b
```

On newer distros the package is `7zip` and the binary may be `7zz`. p7zip is the old fork.

### openssl speed

OpenSSL's built-in speed test. It's already installed on most servers.

Status: Active.

```bash
openssl speed -evp aes-256-gcm
openssl speed -multi $(nproc) rsa2048
```

Add `-multi $(nproc)` to use all cores.

<a name="geekbench-4"></a>

### Geekbench

https://www.geekbench.com/ - cross-platform CPU benchmark with a free tier. Geekbench 6.7.2 is current, and Geekbench 7.1.0 is also out.

Status: Active (commercial, free tier).

```bash
wget https://cdn.geekbench.com/Geekbench-6.7.2-Linux.tar.gz
tar xf Geekbench-6.7.2-Linux.tar.gz
./Geekbench-6.7.2-Linux/geekbench6
```

ARM builds use `Geekbench-<version>-LinuxARMPreview.tar.gz`. The free version uploads your results to browser.geekbench.com.

### UnixBench

https://github.com/kdlucas/byte-unixbench - the original BYTE UNIX benchmark suite, updated and revised by many people over the years. Version 6.0.0 (2025) was the first major release since 5.1.3, adding ARM64 and RISC-V support.

Status: Active (v6.0.1, May 2026).

```bash
git clone https://github.com/kdlucas/byte-unixbench
cd byte-unixbench/UnixBench
./Run
```

## Disk

### fio

https://github.com/axboe/fio - Flexible I/O Tester. The best general disk benchmark on this list.

Status: Active (fio-3.43, September 2026). In all distro repos.

A 4K random read/write test, 75% reads, for 60 seconds:

```bash
fio --name=randrw --ioengine=libaio --direct=1 --bs=4k --iodepth=64 --size=1G --rw=randrw --rwmixread=75 --runtime=60 --time_based --group_reporting
```

Run it from a directory on the disk you want to test, and remove the 1G test file when you're done.

### ioping

https://github.com/koct9i/ioping - disk latency, like ping for storage.

Status: Maintained (last release v1.3 in 2022, commits in 2026). In distro repos.

```bash
ioping -c 10 .
ioping -R .
```

The first measures latency, the second seek rate.

### HDparm

https://sourceforge.net/projects/hdparm/ - get/set ATA/SATA drive parameters under Linux. The `-Tt` test gives cached and buffered sequential read speed only.

Status: Maintained (9.65 in Debian trixie).

```bash
sudo hdparm -Tt /dev/sdX
```

Check the device name with `lsblk` first. On a cloud VPS it's often `/dev/vda` or `/dev/nvme0n1`.

Use `/dev/nvme0n1` (or similar) for NVMe drives.

### Bonnie

https://www.textuality.com/bonnie/ - Bonnie measures the performance of Unix file system operations and helps identify bottlenecks. The original is from the 1990s. Use **bonnie++** instead: https://www.coker.com.au/bonnie++/

Status: bonnie++ is Maintained (Debian trixie ships 2.00a). Original Bonnie is Stale.

```bash
bonnie++ -d /path/to/test/dir -u <user>
```

### IOzone

https://www.iozone.org/ - a filesystem benchmark tool. It generates and measures a variety of file operations.

Status: Maintained (upstream 3.511; Debian ships 3.510 in non-free).

```bash
iozone -a
```

### S

https://github.com/Algodev-github/S - small collection of programs to measure storage I/O performance.

Status: Stale (last update 2021).

```bash
git clone https://github.com/Algodev-github/S
sudo S/run_multiple_benchmarks/run_main_benchmarks.sh -h
```

### Vdbench

https://www.oracle.com/downloads/server-storage/vdbench-downloads.html - a command line utility for generating disk I/O workloads to validate storage performance and data integrity. Needs Java.

Status: Stale. The latest listed version is 5.04.07. The download page may require an Oracle account sign-in.

<a name="iomter"></a>

### Iometer

http://www.iometer.org/ - an I/O subsystem measurement and characterization tool for single and clustered systems. It's mostly a Windows GUI, with a Linux agent called dynamo.

Status: Stale (1.1.0, December 2014).

### dd

`dd` only tests sequential writes, and zeros can be compressed or deduplicated by some storage, so the numbers can look better than reality. Use fio for real testing. I wrote more about [why dd alone isn't a good VPS disk benchmark](https://linuxblog.io/web-host-doesnt-want-read-benchmark-vps/).

```bash
dd if=/dev/zero of=./ddtest bs=1M count=1024 oflag=direct status=progress && rm ./ddtest
```

You can use `conv=fdatasync` instead of `oflag=direct`.

## Network

### iperf3

https://github.com/esnet/iperf - measures throughput between two hosts. You need a server endpoint you control, or a public iperf server.

Status: Active (3.22.1, November 2026).

On the server:

```bash
iperf3 -s
```

On the client:

```bash
iperf3 -c <host>
iperf3 -c <host> -R -P 4
```

`-R` tests the reverse direction (server to client) and `-P 4` runs four parallel streams.

### Ookla Speedtest CLI

https://www.speedtest.net/apps/cli - Ookla's official speed test client (proprietary). You'll need to accept the license and GDPR prompts on first run.

Status: Active (1.2.0).

On Debian or Ubuntu, add the repo (download and read the script first), then install:

```bash
curl -s https://packagecloud.io/install/repositories/ookla/speedtest-cli/script.deb.sh -o speedtest-repo.sh
less speedtest-repo.sh
sudo bash speedtest-repo.sh
sudo apt install speedtest
speedtest
```

The older Python `speedtest-cli` (sivel) was archived in 2024, so I no longer recommend it.

## Full suites & stress

### Phoronix Test Suite

https://github.com/phoronix-test-suite/phoronix-test-suite - open-source, cross-platform automated testing and benchmarking software.

Status: Active (commits in December 2026). Also available as a distro package.

```bash
phoronix-test-suite benchmark pts/compress-7zip
```

### PassMark PerformanceTest Linux

https://www.passmark.com/products/pt_linux/download.php - free, closed-source Linux version of PassMark's PerformanceTest. Version 11 is available for x86-64, ARM64 and ARM32, plus a .deb.

Status: Active.

Download and unzip it, then run:

```bash
./pt_linux_x64
```

Use `./pt_linux_arm64` on ARM64.

### stress-ng

https://github.com/ColinIanKing/stress-ng - a stress and soak tester, **not** a scored benchmark. Handy for checking stability under load. `--metrics-brief` reports bogo-ops, which are only useful for rough comparisons.

Status: Active (V0.22.03, December 2026).

```bash
stress-ng --cpu 0 --metrics-brief -t 60s
```

### Interbench

https://github.com/ckolivas/interbench - Linux Interactivity Benchmark. Measures how responsive the system stays under load.

Status: Stale (last update 2016).

```bash
git clone https://github.com/ckolivas/interbench
cd interbench && make && ./interbench
```

<a name="vps-benchmark"></a>
<a name="bench-sh-2"></a>

## Removed

- **bench-sh-2** (hidden-refuge/bench-sh-2): the repo and user account are gone (404).
- **VPS Benchmark** (busylog.net): the domain is parked and the script URL now returns a parked HTML page.

---

**Use at your own risk! Always read a script before running it. If you find a broken script or want to suggest a tool, please [let me know](https://linuxblog.io/contact-me/).**

Also see:
* [60 Linux Networking commands and scripts](https://linuxblog.io/linux-networking-commands-scripts/)
* [90 Commands frequently used by Linux Sysadmins](https://linuxblog.io/90-linux-commands-frequently-used-by-linux-sysadmins/)
