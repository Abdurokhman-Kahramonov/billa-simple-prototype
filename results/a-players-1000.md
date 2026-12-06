# Load test: 1000 players scenario=a
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081, http://localhost:8082]
Sessions started: 16676, HTTP unanswered=0
Metrics:
READY_TO_STARTED (7152 samples)  p50=3008.5951  p95=3092.5449  p99=3174.4027  max=3266.2216 ms
QUEUE_ACCEPTED (6811 samples)  p50=6.8243  p95=122.8656  p99=244.6995  max=462.1485 ms
GENERATOR_LAG (74352 samples)  p50=0.611  p95=6.7377  p99=13.6284  max=55.6635 ms
READY_TO_ACK (6820 samples)  p50=2.9481  p95=50.9727  p99=130.187  max=212.0056 ms
LAST_REP_TO_FINISHED (3877 samples)  p50=9.2937  p95=93.8419  p99=173.8459  max=347.8128 ms
REP_TO_ACK (70830 samples)  p50=3.9406  p95=90.9164  p99=178.3416  max=297.0998 ms
REPLICA_LAG: DIFFERENT_SERVER (33741 samples)  p50=0.5876  p95=4.9729  p99=15.2315  max=136.3874 ms
CONNECT (6806 samples)  p50=5.4837  p95=179.3675  p99=305.7012  max=500.9745 ms
QUEUE_TO_MATCH_FOUND (6796 samples)  p50=52.4552  p95=102.7204  p99=184.2685  max=375.6299 ms
REPLICA_LAG: SAME_SERVER (36776 samples)  p50=0.0088  p95=0.5753  p99=4.0115  max=81.8203 ms
frame:READY_ACK: 6820
late-rep: 154
frame:REP_REJECTED: 70
frame:REP_ACCEPTED: 70760
rep-rejected:match-not-in-progress: 70
http:POST /api/queue:202: 6811
8082:hikaricp_connections_active (109 samples) max=4.0
8081:process_cpu_usage (109 samples) max=0.535
8081:game_ws_sessions (109 samples) max=519.0
8082:game_ws_sessions (109 samples) max=513.0
Active Sessions (59 samples) max=1040.0
8081:hikaricp_connections_active (109 samples) max=3.0
8082:process_cpu_usage (109 samples) max=0.47
GENERATOR_CPU_PERCENT (60 samples) max=13.185413143110617
8082:hikaricp_connections_pending (109 samples) max=0.0
8081:hikaricp_connections_pending (109 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 1675.0
  8081:jvm_gc_pause_seconds_count = 20.0
  8081:jvm_gc_pause_seconds_sum = 0.22199999999999998
  8082:game_matches_persist_failures_total = 0.0
  8082:game_ws_send_failures_total = 0.0
  8082:game_matches_opened_total = 1680.0
  8082:jvm_gc_pause_seconds_count = 19.0
  8082:jvm_gc_pause_seconds_sum = 0.22799999999999976
VERDICT: PASS
