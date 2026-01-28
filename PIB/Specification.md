final: [[Specification_Gasparik_Martin_127153.pdf]]
## Introduction
My project will be focusing how we can strengthen the resistance of website against Distributed Denial of Service (DDOS) using cache. DDOS attacks aim to overwhelm a web infrastructure, lowering performance or total service unavailability.
Caching can significantly reduce the effects of DDOS and such attacks by reducing the number of requests reaching backend systems.
The goal is to analyse, implement, compare resistance without caching and with caching (+ compare with various cache memories) and evaluate these caching strategies that improve performance scalability and attack resistance.
All tests and experiments will be performed within a VirtualBox environment.
## Objectives to Analyze
1. Analyze different types of DDOS attacks relevant to web applications
2. Identify performance bottlenecks using both black-box and white-box testing methods
3. Deploy and configure a caching to reduce performance loss during simulation
4. Compare and Evaluate cache effectiveness on different types of content and cache memories
5. Monitoring to analyzing the performance
## Focus Areas
**Setup.** I will create a virtual environment using VirtualBox (with Ubuntu as OS) for web server cache and database. 
**Web App.** Afterwards a CMS as the test app PrestaShop or WordPress (I will pick 1 from these two, didn't compare them yet) will be  deployed. 
**Load Testing.** I will simulate DDOS attacks using ApacheBench. 
**Cache Deployment.** Varnish Cache will be used and for **Monitoring** I will use Nagios for system monitoring and log analysis. 
___
## Methodology
1. Environment Setup
	- Install Virtual Box and setup os here.
2. Baseline Testing (without caching)
	- Perform load tests without caching to determine baseline performance.
    - Record metrics such as response time, requests per second, CPU/memory utilization.
3. Profiling and Bottleneck Identification
	- Use white-box profiling to locate limits in the web, database, and network layers.
	- Apply black-box testing to observe external behaviour under load.
4. Cache Deployment and testing with cache on
	- Configure Varnish
	- Tune cache rules for static, pseudo-static, and dynamic content.
	- Repeat tests but with caching on
	- Compare results using different cache memories
5. Monitoring, Comparison and Analysis
	- Setup monitoring tools
	- Analyze logs and cache hit ratios. 
	- Evaluate vulnerability and cache-related security issues.

___
## Tools
Virtual Machine: Oracle VirtualBox
Web Server: Apache
CMS: PrestaShop or WordPress (I will pick 1 from these two, didn't compare them yet)
Cache System: Varnish Cache
Monitoring tools: Nagios
Testing tools: ApacheBench
Profiling tools: apachetop...
DB: Mysql
___

## Timeline:
### 1st Presentation
- research for literature - *1st-4rd week*
- Setup VirtualBox - *5th week*
	- Working testbed with web and cache servers
- Baseline testing - without caching *6th week*
	- initial test results and bottleneck dentification
### 2nd Presentation
- Cache deployment and tuning - *7th-8th week*
	- Varnish setup
- Comparison of Caching and non-caching *9th week*
- Monitoring *10th week*
- Final analysis *11th week*
___
