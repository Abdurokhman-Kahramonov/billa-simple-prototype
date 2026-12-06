# Load test: 400 players scenario=a
seed=42, warmup=90s, steady=60s
servers=[http://localhost:8081, http://localhost:8082]
Sessions started: 6616, HTTP unanswered=0
Metrics:
READY_TO_STARTED (2778 samples)  p50=3006.7425  p95=3039.2967  p99=3127.8505  max=3193.0881 ms
QUEUE_ACCEPTED (2624 samples)  p50=5.5133  p95=32.6336  p99=110.6374  max=311.3165 ms
GENERATOR_LAG (28770 samples)  p50=0.6731  p95=7.1627  p99=13.6676  max=21.9674 ms
READY_TO_ACK (2626 samples)  p50=2.1106  p95=14.0988  p99=55.0206  max=214.8598 ms
LAST_REP_TO_FINISHED (1497 samples)  p50=8.1037  p95=49.2683  p99=163.8255  max=260.0606 ms
REP_TO_ACK (27429 samples)  p50=3.3313  p95=33.1711  p99=161.4932  max=256.0272 ms
REPLICA_LAG: DIFFERENT_SERVER (13499 samples)  p50=0.5805  p95=2.1883  p99=6.1427  max=58.0302 ms
CONNECT (2624 samples)  p50=3.9345  p95=46.5438  p99=215.3862  max=393.5313 ms
QUEUE_TO_MATCH_FOUND (2626 samples)  p50=51.2285  p95=100.0506  p99=124.0896  max=265.9172 ms
REPLICA_LAG: SAME_SERVER (13702 samples)  p50=0.0069  p95=0.3545  p99=1.2595  max=54.0799 ms
frame:READY_ACK: 2626
late-rep: 29
frame:REP_REJECTED: 28
frame:REP_ACCEPTED: 27401
rep-rejected:match-not-in-progress: 28
http:POST /api/queue:202: 2624
8082:hikaricp_connections_active (68 samples) max=2.0
8081:process_cpu_usage (68 samples) max=0.365
8081:game_ws_sessions (68 samples) max=197.0
8082:game_ws_sessions (68 samples) max=222.0
Active Sessions (59 samples) max=414.0
8081:hikaricp_connections_active (68 samples) max=1.0
8082:process_cpu_usage (68 samples) max=0.28
GENERATOR_CPU_PERCENT (60 samples) max=10.056569388703013
8081:hikaricp_connections_pending (68 samples) max=0.0
8082:hikaricp_connections_pending (68 samples) max=0.0
Server counters (change since warm-up ended):
  8081:game_matches_persist_failures_total = 0.0
  8081:game_ws_send_failures_total = 0.0
  8081:game_matches_opened_total = 649.0
  8081:jvm_gc_pause_seconds_count = 15.0
  8081:jvm_gc_pause_seconds_sum = 0.09799999999999998
  8082:game_matches_persist_failures_total = 0.0
  8082:game_ws_send_failures_total = 0.0
  8082:game_matches_opened_total = 654.0
  8082:jvm_gc_pause_seconds_count = 15.0
  8082:jvm_gc_pause_seconds_sum = 0.09699999999999998
VERDICT: PASS
