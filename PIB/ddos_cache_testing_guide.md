# DDoS Resistance Testing with Cache - Complete Guide

## Prerequisites
- VirtualBox installed on your host machine
- At least 8GB RAM and 20GB free disk space
- Basic command line knowledge

---

## Phase 1: Environment Setup (Week 5)

### Step 1: Install Ubuntu on VirtualBox

1. **Download Ubuntu Server 22.04 LTS**
   - Go to ubuntu.com/download/server
   - Download the ISO file

2. **Create Virtual Machine**
   - Open VirtualBox → New
   - Name: "WebServer"
   - Type: Linux, Ubuntu (64-bit)
   - RAM: 4GB (4096 MB)
   - Hard Disk: 20GB, VDI, Dynamically allocated
   - Start VM and select the Ubuntu ISO

3. **Install Ubuntu**
   - Follow installer (choose default options)
   - Create user: webadmin
   - Install OpenSSH server (select during installation)

4. **Configure Network**
   ```bash
   # After installation, login and update
   sudo apt update && sudo apt upgrade -y
   
   # Install useful tools
   sudo apt install -y net-tools htop curl wget git
   ```

### Step 2: Install LAMP Stack

```bash
# Install Apache
sudo apt install -y apache2
sudo systemctl start apache2
sudo systemctl enable apache2

# Install MySQL
sudo apt install -y mysql-server
sudo mysql_secure_installation

# Install PHP
sudo apt install -y php php-mysql php-curl php-gd php-mbstring php-xml php-zip libapache2-mod-php

# Verify installations
apache2 -v
mysql --version
php -v

# Test Apache - visit http://[VM-IP] in browser
ip addr show
```

### Step 3: Choose and Install CMS

**Option A: WordPress (Recommended for beginners)**
```bash
# Download WordPress
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xvf latest.tar.gz
sudo mv wordpress /var/www/html/

# Create database
sudo mysql
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'strongpassword';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;

# Set permissions
sudo chown -R www-data:www-data /var/www/html/wordpress
sudo chmod -R 755 /var/www/html/wordpress

# Configure Apache
sudo nano /etc/apache2/sites-available/wordpress.conf
```

Add this configuration:
```apache
<VirtualHost *:80>
    ServerAdmin admin@example.com
    DocumentRoot /var/www/html/wordpress
    ServerName localhost

    <Directory /var/www/html/wordpress/>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

```bash
# Enable site and modules
sudo a2ensite wordpress.conf
sudo a2enmod rewrite
sudo systemctl restart apache2

# Complete setup via browser at http://[VM-IP]/wordpress
```

**Option B: PrestaShop (E-commerce testing)**
```bash
# Install additional PHP modules
sudo apt install -y php-intl php-soap php-bcmath

# Download PrestaShop
cd /tmp
wget https://github.com/PrestaShop/PrestaShop/releases/download/8.1.0/prestashop_8.1.0.zip
unzip prestashop_8.1.0.zip -d prestashop
sudo mv prestashop /var/www/html/

# Create database
sudo mysql
CREATE DATABASE prestashop;
CREATE USER 'psuser'@'localhost' IDENTIFIED BY 'strongpassword';
GRANT ALL PRIVILEGES ON prestashop.* TO 'psuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;

# Set permissions
sudo chown -R www-data:www-data /var/www/html/prestashop
sudo chmod -R 755 /var/www/html/prestashop

# Follow web installer at http://[VM-IP]/prestashop
```

---

## Phase 2: Baseline Testing WITHOUT Cache (Week 6)

### Step 4: Install Testing Tools

```bash
# Install ApacheBench (should come with Apache)
ab -V

# Install monitoring tools
sudo apt install -y apache2-utils sysstat

# Install apachetop for real-time monitoring
sudo apt install -y apachetop
```

### Step 5: Prepare Test URLs

```bash
# Create a test file with various content types
echo "List of URLs to test:" > urls.txt

# Example URLs (adjust based on your CMS):
# http://localhost/wordpress/
# http://localhost/wordpress/sample-page/
# http://localhost/wordpress/wp-content/themes/twentytwentythree/style.css
```

### Step 6: Baseline Performance Tests

**Test 1: Simple Load Test**
```bash
# Test homepage with 1000 requests, 10 concurrent
ab -n 1000 -c 10 http://localhost/wordpress/ > baseline_test1.txt

# Review results
cat baseline_test1.txt
```

**Test 2: Moderate Load**
```bash
# 5000 requests, 50 concurrent
ab -n 5000 -c 50 http://localhost/wordpress/ > baseline_test2.txt
```

**Test 3: Heavy Load (DDoS Simulation)**
```bash
# 10000 requests, 100 concurrent
ab -n 10000 -c 100 http://localhost/wordpress/ > baseline_test3.txt
```

**Test 4: Different Content Types**
```bash
# Static content (CSS/JS)
ab -n 5000 -c 50 http://localhost/wordpress/wp-content/themes/[theme]/style.css > baseline_static.txt

# Dynamic content (page with DB queries)
ab -n 5000 -c 50 http://localhost/wordpress/sample-page/ > baseline_dynamic.txt
```

### Step 7: Monitor During Tests

```bash
# Terminal 1: Run test
ab -n 10000 -c 100 http://localhost/wordpress/

# Terminal 2: Monitor Apache
apachetop

# Terminal 3: Monitor system resources
htop

# Terminal 4: Monitor MySQL
mysqladmin -u root -p processlist status
```

### Step 8: Record Baseline Metrics

Create a spreadsheet with these metrics from ab output:
- **Requests per second** [#/sec]
- **Time per request** (mean) [ms]
- **Transfer rate** [KB/s]
- **Failed requests**
- **Connection Times** (min/mean/max)
- **CPU usage** (from htop)
- **Memory usage** (from htop)

---

## Phase 3: Bottleneck Identification (Week 6)

### Step 9: White-box Profiling

**Database Profiling:**
```bash
# Enable slow query log
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf

# Add these lines:
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow-query.log
long_query_time = 2

# Restart MySQL
sudo systemctl restart mysql

# Run load test, then check slow queries
sudo cat /var/log/mysql/slow-query.log
```

**PHP Profiling (WordPress example):**
```bash
# Install Xdebug
sudo apt install -y php-xdebug

# Enable query monitor plugin
# In WordPress admin, install "Query Monitor" plugin

# Run tests and check Query Monitor output
```

**Apache Profiling:**
```bash
# Enable mod_status
sudo a2enmod status

# Edit config
sudo nano /etc/apache2/mods-enabled/status.conf

# View server status during test
curl http://localhost/server-status
```

### Step 10: Black-box Testing

```bash
# Test response times from external perspective
curl -w "@curl-format.txt" -o /dev/null -s http://localhost/wordpress/

# Create curl-format.txt:
cat > curl-format.txt << 'EOF'
    time_namelookup:  %{time_namelookup}s\n
       time_connect:  %{time_connect}s\n
    time_appconnect:  %{time_appconnect}s\n
   time_pretransfer:  %{time_pretransfer}s\n
      time_redirect:  %{time_redirect}s\n
 time_starttransfer:  %{time_starttransfer}s\n
                    ----------\n
         time_total:  %{time_total}s\n
EOF

# Test under load
for i in {1..100}; do
  curl -w "@curl-format.txt" -o /dev/null -s http://localhost/wordpress/
done
```

---

## Phase 4: Cache Deployment (Weeks 7-8)

### Step 11: Install Varnish Cache

```bash
# Install Varnish
sudo apt install -y varnish

# Check installation
varnishd -V
```

### Step 12: Configure Apache for Varnish

```bash
# Change Apache port from 80 to 8080
sudo nano /etc/apache2/ports.conf

# Change:
# Listen 80
# To:
Listen 8080

# Update VirtualHost
sudo nano /etc/apache2/sites-available/wordpress.conf
# Change <VirtualHost *:80> to <VirtualHost *:8080>

# Restart Apache
sudo systemctl restart apache2
```

### Step 13: Configure Varnish

```bash
# Edit Varnish config to listen on port 80
sudo nano /etc/systemd/system/multi-user.target.wants/varnish.service

# Find ExecStart line and change to:
ExecStart=/usr/sbin/varnishd -a :80 -T localhost:6082 -f /etc/varnish/default.vcl -s malloc,256m

# Configure VCL (Varnish Configuration Language)
sudo cp /etc/varnish/default.vcl /etc/varnish/default.vcl.backup
sudo nano /etc/varnish/default.vcl
```

**Basic Varnish VCL Configuration:**
```vcl
vcl 4.1;

backend default {
    .host = "127.0.0.1";
    .port = "8080";
}

sub vcl_recv {
    # Remove cookies for static content
    if (req.url ~ "\.(css|js|png|gif|jp(e)?g|swf|ico)$") {
        unset req.http.Cookie;
    }
    
    # Don't cache admin areas
    if (req.url ~ "wp-admin|wp-login") {
        return (pass);
    }
}

sub vcl_backend_response {
    # Cache static content for 1 hour
    if (bereq.url ~ "\.(css|js|png|gif|jp(e)?g|swf|ico)$") {
        set beresp.ttl = 1h;
        unset beresp.http.Set-Cookie;
    }
    
    # Cache pages for 5 minutes
    if (bereq.url !~ "wp-admin|wp-login") {
        set beresp.ttl = 5m;
    }
}

sub vcl_deliver {
    # Add header to show if response was cached
    if (obj.hits > 0) {
        set resp.http.X-Cache = "HIT";
    } else {
        set resp.http.X-Cache = "MISS";
    }
}
```

```bash
# Reload Varnish
sudo systemctl daemon-reload
sudo systemctl restart varnish

# Verify Varnish is running on port 80
sudo netstat -tulpn | grep :80
```

---

## Phase 5: Testing WITH Cache (Week 9)

### Step 14: Cache Performance Tests

**Run same tests as baseline:**
```bash
# Test 1: Simple load
ab -n 1000 -c 10 http://localhost/ > cache_test1.txt

# Test 2: Moderate load
ab -n 5000 -c 50 http://localhost/ > cache_test2.txt

# Test 3: Heavy load
ab -n 10000 -c 100 http://localhost/ > cache_test3.txt

# Test 4: Static content
ab -n 5000 -c 50 http://localhost/wp-content/themes/[theme]/style.css > cache_static.txt

# Test 5: Dynamic content
ab -n 5000 -c 50 http://localhost/sample-page/ > cache_dynamic.txt
```

### Step 15: Verify Cache is Working

```bash
# Check cache hits/misses
curl -I http://localhost/ | grep X-Cache

# Monitor Varnish stats in real-time
varnishstat

# View Varnish log
varnishlog

# Get cache hit rate
varnishstat -1 | grep cache_hit
```

---

## Phase 6: Monitoring & Analysis (Week 10)

### Step 16: Install Nagios (Optional but recommended)

```bash
# Install Nagios
sudo apt install -y nagios3 nagios-plugins nagios-plugins-contrib

# Access Nagios web interface
# http://[VM-IP]/nagios3
# Default user: nagiosadmin
# Set password:
sudo htpasswd /etc/nagios3/htpasswd.users nagiosadmin
```

### Step 17: Analyze Cache Performance

**Create comparison script:**
```bash
cat > analyze_results.sh << 'EOF'
#!/bin/bash

echo "=== BASELINE vs CACHE COMPARISON ==="
echo ""
echo "Baseline Test 3 (Heavy Load):"
grep "Requests per second" baseline_test3.txt
grep "Time per request" baseline_test3.txt | head -1
grep "Failed requests" baseline_test3.txt

echo ""
echo "Cache Test 3 (Heavy Load):"
grep "Requests per second" cache_test3.txt
grep "Time per request" cache_test3.txt | head -1
grep "Failed requests" cache_test3.txt

echo ""
echo "=== IMPROVEMENT ==="
# Calculate improvement percentage
# (Add calculation logic)
EOF

chmod +x analyze_results.sh
./analyze_results.sh
```

---

## Phase 7: Advanced Testing (Week 11)

### Step 18: Test Different Cache Strategies

**Strategy 1: Aggressive Caching**
```vcl
# In /etc/varnish/default.vcl
sub vcl_backend_response {
    set beresp.ttl = 1h;  # Cache everything for 1 hour
}
```

**Strategy 2: Selective Caching**
```vcl
# Cache only specific paths
if (bereq.url ~ "^/$|^/category/") {
    set beresp.ttl = 10m;
}
```

**Strategy 3: Memory Size Testing**
```bash
# Test with different cache sizes
# 128MB
sudo nano /etc/systemd/system/multi-user.target.wants/varnish.service
# Change: -s malloc,128m

# 512MB
# Change: -s malloc,512m

# Restart and retest each time
sudo systemctl daemon-reload
sudo systemctl restart varnish
```

### Step 19: DDoS Attack Simulation

```bash
# Sustained attack simulation
ab -n 50000 -c 200 -t 60 http://localhost/

# Randomized URLs (harder to cache)
# Create url_list.txt with various URLs
ab -n 10000 -c 100 -g attack_data.tsv http://localhost/

# Analyze attack resistance
```

---

## Quick Reference Commands

### Start/Stop Services
```bash
sudo systemctl start apache2
sudo systemctl start mysql
sudo systemctl start varnish
sudo systemctl restart varnish
```

### Quick Tests
```bash
# Simple test
ab -n 1000 -c 10 http://localhost/

# Check if Varnish is working
curl -I http://localhost/

# Clear Varnish cache
sudo varnishadm "ban req.url ~ /"
```

### Monitoring
```bash
# Real-time Apache monitoring
apachetop

# Varnish stats
varnishstat

# System resources
htop
```

---

## Tips for Success

1. **Take snapshots** in VirtualBox before major changes
2. **Document everything** - save all test outputs
3. **Test incrementally** - don't skip baseline tests
4. **Monitor resources** - use htop during all tests
5. **Compare apples to apples** - use same test parameters
6. **Warm up cache** - run a few requests before testing
7. **Clear cache** between different test strategies

---

## Expected Results

You should see:
- **2-10x improvement** in requests per second with cache
- **50-90% reduction** in response time for cached content
- **Significantly lower** CPU and memory usage with cache
- **Higher resistance** to concurrent connections
- **Cache hit rates** of 70-90% for static content

Good luck with your project!