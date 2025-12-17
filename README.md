# AWS EC2 Nginx Networking & Debugging Lab

This project demonstrates deploying an Nginx web server on AWS EC2 and
systematically debugging real-world connectivity issues across multiple layers
(application, OS, cloud networking, and client-side networks).

The goal of this lab was not only to make the service work, but to understand
*why* it works — and *why* it sometimes doesn’t.

---

## 🧱 Architecture Overview

- AWS EC2 (Ubuntu 24.04 LTS)
- Default VPC (Public Subnet)
- Internet Gateway
- Security Group (SSH / HTTP / Custom TCP)
- Nginx (Web Server)

---

## 🚀 What I Built

- Launched an EC2 instance using Ubuntu 24.04 LTS
- Connected to the instance via SSH
- Installed and configured Nginx
- Exposed the service to the internet using AWS Security Group rules
- Modified Nginx to listen on a non-standard port (8080)

---

## 🧠 Key Concepts Practiced

- Linux service lifecycle (`systemctl`)
- Nginx master/worker process model
- Port binding and listening sockets
- AWS Security Groups as a Layer 4 firewall
- Difference between application availability and network reachability

---

## 🔬 Debugging Journey

### 1. Service vs Network Separation
- Verified Nginx was running using `systemctl`
- Confirmed port binding using `ss`
- Observed that a running service can still be unreachable externally

### 2. Port Change Scenario
- Changed Nginx from port 80 to 8080
- Verified local access via `curl localhost:8080`
- Identified missing external access due to Security Group rules
- Restored access by allowing TCP 8080 in the Security Group

### 3. IPv4 vs IPv6 Behavior
- Observed that `curl -4` worked while `curl -6` failed
- Learned how browsers may prefer IPv6 and hang if IPv6 routing is unavailable
- Disabled IPv6 listen directive in Nginx for clarity

### 4. Client-Side Network Restriction (Real-World Case)
- Verified that `curl` to the public IPv4 address worked
- Browser requests on port 8080 hung when using a corporate network
- Identified client-side firewall / proxy restrictions as the root cause
- Confirmed resolution by switching to a standard HTTP port (80)

---

## 🧪 Validation Commands

```bash
sudo systemctl status nginx
sudo ss -tulnp | grep nginx
curl -4 http://<PUBLIC_IP>:8080
📌 Lessons Learned
“Service running” does not guarantee external accessibility

Cloud debugging requires validating each layer independently

Client-side network policies can block non-standard ports

curl is often a more reliable diagnostic tool than a browser

Not all connectivity issues originate from the server or cloud provider

🎯 Why This Matters
This lab reflects real-world cloud engineering scenarios where issues are often
caused by assumptions rather than infrastructure failures. The ability to
systematically isolate and validate each layer is critical for production
environments.

🏁 Next Steps
Move the instance into a private subnet

Introduce a Load Balancer

Rebuild the same architecture using Terraform (Infrastructure as Code)
