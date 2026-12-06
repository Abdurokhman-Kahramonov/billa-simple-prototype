# Load test: 250 players scenario=vps
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081]
Sessions started: 4186, HTTP unanswered=0
Metrics:
READY_TO_STARTED (1808 samples)  p50=3008.467  p95=3033.6615  p99=3116.1666  max=3175.1123 ms
QUEUE_ACCEPTED (1712 samples)  p50=7.735  p95=53.9167  p99=115.7447  max=414.1044 ms
GENERATOR_LAG (18768 samples)  p50=7.1764  p95=14.1526  p99=15.1644  max=37.0698 ms
READY_TO_ACK (1712 samples)  p50=3.1724  p95=22.1573  p99=40.4692  max=112.7644 ms
LAST_REP_TO_FINISHED (968 samples)  p50=18.1637  p95=53.9589  p99=106.1786  max=202.7095 ms
REP_TO_ACK (17902 samples)  p50=13.6194  p95=43.1699  p99=122.9883  max=226.5467 ms
CONNECT (1712 samples)  p50=6.1819  p95=60.2926  p99=179.8399  max=344.4659 ms
QUEUE_TO_MATCH_FOUND (1704 samples)  p50=57.4103  p95=101.7055  p99=128.3668  max=195.8763 ms
REPLICA_LAG: SAME_SERVER (17714 samples)  p50=0.0044  p95=0.5338  p99=2.7917  max=55.6733 ms
frame:READY_ACK: 1712
late-rep: 10
frame:REP_REJECTED: 34
frame:REP_ACCEPTED: 17868
rep-rejected:match-not-in-progress: 34
http:POST /api/queue:202: 1712
8081:process_cpu_usage (68 samples) max=0.275
8081:game_ws_sessions (68 samples) max=260.0
Active Sessions (59 samples) max=260.0
8081:hikaricp_connections_active (68 samples) max=2.0
GENERATOR_CPU_PERCENT (60 samples) max=9.71231078253228
8081:hikaricp_connections_pending (68 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 849.0
  8081:jvm_gc_pause_seconds_count = 15.0
  8081:jvm_gc_pause_seconds_sum = 0.16300000000000026
VERDICT: PASS
