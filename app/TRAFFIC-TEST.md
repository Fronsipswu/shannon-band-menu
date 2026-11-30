# Test-script status throughput

The status text uses the HTTP payload byte counter in
`network/TrafficTest.kt`, independently of DIAG. Each download worker counts
bytes returned by `InputStream.read`; all workers share one atomic counter.
Every 500 ms the reporter records `(time, bytes)` and shows the rate over the
most recent two seconds (`RateWindow`):

```
Mbps = (bytesNow - bytesAtWindowStart) * 8 / elapsedSeconds / 1e6
```

The window start is the newest sample at least two seconds old; before two
seconds have passed it is the first sample, so a test does not start near zero.
The status line shows each new value directly, without animating between
values: easing through every intermediate number made large changes count up or
down digit by digit, which was distracting.

Earlier versions showed a one-second rate, as public QBM does. On a Pixel 9 Pro
Fold download test (2 streams, 25 MB Ookla responses) the phone's own `rmnet1`
receive counter showed that this swing is real delivery variation: one-second
windows ranged 128–308 Mbps (5th–95th percentile, median 226) over the same two
reused connections. A two-second window reduces step-to-step change by about a
third; multi-second dips remain visible, now as gradual slides.

The interval includes request setup, retries and server pauses; the reading is a
short-window payload rate, not a whole-test average or DIAG PHY rate. The display
always shows one decimal place.

Android's `HttpURLConnection` requests gzip and transparently decompresses it
unless Accept-Encoding is explicitly set. Counting that decoded stream can
inflate a speed reading for compressible responses. SBM now requests
`Accept-Encoding: identity`, which also disables automatic decompression.
There is no body decoding in the traffic generator. QBM's reviewed source
does not set this header. This is a verified API risk; the user's reported
intermittent difference has not been reproduced on the phone.

Reference: [Android HttpURLConnection, Performance](https://developer.android.com/reference/java/net/HttpURLConnection).

`TrafficTestTest.parallelDownloadRateMatchesReceivedPayloadRate` runs two
paced localhost streams and compares each displayed rate after three seconds
with the server's independently counted writes over the same two-second window,
within 10%. `rateWindowAveragesTheLastWindowAndSmoothsShortStalls` checks the
window arithmetic, the startup window and a short stall. The download test
also checks that every request specifies identity encoding. These checks
generate only PC loopback traffic. No agent-initiated cellular test or request
to the user's configured endpoint was used for this comparison.
