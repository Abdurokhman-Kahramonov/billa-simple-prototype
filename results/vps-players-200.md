# Load test: 200 players scenario=vps
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081]
Sessions started: 3330, HTTP unanswered=0
Metrics:
READY_TO_STARTED (1422 samples)  p50=3008.9039  p95=3026.4384  p99=3056.0986  max=3193.4905 ms
QUEUE_ACCEPTED (1358 samples)  p50=6.5945  p95=38.8204  p99=110.9702  max=344.153 ms
GENERATOR_LAG (14786 samples)  p50=7.2551  p95=14.2891  p99=15.412  max=188.8293 ms
READY_TO_ACK (1364 samples)  p50=2.8145  p95=17.5818  p99=56.0805  max=99.9422 ms
LAST_REP_TO_FINISHED (772 samples)  p50=18.2896  p95=47.7972  p99=139.1698  max=338.5284 ms
REP_TO_ACK (14110 samples)  p50=12.7258  p95=34.6523  p99=83.9289  max=400.3581 ms
CONNECT (1356 samples)  p50=5.3532  p95=42.1425  p99=105.5588  max=349.3099 ms
QUEUE_TO_MATCH_FOUND (1363 samples)  p50=51.8359  p95=102.137  p99=114.0867  max=168.161 ms
REPLICA_LAG: SAME_SERVER (13950 samples)  p50=0.0042  p95=0.4206  p99=1.6911  max=315.4203 ms
frame:READY_ACK: 1364
late-rep: 11
frame:REP_REJECTED: 33
frame:REP_ACCEPTED: 14077
rep-rejected:match-not-in-progress: 28
rep-rejected:too-fast: 5
http:POST /api/queue:202: 1358
harness:send-failed:IllegalStateException: 1
8081:process_cpu_usage (68 samples) max=0.4327868852459017
8081:game_ws_sessions (68 samples) max=208.0
Active Sessions (59 samples) max=212.0
8081:hikaricp_connections_active (68 samples) max=1.0
GENERATOR_CPU_PERCENT (60 samples) max=10.03956534243224
8081:hikaricp_connections_pending (68 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 674.0
  8081:jvm_gc_pause_seconds_count = 17.0
  8081:jvm_gc_pause_seconds_sum = 0.15500000000000003
VERDICT: PASS
