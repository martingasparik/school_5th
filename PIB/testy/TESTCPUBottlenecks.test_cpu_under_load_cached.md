tests\test_bottlenecks.py:90: in test_cpu_under_load_cached
    assert result.total_requests > 0, "Should have completed requests"
E   AssertionError: Should have completed requests
E   assert 0 > 0
E    +  where 0 = LoadTestResult(success=True, duration=60.04458403587341, total_requests=0, total_failures=0, requests_per_second=0, avg_response_time=0, min_response_time=0, max_response_time=0, p50_response_time=0, p95_response_time=0, p99_response_time=0, error_rate=0, stats_history=[], errors=[]).total_requests
-------------------------------------------------------------------------------------------- Captured stdout setup ---------------------------------------------------------------------------------------------
Starting cached environment (with Varnish)...
Generating configuration files...
Configuration files generated
Waiting for Zabbix services... (30s)
Installing WordPress...
WordPress installed successfully
All services ready (including Zabbix)
⠏ All services are ready!

Services running:
  Varnish Cache: http://localhost:8080
  WordPress (direct): http://localhost:8081
  Zabbix Web: http://localhost:8082 (Admin/zabbix)

Warming up cache...
Cache warmup complete (verified 40% hit ratio)

============================================================
Starting test: test_cpu_under_load_cached
============================================================
--------------------------------------------------------------------------------------------- Captured stdout call ---------------------------------------------------------------------------------------------
Warming up cache...
Cache warmup complete (verified 40% hit ratio)
Metrics collection started
Starting load test: 100 users, 60s duration
Target: http://localhost:8080
  Load test completed ---------------------------------------- 100%
Metrics collection stopped

=== CPU Usage With Cache ===
ddos_mysql: 3.6%
ddos_wordpress: 34.0%
ddos_nginx: 5.5%
ddos_varnish: 2.5%

Varnish Max CPU: 2.5%
WordPress Max CPU: 34.0%