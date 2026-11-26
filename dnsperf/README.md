Source: [dnsperf](https://codeberg.org/DNS-OARC/dnsperf/)

results:

	file ./dnsperf
	./dnsperf: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), statically linked, stripped


```
dnsperf -h
Usage: dnsperf [-f family] [-m mode] [-s server_addr] [-p port]
               [-a local_addr] [-x local_port] [-d datafile] [-c clients]
               [-T threads] [-n maxruns] [-l timelimit] [-b buffer_size]
               [-t timeout] [-e] [-E code:value] [-D]
               [-y [alg:]name:secret] [-q num_queries] [-Q max_qps]
               [-S stats_interval] [-u] [-B] [-v] [-j] [-W] [-h] [-H]
               [-O]
  -f address family of DNS transport, inet or inet6 (default: any)
  -m set transport mode: udp, tcp, dot or doh (default: udp)
  -s the server to query (default: 127.0.0.1)
  -p the port on which to query the server (default: udp/tcp 53, DoT 853 or DoH 443)
  -a the local address from which to send queries
  -x the local port from which to send queries (default: 0)
  -d the input data file (default: stdin)
  -c the number of clients to act as
  -T the number of threads to run
  -n run through input at most N times
  -l run for at most this many seconds
  -b socket send/receive buffer size in kilobytes
  -t the timeout for query completion in seconds (default: 5)
  -e enable EDNS 0
  -E send EDNS option
  -D set the DNSSEC OK bit (implies EDNS)
  -y the TSIG algorithm, name and secret (base64)
  -q the maximum number of queries outstanding (default: 100)
  -Q limit the number of queries per second
  -S print qps statistics every N seconds
  -u send dynamic updates instead of queries
  -B read input file as TCP-stream binary format
  -v verbose: report each query and additional information to stdout
  -j use JSON output for run information and statistics
  -W log warnings and errors to stdout instead of stderr
  -h print this help
  -H print long options help
  -O set long options: <name>=<value>

dnsperf -v
DNS Performance Testing Tool
Version 2.16.0

[Status] Command line: dnsperf -v
[Status] Sending queries (to 127.0.0.1:53)
[Status] Started at: Thu Nov 26 10:10:52 2026
[Status] Stopping after 1 run through file
```

Compile note:

```bash
build-dnsperf-armv5te.sh
```

