# Load test: 1100 players scenario=a
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081, http://localhost:8082]
Sessions started: 18328, HTTP unanswered=0
Metrics:
READY_TO_STARTED (7802 samples)  p50=3009.4098  p95=3055.6504  p99=3143.557  max=3227.1602 ms
QUEUE_ACCEPTED (7426 samples)  p50=6.6922  p95=77.4947  p99=199.7028  max=408.9077 ms
GENERATOR_LAG (81069 samples)  p50=0.6023  p95=6.524  p99=13.5166  max=85.7597 ms
READY_TO_ACK (7428 samples)  p50=2.9121  p95=43.9989  p99=104.0728  max=190.461 ms
LAST_REP_TO_FINISHED (4212 samples)  p50=9.5787  p95=63.8121  p99=152.1016  max=231.4922 ms
REP_TO_ACK (77258 samples)  p50=3.7917  p95=51.9868  p99=144.5208  max=244.5225 ms
REPLICA_LAG: DIFFERENT_SERVER (36755 samples)  p50=0.5962  p95=4.3227  p99=12.3842  max=116.75 ms
CONNECT (7426 samples)  p50=5.2784  p95=96.51  p99=237.0632  max=392.816 ms
QUEUE_TO_MATCH_FOUND (7387 samples)  p50=56.247  p95=106.9731  p99=164.2875  max=288.6059 ms
REPLICA_LAG: SAME_SERVER (40204 samples)  p50=0.0082  p95=0.5276  p99=2.8776  max=83.4394 ms
frame:READY_ACK: 7428
late-rep: 100
frame:REP_REJECTED: 72
frame:REP_ACCEPTED: 77186
rep-rejected:match-not-in-progress: 72
http:POST /api/queue:202: 7426
8082:hikaricp_connections_active (71 samples) max=4.0
8081:process_cpu_usage (71 samples) max=0.5055555555555555
8081:game_ws_sessions (71 samples) max=602.0
8082:game_ws_sessions (71 samples) max=608.0
Active Sessions (59 samples) max=1226.0
8081:hikaricp_connections_active (71 samples) max=4.0
8082:process_cpu_usage (71 samples) max=0.505
GENERATOR_CPU_PERCENT (60 samples) max=12.1645443231636
8081:hikaricp_connections_pending (71 samples) max=0.0
8082:hikaricp_connections_pending (71 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 1824.0
  8081:jvm_gc_pause_seconds_count = 21.0
  8081:jvm_gc_pause_seconds_sum = 0.23500000000000032
  8082:game_matches_persist_failures_total = 0.0
  8082:game_ws_send_failures_total = 0.0
  8082:game_matches_opened_total = 1838.0
  8082:jvm_gc_pause_seconds_count = 20.0
  8082:jvm_gc_pause_seconds_sum = 0.2559999999999998
VERDICT: PASS
