# Load test: 300 players scenario=vps
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081]
Sessions started: 4968, HTTP unanswered=0
Metrics:
READY_TO_STARTED (2080 samples)  p50=3008.8053  p95=3051.2106  p99=3150.8623  max=3233.662 ms
QUEUE_ACCEPTED (1958 samples)  p50=7.5371  p95=50.3542  p99=120.8904  max=476.5565 ms
GENERATOR_LAG (21509 samples)  p50=5.5952  p95=14.0097  p99=15.5468  max=193.5677 ms
READY_TO_ACK (1964 samples)  p50=3.2105  p95=32.436  p99=136.7501  max=464.4232 ms
LAST_REP_TO_FINISHED (1121 samples)  p50=18.017  p95=55.8716  p99=386.0414  max=537.7575 ms
REP_TO_ACK (20511 samples)  p50=12.5173  p95=51.8016  p99=222.8631  max=600.304 ms
CONNECT (1958 samples)  p50=6.059  p95=53.773  p99=268.3521  max=640.2038 ms
QUEUE_TO_MATCH_FOUND (1961 samples)  p50=55.9847  p95=102.5373  p99=132.4367  max=514.0015 ms
REPLICA_LAG: SAME_SERVER (20250 samples)  p50=0.0052  p95=0.5121  p99=2.2626  max=44.6947 ms
frame:READY_ACK: 1964
late-rep: 23
frame:REP_REJECTED: 44
frame:REP_ACCEPTED: 20467
rep-rejected:match-not-in-progress: 40
rep-rejected:too-fast: 4
http:POST /api/queue:202: 1958
8081:process_cpu_usage (98 samples) max=0.30952380952380953
8081:game_ws_sessions (98 samples) max=318.0
Active Sessions (59 samples) max=310.0
8081:hikaricp_connections_active (98 samples) max=5.0
GENERATOR_CPU_PERCENT (60 samples) max=5.852449796156208
8081:hikaricp_connections_pending (98 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 971.0
  8081:jvm_gc_pause_seconds_count = 19.0
  8081:jvm_gc_pause_seconds_sum = 0.18799999999999994
FAILURE because: REP_TO_ACK p99 > 200.0 ms
VERDICT: FAILURE
