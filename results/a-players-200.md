# Load test: 200 players scenario=a
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081, http://localhost:8082]
Sessions started: 3330, HTTP unanswered=0
Metrics:
READY_TO_STARTED (1422 samples)  p50=3008.5506  p95=3036.9655  p99=3169.3469  max=3276.4532 ms
QUEUE_ACCEPTED (1366 samples)  p50=5.7749  p95=46.5342  p99=145.8264  max=265.2584 ms
GENERATOR_LAG (14768 samples)  p50=0.6917  p95=5.3911  p99=13.183  max=15.9149 ms
READY_TO_ACK (1368 samples)  p50=2.3447  p95=23.337  p99=69.1231  max=190.8363 ms
LAST_REP_TO_FINISHED (773 samples)  p50=9.6778  p95=43.4609  p99=151.3113  max=274.1954 ms
REP_TO_ACK (14116 samples)  p50=3.752  p95=42.3047  p99=150.0219  max=310.6931 ms
REPLICA_LAG: DIFFERENT_SERVER (6491 samples)  p50=0.6285  p95=2.2643  p99=7.7179  max=49.2642 ms
CONNECT (1366 samples)  p50=4.4305  p95=54.4334  p99=229.325  max=394.7743 ms
QUEUE_TO_MATCH_FOUND (1367 samples)  p50=51.9668  p95=101.4047  p99=184.4275  max=312.0343 ms
REPLICA_LAG: SAME_SERVER (7483 samples)  p50=0.0058  p95=0.3139  p99=1.6041  max=30.0089 ms
late-rep: 11
frame:READY_ACK: 1368
frame:REP_REJECTED: 10
frame:REP_ACCEPTED: 14106
rep-rejected:match-not-in-progress: 10
http:POST /api/queue:202: 1366
8082:hikaricp_connections_active (69 samples) max=1.0
8081:process_cpu_usage (69 samples) max=0.2
8081:game_ws_sessions (69 samples) max=106.0
8082:game_ws_sessions (69 samples) max=114.0
Active Sessions (59 samples) max=206.0
8081:hikaricp_connections_active (69 samples) max=2.0
8082:process_cpu_usage (69 samples) max=0.2
GENERATOR_CPU_PERCENT (60 samples) max=7.301840051395117
8082:hikaricp_connections_pending (69 samples) max=0.0
8081:hikaricp_connections_pending (69 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 341.0
  8081:jvm_gc_pause_seconds_count = 6.0
  8081:jvm_gc_pause_seconds_sum = 0.04899999999999999
  8082:game_matches_persist_failures_total = 0.0
  8082:game_ws_send_failures_total = 0.0
  8082:game_matches_opened_total = 343.0
  8082:jvm_gc_pause_seconds_count = 6.0
  8082:jvm_gc_pause_seconds_sum = 0.030999999999999972
VERDICT: PASS
