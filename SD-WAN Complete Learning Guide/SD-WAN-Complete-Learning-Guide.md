# Enterprise SD-WAN --- From Fundamentals to Advanced Operations

A practical, beginner-friendly learning guide covering traditional WAN,
MPLS, SD-WAN architecture, underlay and overlay, Cisco SD-WAN
components, onboarding, control connections, BFD and troubleshooting.

> **Important:** This is an independent learning resource. Examples use
> fictional networks. Cisco SD-WAN terminology, commands, ports and
> workflows can vary by software release, platform and deployment model.
> Verify all vendor-specific details against the documentation for the
> version you use.

## Repository goals

By working through this guide, you will learn to:

-   Explain traditional WAN, MPLS and SD-WAN.
-   Understand underlay and overlay networks.
-   Describe Cisco SD-WAN's orchestration, management, control and data
    planes.
-   Explain the roles of Validator (historically vBond), Manager
    (historically vManage), Controller (historically vSmart) and WAN
    Edge.
-   Understand device onboarding and the difference between control and
    data connections.
-   Troubleshoot connectivity, authentication, certificates, controller
    health, OMP and BFD.
-   Progress toward advanced routing, policies, migration, automation
    and AI-assisted operations.

## Learning roadmap

  Module   Topics                                                Status
  -------- ----------------------------------------------------- ----------------------
  1        WAN fundamentals, LAN vs WAN, WAN transports          Covered
  2        Traditional WAN and MPLS architecture                 Covered
  3        Why enterprises adopt SD-WAN                          Covered
  4        SD-WAN fundamentals and benefits                      Covered
  5        Underlay vs overlay and secure tunnels                Covered
  6        BFD and path-health concepts                          Covered
  7        Cisco SD-WAN architecture and four planes             Covered
  8        Component roles and device onboarding                 Covered conceptually
  9        Control connections vs data-plane connections         Covered
  10       Control-connection troubleshooting                    Covered conceptually
  11       OMP and TLOC                                          Next
  12       Route advertisement and route selection               Planned
  13       Templates and policies                                Planned
  14       Application-aware routing, SLA and QoS                Planned
  15       Segmentation, high availability and security          Planned
  16       Operations, monitoring and advanced troubleshooting   Planned
  17       Traditional WAN to SD-WAN migration                   Planned
  18       Network automation and AI-assisted operations         Planned

------------------------------------------------------------------------

# 1. WAN fundamentals

## 1.1 What is a WAN?

A **Wide Area Network (WAN)** connects geographically separated offices,
data centres, cloud environments and users.

For example, an enterprise may have a headquarters in Hyderabad,
branches in Singapore and Tokyo, applications in a data centre, and SaaS
workloads in the cloud. The WAN connects these locations.

## 1.2 LAN vs WAN

  -----------------------------------------------------------------------
  Feature                 LAN                     WAN
  ----------------------- ----------------------- -----------------------
  Full form               Local Area Network      Wide Area Network

  Coverage                Office, building or     Cities, countries and
                          campus                  regions

  Typical technologies    Ethernet, Wi-Fi, VLANs  MPLS, Internet, leased
                                                  lines, cellular

  Main purpose            Connect local devices   Connect geographically
                                                  separated networks
  -----------------------------------------------------------------------

A laptop may connect to an access switch over the LAN. The branch router
then forwards traffic over the WAN toward a data centre or cloud
application.

## 1.3 Common WAN transports

### MPLS

Multiprotocol Label Switching is a provider-operated forwarding
technology commonly used to deliver private WAN services.

``` text
Enterprise site A                         Enterprise site B
     CE                                         CE
      |                                          |
     PE ----------- Provider MPLS -------------- PE
                    P routers
```

-   **CE (Customer Edge):** Customer-side router connecting to the
    provider.
-   **PE (Provider Edge):** Provider router connecting customer sites to
    the MPLS network and maintaining customer routing/forwarding
    context.
-   **P (Provider/Core):** Core provider router forwarding traffic
    through the provider network.

In a common Layer 3 MPLS VPN, the provider uses VRFs and labels to keep
customer routing contexts separated. Layer 2 and other service designs
also exist.

### Internet / Direct Internet Access (DIA)

A site uses an Internet service to reach public cloud applications, SaaS
services or other sites through secured tunnels.

### Leased line

A dedicated point-to-point circuit between locations. It offers
predictable connectivity but may cost more than broadband Internet.

### Broadband and cellular

Broadband provides cost-effective Internet connectivity. LTE/4G/5G can
provide primary or backup connectivity depending on design and service
availability.

## 1.4 Traditional WAN limitations

Traditional WAN designs can involve expensive private circuits, long
provisioning lead times, manual device-by-device configuration, Internet
backhauling, limited flexibility and complex operations across many
sites.

These limitations helped drive adoption of SD-WAN.

------------------------------------------------------------------------

# 2. Why SD-WAN?

**Software-Defined WAN (SD-WAN)** applies software-based management,
policy and orchestration to WAN connectivity. It can use multiple
transport types and select paths according to configured policy and
application requirements.

Common business goals:

1.  Improve application experience.
2.  Use multiple transports such as MPLS and Internet.
3.  Reduce dependency on expensive private circuits.
4.  Apply consistent policy across branches.
5.  Simplify deployment and operational management.
6.  Improve visibility into application and path performance.
7.  Support cloud and SaaS access more efficiently.

SD-WAN does not automatically make every path secure or every
application faster. Security, routing and performance depend on the
solution's design and configuration.

## 2.1 Traditional WAN vs SD-WAN

  -----------------------------------------------------------------------
  Area                    Traditional WAN         SD-WAN
  ----------------------- ----------------------- -----------------------
  Configuration           Often device-by-device  Centralised workflows
                                                  and templates/policies

  Transport               Often private circuits  Can combine MPLS,
                                                  Internet and cellular

  Path selection          Commonly routing        Can combine routing
                          metrics and static      with application and
                          design                  SLA policies

  Visibility              Often device and        Can provide application
                          circuit focused         and tunnel visibility

  Change management       May require many        Policy/template
                          individual changes      workflows can simplify
                                                  changes

  Cloud access            May backhaul through    Can support local
                          data centre             Internet breakout when
                                                  designed
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 3. Underlay and overlay

This distinction is fundamental.

## 3.1 Underlay

The **underlay** is the underlying IP transport network that provides
reachability between SD-WAN devices and controllers.

Examples include MPLS, Internet/DIA, broadband and LTE/4G/5G.

The underlay provides basic IP connectivity. It does not, by itself,
provide the complete SD-WAN policy and overlay service.

## 3.2 Overlay

The **overlay** is the logical network built over the underlay. SD-WAN
devices establish secure tunnels across available transports to carry
enterprise traffic.

For example, two branch routers may establish an IPsec tunnel over the
public Internet. The Internet is the underlay; the secure logical tunnel
is part of the overlay.

``` text
              OVERLAY: SECURE SD-WAN TUNNEL
       +-----------------------------------------+
       |                                         |
   Branch A Edge =========================== Branch B Edge
       |                                         |
       +----------- UNDERLAY: Internet ----------+
```

An overlay can use more than one underlay transport. The actual tunnel
topology depends on the platform, policy and deployment design.

## 3.3 Dual-transport example

A branch has two WAN connections: MPLS and Internet. The SD-WAN edge can
use both transports to establish overlay connectivity. Policies can
steer application traffic based on availability and configured
performance requirements.

------------------------------------------------------------------------

# 4. BFD and path health

**Bidirectional Forwarding Detection (BFD)** is a protocol used to
detect failures in a forwarding path quickly.

In SD-WAN, BFD sessions can monitor data-plane tunnel liveliness.
Depending on the platform and configuration, SD-WAN can also measure
path characteristics such as:

-   Latency
-   Jitter
-   Packet loss

These measurements can be used by application-aware policies to
determine whether a path meets an application's requirements.

**Do not confuse these functions:**

-   BFD liveliness: Is the monitored forwarding path functioning?
-   Performance measurement: Does the path meet configured latency,
    jitter or loss requirements?
-   Application-aware policy: Which eligible path should be selected for
    a traffic class or application?

BFD itself is not the complete application-aware routing mechanism.

------------------------------------------------------------------------

# 5. Cisco SD-WAN architecture

Cisco SD-WAN separates functions into four logical planes.

  -----------------------------------------------------------------------
  Plane                   Responsibility          Component
  ----------------------- ----------------------- -----------------------
  Orchestration           Initial device          vBond Orchestrator /
                          authentication,         SD-WAN Validator
                          discovery and           
                          orchestration           

  Management              Centralised             vManage / SD-WAN
                          configuration,          Manager
                          monitoring and          
                          administration          

  Control                 Control-plane route and vSmart / SD-WAN
                          policy distribution     Controller

  Data                    Forwarding application  WAN Edge
                          traffic                 
  -----------------------------------------------------------------------

Names and product packaging have evolved across Cisco SD-WAN releases.
Historical names remain common in operational conversations.

## 5.1 Orchestration plane --- vBond / Validator

The Validator helps a WAN Edge device join the SD-WAN fabric.

At a high level, it:

1.  Receives the device's initial orchestration connection.
2.  Participates in device identity and authentication checks.
3.  Helps the device discover relevant controllers.
4.  Facilitates establishment of control and management connectivity.

The Validator is not normally in the forwarding path for everyday user
application traffic.

**Analogy:** It is an onboarding coordinator that helps a new device
find the right control systems.

## 5.2 Management plane --- vManage / Manager

The Manager provides centralised administration and visibility.

Typical functions include:

-   Device inventory.
-   Configuration and template workflows.
-   Monitoring, dashboards, alarms and events.
-   Software image management.
-   Policy workflows.
-   Operational troubleshooting.

For example, a network team can create a reusable branch configuration
and apply device-specific values to multiple routers rather than
manually entering every setting.

The Manager is not the normal transit path for user application packets.

## 5.3 Control plane --- vSmart / Controller

The Controller distributes control-plane information and policy to WAN
Edge devices.

Important responsibilities include:

-   OMP route exchange.
-   Control-plane policy distribution.
-   Distribution of reachability and transport information.
-   Supporting the SD-WAN fabric's control logic.

A Controller does not normally forward branch users' application
packets. WAN Edge devices perform data forwarding.

## 5.4 Data plane --- WAN Edge

WAN Edge devices are deployed at branches, data centres and other
network locations. They:

-   Connect to underlay transports.
-   Establish secure overlay tunnels.
-   Forward application traffic.
-   Apply relevant forwarding and security policies.
-   Exchange control-plane information with controllers.

## 5.5 Four-plane overview

``` text
                ORCHESTRATION
              Validator (vBond)
                      |
                      | Discovery / onboarding
                      v
        +-------------+-------------+
        |                           |
        v                           v
 MANAGEMENT                    CONTROL
 Manager (vManage)          Controller (vSmart)
        |                           |
        | Configuration             | Routes / policies
        | Monitoring                |
        +-------------+-------------+
                      |
              WAN EDGE DEVICES
              /      |       \
          Branch A Branch B  Data Centre
              \      |       /
             Secure overlay tunnels
                      |
                 DATA PLANE
             Actual user traffic
```

This is a logical architecture. Controller functions can be deployed
redundantly and hosted in different locations or cloud environments.

------------------------------------------------------------------------

# 6. How a WAN Edge joins the SD-WAN fabric

Consider a new branch router being installed in Hyderabad.

## 6.1 High-level onboarding sequence

1.  **Power-on and bootstrap:** The device starts with required initial
    configuration and identity information.
2.  **Underlay connectivity:** The device obtains IP connectivity
    through an available transport.
3.  **Validator discovery:** The device discovers and contacts the
    orchestration service using its configured onboarding mechanism.
4.  **Authentication and validation:** Device identity, certificate
    trust and organisation information are checked according to the
    deployment.
5.  **Controller discovery:** The Validator helps the device discover
    relevant SD-WAN controllers.
6.  **Control and management connections:** The WAN Edge establishes
    required secure connections to the Controller and management
    platform.
7.  **Configuration and route exchange:** The device receives
    configuration and policy and participates in routing exchange.
8.  **Overlay connectivity:** Required data-plane tunnels are
    established with other WAN Edge devices.
9.  **Traffic forwarding:** The branch forwards permitted traffic
    according to its routing and policy state.

``` text
New WAN Edge
     |
     v
Bootstrap / initial configuration
     |
     v
Underlay IP connectivity
     |
     v
Validator discovery
     |
     v
Authentication and validation
     |
     v
Controller discovery
     |
     +----------------------+
     |                      |
     v                      v
SD-WAN Controller      SD-WAN Manager
     |                      |
     v                      v
OMP / policy exchange   Management / config
     |
     v
Overlay tunnel formation
     |
     v
Application traffic forwarding
```

The exact sequence and connection details can vary by release, platform,
onboarding method and deployment model.

------------------------------------------------------------------------

# 7. Control connections vs data-plane connections

## 7.1 Control connections

Control connections carry information between WAN Edge devices and
SD-WAN controllers. They support device control, OMP route exchange,
policy distribution and management connectivity.

Depending on the connection and platform, Cisco SD-WAN uses secure DTLS
or TLS-based control connections.

## 7.2 Data-plane connections

Data-plane connections are secure tunnels between WAN Edge devices that
carry user application traffic. IPsec is commonly used.

  Control plane                         Data plane
  ------------------------------------- ----------------------------
  WAN Edge to controllers               WAN Edge to WAN Edge
  Routing and policy information        User application packets
  DTLS/TLS-based, depending on design   Commonly IPsec tunnels
  Supports fabric control               Carries production traffic

A control connection being UP does not guarantee that the application
traffic path is healthy. Likewise, a control connection failure does not
always mean all existing forwarding stops immediately. Existing
forwarding may continue using previously learned state, depending on
platform and failure conditions.

------------------------------------------------------------------------

# 8. SD-WAN troubleshooting methodology

Troubleshooting should proceed layer by layer. Do not jump directly to
restarting a controller or replacing a circuit.

## 8.1 Initial triage

First identify:

-   Is one branch affected or are multiple branches affected?
-   Is one transport affected or are all transports affected?
-   Is the issue with onboarding, control connectivity, routing, tunnel
    health or an application?
-   Did a recent configuration, certificate, firewall or transport
    change occur?
-   Are other branches and controllers healthy?

## 8.2 Troubleshooting layers

  -----------------------------------------------------------------------
  Layer                               What to verify
  ----------------------------------- -----------------------------------
  Physical / transport                Interface status, circuit state,
                                      errors and provider status

  Underlay IP                         Addressing, gateway, routes and IP
                                      reachability

  DNS / discovery                     Controller name resolution and
                                      discovery configuration, where
                                      applicable

  Firewall / NAT                      Required control and data traffic,
                                      translations and return path

  Identity / certificates             Certificate validity, trust chain,
                                      device authorization and
                                      organisation consistency

  Controller                          Service health, availability, logs
                                      and resource utilization

  Control plane                       Controller connection status and
                                      OMP peer status

  Data plane                          Tunnel status, BFD and performance
                                      measurements

  Routing                             Advertised and received prefixes,
                                      route selection and policy

  Application                         Actual application port, server,
                                      proxy, firewall and return path
  -----------------------------------------------------------------------

## 8.3 Scenario A: WAN Edge cannot reach Validator

Investigate:

1.  WAN interface and transport status.
2.  IP address, gateway and route.
3.  DNS resolution if a hostname is used.
4.  Reachability to the configured Validator address.
5.  Firewall and NAT behaviour.
6.  Return-path connectivity.
7.  Device onboarding and certificate details.

A successful ping alone does not prove that the required secure control
connection can be established.

## 8.4 Scenario B: Underlay is UP but control connections are DOWN

Investigate:

1.  Control connection status and failure history.
2.  Reachability to relevant controller transport IPs.
3.  Correct routing and source interface.
4.  Firewall policy, NAT and return traffic.
5.  Certificate validity and trust.
6.  Device authorization and organisation-name consistency.
7.  System clock and NTP.
8.  Controller health and logs.

Compare the affected device with a healthy branch using the same
transport and controller infrastructure.

## 8.5 Scenario C: Validator and Manager are UP, but Controller is DOWN

This narrows the investigation to the WAN Edge's control connection with
the Controller.

Check:

1.  Exact failure reason in control connection history.
2.  Controller transport IP and route.
3.  Source interface and transport selection.
4.  Firewall rules, NAT and return path.
5.  DTLS/TLS connection establishment.
6.  Device and controller certificates.
7.  Organisation and identity consistency.
8.  Controller service health and logs.
9.  Whether the issue is isolated to one Controller or affects other
    devices.

After recovery, validate OMP peers, routes, data-plane tunnels and
application traffic.

## 8.6 Scenario D: Control connection is UP but application is DOWN

Do not assume the control plane is the problem.

Investigate:

-   OMP route availability.
-   Correct route and next-hop selection.
-   TLOC and transport reachability.
-   Data-plane tunnel and BFD status.
-   VPN/segment membership.
-   Centralised and local policy.
-   Firewall, NAT and service-chain behaviour.
-   Application server and return path.

------------------------------------------------------------------------

# 9. Cisco SD-WAN operational command reference

These are examples for classic Cisco SD-WAN CLI environments. Command
availability and syntax can vary by software release and device mode.
Use device-specific command help and the relevant Cisco documentation
before running commands.

  -----------------------------------------------------------------------------
  Command                                   Purpose
  ----------------------------------------- -----------------------------------
  `show sdwan control connections`          Inspect controller control
                                            connections

  `show sdwan control connection-history`   Review control connection events
                                            and failures

  `show sdwan control local-properties`     Inspect local SD-WAN identity and
                                            transport properties

  `show sdwan omp peers`                    Inspect OMP peer status

  `show sdwan omp routes`                   Inspect OMP routes

  `show sdwan bfd sessions`                 Inspect BFD sessions and tunnel
                                            health

  `show clock`                              Verify device time

  `show ip route`                           Inspect the IP routing table

  `show interfaces`                         Inspect interface state and
                                            counters
  -----------------------------------------------------------------------------

Do not treat a command as a substitute for understanding its output.
Correlate timestamps, device state, transport, peer identity and logs.

------------------------------------------------------------------------

# 10. Production troubleshooting examples

## Example 1: Branch application access is intermittent

**Symptoms:**

-   Branch users report intermittent access to a data-centre
    application.
-   MPLS and Internet interfaces are UP.
-   The application sometimes works and sometimes fails.

**Investigation sequence:**

1.  Confirm affected users, application, destination and time pattern.
2.  Check both underlay transports and interface counters.
3.  Inspect overlay tunnel and BFD state.
4.  Review latency, jitter and packet loss measurements.
5.  Verify the route and selected TLOC.
6.  Inspect application-aware policy and SLA thresholds.
7.  Check firewall, NAT, proxy and server-side logs as relevant.
8.  Correlate timestamps and capture packets at appropriate points.

**Key learning:** An interface being UP does not prove that the
end-to-end application path is healthy.

## Example 2: One branch has a Controller connection DOWN

**Symptoms:**

-   MPLS and Internet are UP.
-   Validator and Manager connections are UP.
-   Controller connection is DOWN.
-   Other branches are healthy.

**Investigation sequence:**

1.  Inspect control connection status and history.
2.  Verify Controller transport reachability and routing.
3.  Check firewall, NAT and return traffic.
4.  Verify certificate and authentication state.
5.  Check device identity and organisation consistency.
6.  Review Controller service health and logs.
7.  Compare with a healthy branch.
8.  Restore the connection and validate OMP, BFD and application
    traffic.

**Key learning:** Isolate the failed relationship instead of
troubleshooting every SD-WAN component indiscriminately.

------------------------------------------------------------------------

# 11. Practical lab plan

Complete these labs in a virtual lab or approved non-production
environment, not on live enterprise devices without authorization.

  Lab   Objective
  ----- ----------------------------------------------------------
  1     Draw a traditional WAN with MPLS and Internet
  2     Draw underlay and overlay paths
  3     Build a basic routed topology in Packet Tracer or EVE-NG
  4     Configure IP addressing and underlay reachability
  5     Explore a Cisco SD-WAN topology and controller roles
  6     Inspect control connections and connection history
  7     Study OMP peer and route outputs
  8     Inspect BFD sessions and tunnel health
  9     Simulate route loss and transport failure
  10    Create a troubleshooting report with evidence and RCA

A full Cisco SD-WAN controller and edge lab may require licensed images,
supported hardware or a hosted lab environment.

------------------------------------------------------------------------

# 12. Interview questions

### Q1. What is SD-WAN?

SD-WAN is a software-defined approach to managing enterprise WAN
connectivity. It can combine multiple transports, establish secure
overlays, centrally distribute configuration and policy, and select
paths according to routing and application requirements.

### Q2. What is the difference between underlay and overlay?

The underlay provides basic IP transport connectivity. The overlay is
the logical network, commonly using secure tunnels, built across the
available underlay transports.

### Q3. What are the four planes in Cisco SD-WAN?

-   Orchestration: Validator (historically vBond).
-   Management: Manager (historically vManage).
-   Control: Controller (historically vSmart).
-   Data: WAN Edge devices.

### Q4. Does vSmart forward user traffic?

No. vSmart provides control-plane functions such as OMP route and policy
distribution. WAN Edge devices forward user traffic.

### Q5. What is the role of vBond / Validator?

It participates in initial device orchestration, authentication and
controller discovery so that a WAN Edge can join the SD-WAN fabric.

### Q6. What is the role of vManage / Manager?

It provides centralised configuration, monitoring, administration,
device inventory and operational visibility.

### Q7. What is BFD?

BFD is a protocol used to detect forwarding-path failures quickly. In
SD-WAN, BFD sessions can monitor data-plane tunnel liveliness. Separate
performance measurements can assess latency, jitter and packet loss.

### Q8. If Validator is reachable by ping but control connections are DOWN, what would you check?

I would inspect control connection history, controller reachability,
routing, firewall and NAT behaviour, return traffic, certificates,
authentication, organisation consistency, device authorization, time
synchronization and controller health. Ping alone does not prove secure
control connectivity.

### Q9. If Validator and Manager are UP but Controller is DOWN, what would you investigate?

I would isolate the WAN Edge-to-Controller relationship, inspect the
failure reason, verify Controller transport reachability, routing,
firewall/NAT, certificates, identity and Controller health. After
recovery, I would validate OMP peers, routes, BFD and application
traffic.

### Q10. Does a control connection failure always stop application traffic?

No. Existing forwarding may continue using previously learned routes and
state, depending on the platform, configuration and failure conditions.
However, new route or policy updates may be affected, so the impact must
be assessed.

------------------------------------------------------------------------

# 13. Glossary

  Term       Meaning
  ---------- -----------------------------------------
  WAN        Wide Area Network
  MPLS       Multiprotocol Label Switching
  CE         Customer Edge
  PE         Provider Edge
  P router   Provider core router
  SD-WAN     Software-Defined Wide Area Network
  Underlay   Underlying IP transport
  Overlay    Logical network built over the underlay
  IPsec      Internet Protocol Security
  BFD        Bidirectional Forwarding Detection
  OMP        Overlay Management Protocol
  TLOC       Transport Location
  SLA        Service Level Agreement
  DIA        Direct Internet Access
  DTLS       Datagram Transport Layer Security
  TLS        Transport Layer Security

------------------------------------------------------------------------

# 14. What comes next?

The next module moves deeper into the Cisco SD-WAN control plane:

1.  **OMP (Overlay Management Protocol):** Why it exists, how peers form
    and how routes are exchanged.
2.  **TLOC:** System IP, color and encapsulation; how a transport
    endpoint is identified.
3.  **OMP route types:** Understand the route information carried
    through the overlay.
4.  **Route advertisement and selection:** How a branch learns remote
    prefixes.
5.  **TLOC extensions:** How transport connectivity can be extended
    through another WAN Edge.
6.  **Policies:** How control and data policies influence reachability
    and forwarding.
7.  **Troubleshooting:** Missing routes, incorrect next hops, tunnel
    failures and policy issues.

------------------------------------------------------------------------

# 15. Publishing responsibly

This repository is intended for education and professional development.
All examples should use fictional IP addresses, generic device names and
original diagrams.

Before publishing:

-   Do not include employer or customer confidential information.
-   Do not upload production configurations, credentials, certificates
    or internal screenshots.
-   Verify commands against the relevant Cisco SD-WAN software release.
-   Cite official vendor documentation when adding vendor-specific
    technical claims.
-   Clearly label conceptual diagrams and simulated lab outputs.
-   Update the documentation as the learning journey progresses.

**Long-term objective:** Develop strong enterprise network engineering
skills, then combine them with Python, Ansible, APIs, infrastructure
automation and AI-assisted network operations.

## Suggested references

-   [Cisco SD-WAN
    documentation](https://www.cisco.com/c/en/us/support/routers/sd-wan/series.html)
-   [Cisco Learning Network](https://learningnetwork.cisco.com/)
-   [Wireshark documentation](https://www.wireshark.org/docs/)
-   [Ansible documentation](https://docs.ansible.com/)
-   [Python documentation](https://docs.python.org/3/)

------------------------------------------------------------------------

*This is a living document. Add validated diagrams, lab results, command
outputs and lessons learned as each module is completed.*
