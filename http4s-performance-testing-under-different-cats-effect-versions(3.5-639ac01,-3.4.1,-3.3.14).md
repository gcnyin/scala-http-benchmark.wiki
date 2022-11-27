# http4s performance testing under different cats-effect versions

http4s version: 0.23.16

CPU: Intel i5 12400f

Memory: 8GB

Warmup 60s

## ce 3.5-639ac01

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.30ms    4.88ms 292.89ms   95.36%
    Req/Sec    11.35k     1.99k   37.73k    83.15%
  6767183 requests in 1.00m, 0.97GB read
Requests/sec: 112615.63
Transfer/sec:     16.54MB
```

## ce 3.4.1

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     5.58ms    6.13ms 376.49ms   91.32%
    Req/Sec     4.06k   495.67     8.27k    81.59%
  2414007 requests in 1.00m, 354.54MB read
  Socket errors: connect 0, read 0, write 0, timeout 1
Requests/sec:  40213.43
Transfer/sec:      5.91MB
```

## ce 3.3.14 (default)

```
Running 1m test @ http://127.0.0.1:8080
  10 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     5.17ms    4.34ms 126.00ms   76.66%
    Req/Sec     4.33k   422.55    11.70k    77.56%
  2582266 requests in 1.00m, 379.25MB read
Requests/sec:  43007.63
Transfer/sec:      6.32MB
```
