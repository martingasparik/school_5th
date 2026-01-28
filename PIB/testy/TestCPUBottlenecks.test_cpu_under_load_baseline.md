tests\test_bottlenecks.py:53: in test_cpu_under_load_baseline
    assert result.total_requests > 0, "Should have completed requests"
E   AssertionError: Should have completed requests
E   assert 0 > 0
E    +  where 0 = LoadTestResult(success=True, duration=60.07356929779053, total_requests=0, total_failures=0, requests_per_second=0, avg_response_time=0, min_response_time=0, max_response_time=0, p50_response_time=0, p95_response_time=0, p99_response_time=0, error_rate=0, stats_history=[], errors=[]).total_requests
-------------------------------------------------------------------------------------------- Captured stdout setup ---------------------------------------------------------------------------------------------
Loaded scenario: light
Configuration loaded successfully
Starting baseline environment (no cache)...
Generating configuration files...
Configuration files generated
Waiting for Zabbix services... (30s)
Installing WordPress...
WordPress installed successfully
All services ready (including Zabbix)
⠇ All services are ready!

Services running:
  WordPress (direct): http://localhost:8081
  Zabbix Web: http://localhost:8082 (Admin/zabbix)


============================================================
Starting test: test_cpu_under_load_baseline
============================================================
--------------------------------------------------------------------------------------------- Captured stdout call ---------------------------------------------------------------------------------------------
Metrics collection started
Starting load test: 100 users, 60s duration
Target: http://localhost:8081
  Load test completed ---------------------------------------- 100%
Metrics collection stopped

=== CPU Usage Without Cache ===
ddos_mysql: 10.2%
ddos_wordpress: 12.8%
ddos_nginx: 1.4%

WordPress Max CPU: 12.8%
Nginx Max CPU: 1.4%