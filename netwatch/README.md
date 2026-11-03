Source: [netwatch](https://github.com/matthart1983/netwatch/)

Full functions netwatch armv5te static build (which official not offer).  

```
file `which netwatch`
/opt/sbin/netwatch: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), statically linked, stripped


netwatch -h
netwatch 0.39.0

Usage: netwatch [OPTIONS] | daemon [OPTIONS]
       netwatch doctor [--json] [--check-capture] [--interface NAME]
       netwatch diagnose run [--target NAME] [--budget 30s] [--format json]
       netwatch diagnose coverage [--json] [--seconds 1..120] [--test CHECK] [--doc [PATH]]
       netwatch diagnose episodes [DIR]
       netwatch diagnose corpus --unstable [--only ID] [DIR]
       netwatch diagnose replay --unstable [--json] <FILE|DIR>...
       netwatch diagnose features --unstable [--out FILE] [--schema FILE] <FILE|DIR>...
       netwatch diagnose export [--since DAYS] [--out FILE] [--dry-run] [DIR]
       netwatch uptime [--since 7d] [--json | --csv] [DIR]
       netwatch geoip update [--city]
       netwatch resolver status
       netwatch resolver set <IP> --unmanaged [--seconds 1..3600]  (experimental)
       netwatch resolver recover --unmanaged  (experimental)

Options:
  --remote            <value> Experimental: remote https:// URL (requires API key)
  --api-key           <value> Deprecated: use NETWATCH_API_KEY
  --insecure-remote   Experimental: allow an http:// remote URL
  --view              <value> full, lite, or dense
  --lite              Start in Lite view
  --demo              Replay the Diagnose demo
  --no-sandbox        Disable sandbox
  --sandbox-strict    Require sandbox enforcement
  --metrics           Daemon metrics on 127.0.0.1:9464
  --metrics-addr      <value> Daemon metrics address
  --daemon            Headless mode (alias: --headless)
  --unstable           Required by diagnose corpus, replay and features, whose
                       formats can change in any release
  --generate-config    Write default config and exit
  --help, -h           Show help
  --version, -V        Show version

Keys: 1–9,0 tabs; V view; L Lite; q quit; Shift+R/F/E recorder

Experimental, and can change in any release: what --remote, --insecure-remote and
--api-key do, resolver set and recover, AI Insights, and the JSON in PCAPNG packet
comments. Those three flags stay accepted through 1.x; --api-key goes in 2.0.
```


Compile note:

cmd:

`CC=arm-linux-musleabi-gcc RUSTFLAGS="-C linker=arm-linux-musleabi-gcc" cargo build --release --target armv5te-unknown-linux-musleabi`


error:  
> Compiling serde_ignored v0.1.14
> Compiling caps v0.5.6
> error: linking with `arm-linux-musleabi-gcc` failed: exit status: 1
> ...
> = note: some arguments are omitted. use `--verbose` to show all linker arguments
> = note: /opt/cross/bin/../lib/gcc/arm-linux-musleabi/9.4.0/../../../../arm-linux-musleabi/bin/ld: cannot find -lpcap
> collect2: error: ld returned 1 exit status
> 
> 
> error: could not compile `netwatch-tui` (bin "netwatch") due to 1 previous error



fix:

```
apk add --no-cache flex bison

cd /tmp

curl -LO https://www.tcpdump.org/release/libpcap-1.10.5.tar.gz
tar xf libpcap-1.10.5.tar.gz
cd libpcap-1.10.5

CC=arm-linux-musleabi-gcc \
AR=arm-linux-musleabi-ar \
CFLAGS="-Os -march=armv5te -marm -mfloat-abi=soft" \
./configure \
  --host=arm-linux-musleabi \
  --prefix=/opt/libpcap-armv5-musl \
  --with-pcap=linux \
  --disable-shared \
  --disable-dbus \
  --disable-bluetooth \
  --disable-rdma \
  --disable-usb \
  --without-libnl

make -j"$(nproc)"
make install



cd /root/src/netwatch

export LIBPCAP_LIBDIR=/opt/libpcap-armv5-musl/lib
export LIBPCAP_VER=1.10.5
export LIBRARY_PATH=/opt/libpcap-armv5-musl/lib${LIBRARY_PATH:+:$LIBRARY_PATH}

CC=arm-linux-musleabi-gcc \
RUSTFLAGS="-C linker=arm-linux-musleabi-gcc" \
cargo build --release --locked \
  --no-default-features \
  --target armv5te-unknown-linux-musleabi`
```


