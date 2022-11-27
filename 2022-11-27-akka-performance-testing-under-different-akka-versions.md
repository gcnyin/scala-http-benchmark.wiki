# akka performance testing under different cats-effect versions

CPU: Intel i5 12400f

Memory: 8GB

Warmup 60s

## akka 2.8.0-M1 akka-http 10.5.0-M1

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.14ms    9.04ms 431.06ms   99.58%
    Req/Sec    39.05k     5.53k   62.02k    75.92%
  23226545 requests in 1.00m, 3.44GB read
  Socket errors: connect 0, read 0, write 0, timeout 103
Requests/sec: 386695.58
Transfer/sec:     58.64MB
```

## akka 2.7.0 akka-http 10.4.0

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.15ms    8.65ms 438.35ms   99.37%
    Req/Sec    37.83k     5.92k   61.74k    75.13%
  22501928 requests in 1.00m, 3.27GB read
  Socket errors: connect 0, read 0, write 0, timeout 303
Requests/sec: 374642.06
Transfer/sec:     55.74MB
```
