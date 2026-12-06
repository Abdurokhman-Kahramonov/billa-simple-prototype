# Load test: 100 players scenario=a
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081, http://localhost:8082]
Sessions started: 1632, HTTP unanswered=0
Metrics:
READY_TO_STARTED (676 samples)  p50=3010.6889  p95=3048.2756  p99=3208.6905  max=3482.8491 ms
QUEUE_ACCEPTED (638 samples)  p50=7.0257  p95=45.164  p99=255.1374  max=453.7268 ms
GENERATOR_LAG (7025 samples)  p50=0.7147  p95=5.618  p99=13.2754  max=15.8617 ms
READY_TO_ACK (638 samples)  p50=2.6473  p95=26.0616  p99=188.4005  max=436.1125 ms
LAST_REP_TO_FINISHED (365 samples)  p50=12.2205  p95=42.8075  p99=154.5693  max=225.9058 ms
REP_TO_ACK (6703 samples)  p50=4.0179  p95=39.6524  p99=182.427  max=500.365 ms
REPLICA_LAG: DIFFERENT_SERVER (3212 samples)  p50=0.736  p95=2.2494  p99=6.8794  max=59.231 ms
CONNECT (638 samples)  p50=5.4576  p95=72.4094  p99=208.993  max=633.5667 ms
QUEUE_TO_MATCH_FOUND (636 samples)  p50=54.768  p95=103.1538  p99=204.8215  max=321.2497 ms
REPLICA_LAG: SAME_SERVER (3438 samples)  p50=0.0013  p95=0.262  p99=1.3267  max=53.3134 ms
frame:READY_ACK: 638
late-rep: 3
frame:REP_REJECTED: 6
frame:REP_ACCEPTED: 6697
rep-rejected:match-not-in-progress: 6
http:POST /api/queue:202: 638
8082:hikaricp_connections_active (67 samples) max=1.0
8081:process_cpu_usage (67 samples) max=0.46
8081:game_ws_sessions (67 samples) max=59.0
8082:game_ws_sessions (67 samples) max=64.0
Active Sessions (59 samples) max=110.0
8081:hikaricp_connections_active (67 samples) max=1.0
8082:process_cpu_usage (67 samples) max=0.19
GENERATOR_CPU_PERCENT (60 samples) max=5.658149534415359
8081:hikaricp_connections_pending (67 samples) max=0.0
8082:hikaricp_connections_pending (67 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 163.0
  8081:jvm_gc_pause_seconds_count = 3.0
  8081:jvm_gc_pause_seconds_sum = 0.026999999999999996
  8082:game_matches_persist_failures_total = 0.0
  8082:game_ws_send_failures_total = 0.0
  8082:game_matches_opened_total = 153.0
  8082:jvm_gc_pause_seconds_count = 3.0
  8082:jvm_gc_pause_seconds_sum = 0.026999999999999996
VERDICT: PASS
