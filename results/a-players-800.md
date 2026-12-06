# Load test: 800 players scenario=a
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081, http://localhost:8082]
Sessions started: 13318, HTTP unanswered=0
Metrics:
READY_TO_STARTED (5704 samples)  p50=3006.7764  p95=3072.4127  p99=3155.8923  max=3398.5661 ms
QUEUE_ACCEPTED (5464 samples)  p50=5.1159  p95=92.0269  p99=300.2241  max=606.5678 ms
GENERATOR_LAG (59121 samples)  p50=0.631134  p95=6.6562  p99=13.6057  max=61.5198 ms
READY_TO_ACK (5466 samples)  p50=2.3339  p95=29.1292  p99=117.6591  max=321.6806 ms
LAST_REP_TO_FINISHED (3061 samples)  p50=7.6833  p95=102.8978  p99=202.8481  max=419.2561 ms
REP_TO_ACK (56276 samples)  p50=3.2522  p95=87.0722  p99=192.2592  max=415.0298 ms
REPLICA_LAG: DIFFERENT_SERVER (27655 samples)  p50=0.5709  p95=3.6458  p99=12.7808  max=192.3332 ms
CONNECT (5462 samples)  p50=3.7953  p95=156.0677  p99=416.2094  max=586.7809 ms
QUEUE_TO_MATCH_FOUND (5442 samples)  p50=53.9651  p95=99.55  p99=158.2811  max=423.7267 ms
REPLICA_LAG: SAME_SERVER (28361 samples)  p50=0.0079  p95=0.4495  p99=2.6269  max=143.5429 ms
frame:READY_ACK: 5466
late-rep: 114
frame:REP_REJECTED: 46
frame:REP_ACCEPTED: 56230
rep-rejected:match-not-in-progress: 46
http:POST /api/queue:202: 5464
8082:hikaricp_connections_active (68 samples) max=3.0
8081:process_cpu_usage (68 samples) max=0.52
8081:game_ws_sessions (68 samples) max=434.0
8082:game_ws_sessions (68 samples) max=426.0
Active Sessions (59 samples) max=876.0
8081:hikaricp_connections_active (68 samples) max=2.0
8082:process_cpu_usage (68 samples) max=0.8083333333333333
GENERATOR_CPU_PERCENT (60 samples) max=9.03445751523571
8082:hikaricp_connections_pending (68 samples) max=0.0
8081:hikaricp_connections_pending (68 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 1382.0
  8081:jvm_gc_pause_seconds_count = 24.0
  8081:jvm_gc_pause_seconds_sum = 0.18299999999999994
  8082:game_matches_persist_failures_total = 0.0
  8082:game_ws_send_failures_total = 0.0
  8082:game_matches_opened_total = 1345.0
  8082:jvm_gc_pause_seconds_count = 23.0
  8082:jvm_gc_pause_seconds_sum = 0.17499999999999993
VERDICT: PASS
