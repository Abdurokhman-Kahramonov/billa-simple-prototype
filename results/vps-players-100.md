# Load test: 100 players scenario=vps
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081]
Sessions started: 1632, HTTP unanswered=0
Metrics:
READY_TO_STARTED (676 samples)  p50=3010.0682  p95=3025.8679  p99=3064.2314  max=3136.9865 ms
QUEUE_ACCEPTED (638 samples)  p50=7.9663  p95=37.2863  p99=93.3071  max=247.9685 ms
GENERATOR_LAG (7014 samples)  p50=7.487855  p95=14.507  p99=15.6453  max=32.1415 ms
READY_TO_ACK (640 samples)  p50=3.04  p95=19.1923  p99=37.8615  max=76.0057 ms
LAST_REP_TO_FINISHED (365 samples)  p50=19.29  p95=34.7127  p99=66.0041  max=147.4211 ms
REP_TO_ACK (6694 samples)  p50=12.6834  p95=33.4036  p99=95.2726  max=269.0279 ms
CONNECT (638 samples)  p50=5.6717  p95=35.9537  p99=93.4726  max=306.0505 ms
QUEUE_TO_MATCH_FOUND (640 samples)  p50=58.5913  p95=103.6803  p99=115.2499  max=168.6197 ms
REPLICA_LAG: SAME_SERVER (6601 samples)  p50=-0.0042  p95=0.3616  p99=1.0371  max=33.0943 ms
frame:READY_ACK: 640
late-rep: 1
frame:REP_REJECTED: 10
frame:REP_ACCEPTED: 6684
rep-rejected:match-not-in-progress: 10
http:POST /api/queue:202: 638
8081:process_cpu_usage (86 samples) max=0.37092731829573933
8081:game_ws_sessions (86 samples) max=104.0
Active Sessions (59 samples) max=102.0
8081:hikaricp_connections_active (86 samples) max=1.0
GENERATOR_CPU_PERCENT (60 samples) max=5.7561063111885895
8081:hikaricp_connections_pending (86 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 316.0
  8081:jvm_gc_pause_seconds_count = 7.0
  8081:jvm_gc_pause_seconds_sum = 0.05199999999999999
VERDICT: PASS
