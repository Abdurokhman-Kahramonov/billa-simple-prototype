# Load test: 1200 players scenario=a
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081, http://localhost:8082]
Sessions started: 19894, HTTP unanswered=0
Metrics:
READY_TO_STARTED (8462 samples)  p50=3009.0632  p95=3142.0103  p99=3262.3415  max=3477.1609 ms
QUEUE_ACCEPTED (7894 samples)  p50=7.2258  p95=141.0587  p99=321.0584  max=662.5456 ms
GENERATOR_LAG (87251 samples)  p50=0.6045  p95=6.0844  p99=13.3364  max=68.7933 ms
READY_TO_ACK (7906 samples)  p50=3.2392  p95=50.2446  p99=127.6506  max=252.3357 ms
LAST_REP_TO_FINISHED (4529 samples)  p50=9.7183  p95=143.3687  p99=297.9585  max=509.8149 ms
REP_TO_ACK (83079 samples)  p50=4.3134  p95=140.9644  p99=271.1876  max=541.7108 ms
REPLICA_LAG: DIFFERENT_SERVER (39114 samples)  p50=0.5943  p95=5.2361  p99=15.5785  max=168.8507 ms
CONNECT (7892 samples)  p50=6.0403  p95=253.2591  p99=451.403  max=661.364 ms
QUEUE_TO_MATCH_FOUND (7884 samples)  p50=53.2351  p95=103.6065  p99=183.6916  max=410.9897 ms
REPLICA_LAG: SAME_SERVER (43572 samples)  p50=0.0093  p95=0.6527  p99=4.343  max=122.0363 ms
frame:READY_ACK: 7906
late-rep: 279
frame:REP_REJECTED: 146
frame:REP_ACCEPTED: 82933
rep-rejected:match-not-in-progress: 73
rep-rejected:too-fast: 73
http:POST /api/queue:202: 7894
8082:hikaricp_connections_active (68 samples) max=1.0
8081:process_cpu_usage (68 samples) max=0.585
8081:game_ws_sessions (68 samples) max=601.0
8082:game_ws_sessions (68 samples) max=593.0
Active Sessions (59 samples) max=1204.0
8081:hikaricp_connections_active (68 samples) max=2.0
8082:process_cpu_usage (68 samples) max=0.555
GENERATOR_CPU_PERCENT (60 samples) max=10.670439917440735
8082:hikaricp_connections_pending (68 samples) max=0.0
8081:hikaricp_connections_pending (68 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 1934.0
  8081:jvm_gc_pause_seconds_count = 22.0
  8081:jvm_gc_pause_seconds_sum = 0.2599999999999998
  8082:game_matches_persist_failures_total = 0.0
  8082:game_ws_send_failures_total = 0.0
  8082:game_matches_opened_total = 1963.0
  8082:jvm_gc_pause_seconds_count = 22.0
  8082:jvm_gc_pause_seconds_sum = 0.2560000000000002
FAILURE because: REP_TO_ACK p95 > 100.0 ms
FAILURE because: REP_TO_ACK p99 > 200.0 ms
VERDICT: FAILURE
