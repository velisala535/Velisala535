# Jayanth Velisala

### Network Engineer | Network Automation | Infrastructure Engineering

**Python · BGP · OSPF · EVPN-VXLAN · ECMP · SD-WAN**

Data Center Networking | Network Reliability | NetDevOps

San Francisco Bay Area, California, USA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jayanth-velisala)

---

## Professional Summary

Focused on software-driven network infrastructure,
routing protocols, network programmability and
infrastructure reliability. Hands-on portfolio experience
deploying virtual network environments, automating
configuration and validation workflows, troubleshooting
control-plane and data-plane behavior, and implementing
regression testing and CI/CD quality gates.

## Engineering Highlights

| Metric | Recorded Result |
|---|---:|
| Live virtual laboratories | 3 |
| Healthy network validation checks | 72/72 |
| Selected automated software tests | 48/48 |
| Designated validator coverage | 100% |

---

## Featured Engineering Projects

### 01. Network Test Automation & Live Routing Assurance

[![Routing CI](https://github.com/velisala535/network-test-automation-framework/actions/workflows/routing-tests.yml/badge.svg?branch=main)](https://github.com/velisala535/network-test-automation-framework/actions/workflows/routing-tests.yml)
[![Live Routing CI](https://github.com/velisala535/network-test-automation-framework/actions/workflows/live-routing-tests.yml/badge.svg?branch=main)](https://github.com/velisala535/network-test-automation-framework/actions/workflows/live-routing-tests.yml)

Live three-router infrastructure demonstrating protocol
validation, route redistribution, policy enforcement,
fault detection and automated regression testing.

- 12/12 healthy and recovered network checks.
- Eight expected failures correctly detected.
- 28 passing tests across advanced and live validator suites.
- OSPF recovery: 15.549 s; BGP recovery: 2.585 s.

[Source Code](https://github.com/velisala535/network-test-automation-framework) |
[Engineering Dashboard](https://velisala535.github.io/network-test-automation-framework/live-routing-lab/network-assurance-dashboard.html)

### 02. EVPN-VXLAN Fabric & Multi-Tenant Network Assurance

[![EVPN CI](https://github.com/velisala535/evpn-vxlan-fabric-automation/actions/workflows/evpn-ci.yml/badge.svg?branch=main)](https://github.com/velisala535/evpn-vxlan-fabric-automation/actions/workflows/evpn-ci.yml)

11-node virtual spine-leaf fabric implementing MP-BGP
EVPN, VXLAN overlays, redundant forwarding and
multi-tenant segmentation.

- 36/36 fabric checks and 18/18 tenant isolation checks.
- 104.88 ms path withdrawal; 117.23 ms ECMP restoration.
- 99.5% packet delivery during controlled link failure.
- 15 passing software tests with full validator coverage.

[Source Code](https://github.com/velisala535/evpn-vxlan-fabric-automation) |
[Engineering Dashboard](https://velisala535.github.io/evpn-vxlan-fabric-automation/evpn-dashboard.html)

### 03. Data Center Spine-Leaf Fabric Automation

[![Fabric CI](https://github.com/velisala535/data-center-fabric-automation/actions/workflows/fabric-ci.yml/badge.svg?branch=main)](https://github.com/velisala535/data-center-fabric-automation/actions/workflows/fabric-ci.yml)

Eight-node redundant data center fabric demonstrating
eBGP routing, ECMP forwarding, configuration automation
and application resilience.

- 24/24 healthy and recovered network checks.
- 12 expected failures detected during spine isolation.
- 84 ms path withdrawal; 79 ms ECMP restoration.
- 20/20 HTTP checks after network convergence.
- Five passing software tests with full validator coverage.

[Source Code](https://github.com/velisala535/data-center-fabric-automation) |
[Engineering Dashboard](https://velisala535.github.io/data-center-fabric-automation/fabric-dashboard.html)

### 04. SD-WAN Migration & Multi-Site Failover Validation

Offline validation framework for WAN transport selection,
application-aware routing policies and recovery compliance.

- Three simulated branch environments.
- 6/6 healthy acceptance checks.
- Two noncompliant branches correctly identified.
- MPLS, Internet and LTE transport policy validation.

[Source Code](https://github.com/velisala535/sd-wan-migration-validation)

---

## Technical Competencies

**Programming & Automation**  
Python, Bash, JSON, YAML, configuration generation,
telemetry parsing, pre/post-change validation,
mock-tested Netmiko, Ansible integration examples.

**Routing & Network Infrastructure**  
TCP/IP, IPv4, eBGP, OSPF, MPLS, SD-WAN,
route redistribution, prefix lists, route maps,
RIB/FIB validation, control-plane troubleshooting.

**Data Center Networking**  
Spine-leaf architecture, MP-BGP EVPN, VXLAN, ECMP,
VTEP, VNI, tenant segmentation, remote MAC forwarding.

**Systems & Virtualization**  
Linux, Ubuntu, WSL2, Docker, Containerlab, FRRouting,
network namespaces.

**Software Quality & NetDevOps**  
Git, GitHub Actions, Pytest, Unittest, Coverage.py,
CI/CD, regression testing, fault injection,
network recovery benchmarking.

## Engineering Workflow

```mermaid
flowchart TD
    A[Architecture and Configuration]
    B[Infrastructure Deployment]
    C[Network Validation and Fault Testing]
    D[Telemetry and Regression Testing]
    E[CI Quality Gates]
    F[Engineering Evidence]

    A --> B --> C --> D --> E --> F
```

## Additional Technical Case Studies

- [Multi-Site Network Infrastructure Deployment](https://github.com/velisala535/multi-site-network-deployment)
- [Fiber-Optic & WAN Connectivity Validation](https://github.com/velisala535/fiber-wan-connectivity-validation)

## Education

**MBA — Business Analytics**  
University of Scranton, Pennsylvania, USA

**Bachelor of Business Administration**  
Kakatiya University, India

---

*Technical scope: Independent engineering portfolio
comprising live virtual laboratories and offline simulation.
Recovery measurements are controlled laboratory observations,
not production SLAs. Coverage applies to designated software
modules. CI workflows execute offline regression tests.
Dashboards display recorded engineering evidence.*
