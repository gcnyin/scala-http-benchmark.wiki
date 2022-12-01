```
dev.zio:zio-http:0.0.3
```

Intel i5 12400f

Memory 1GB

warmup 60s

```
wrk -t10 -c200 -d60s "http://127.0.0.1:8080"
```

# 1 core

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    12.51ms   16.07ms  98.79ms   82.14%
    Req/Sec     3.40k     1.53k   33.22k    70.72%
  2033381 requests in 1.00m, 151.26MB read
Requests/sec:  33834.41
Transfer/sec:      2.52MB
```

# 2 cores

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.12ms    2.83ms  53.73ms   94.60%
    Req/Sec    12.40k     1.38k   31.93k    72.60%
  7413599 requests in 1.00m, 551.47MB read
  Socket errors: connect 0, read 0, write 0, timeout 23
Requests/sec: 123504.95
Transfer/sec:      9.19MB
```
