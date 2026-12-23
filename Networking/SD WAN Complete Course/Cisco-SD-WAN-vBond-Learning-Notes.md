# Cisco SD-WAN vBond / Validator --- Learning Notes

> Reference notes for the vBond concepts covered so far. Cisco SD-WAN
> terminology, commands, ports and workflows vary by release and
> platform. Validate implementation details against the documentation
> for the exact release. All IP examples are fictional.

## 1. Role in the SD-WAN architecture

  ---------------------------------------------------------------------------
  Plane                   Component               Responsibility
  ----------------------- ----------------------- ---------------------------
  Orchestration           vBond / SD-WAN          Initial orchestration,
                          Validator               device
                                                  authentication/validation
                                                  and controller discovery

  Management              vManage / SD-WAN        Configuration, monitoring,
                          Manager                 administration and
                                                  inventory

  Control                 vSmart / SD-WAN         OMP route and policy
                          Controller              distribution

  Data                    WAN Edge                Secure overlay tunnels and
                                                  user-traffic forwarding
  ---------------------------------------------------------------------------

The Validator is an onboarding/orchestration component. It is not
normally in the forwarding path for everyday user application traffic.

**Analogy:** Think of the Validator as an onboarding coordinator. It
helps a new WAN Edge establish its identity and discover the relevant
SD-WAN control systems.

## 2. What the Validator does

At a high level, it: 1. Receives an initial orchestration connection
from a WAN Edge. 2. Participates in device identity and authentication
checks. 3. Helps the WAN Edge discover the relevant SD-WAN controllers.
4. Coordinates information needed for the WAN Edge to establish its
other control and management connections.

It does not replace vManage or vSmart. vManage manages and monitors the
fabric; vSmart distributes control-plane routes and policy; WAN Edge
devices forward application traffic.

## 3. Onboarding flow

1.  **Bootstrap:** The WAN Edge starts with required initial
    configuration and identity information.
2.  **Underlay connectivity:** The device obtains IP connectivity
    through an available transport.
3.  **Validator discovery:** The device discovers and contacts the
    Validator using its configured onboarding mechanism.
4.  **Authentication and validation:** Device identity, certificate
    trust and organisation information are checked according to the
    deployment.
5.  **Controller discovery:** The Validator helps the device discover
    relevant controllers.
6.  **Control and management connections:** The WAN Edge establishes
    required secure connections to the Controller and Manager.
7.  **Configuration and route exchange:** The device receives
    configuration and policy and participates in routing exchange.
8.  **Overlay formation:** Required data-plane tunnels are established
    with other WAN Edge devices.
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
     +-------------------------+
     |                         |
     v                         v
SD-WAN Controller         SD-WAN Manager
     |                         |
     v                         v
OMP / policy exchange     Management / config
     |
     v
Overlay tunnel formation
     |
     v
Application traffic forwarding
```

The exact sequence and connection details can vary by software release,
platform, onboarding method and deployment model.

## 4. Authentication, certificates and identity

### Certificate concepts

-   **Certificate:** A digitally signed identity document that binds an
    identity to a public key.
-   **Public key:** Can be shared and used to verify signatures or
    establish cryptographic trust.
-   **Private key:** Must remain protected; it is used for signing or
    cryptographic operations.
-   **CA (Certificate Authority):** An entity trusted to issue or sign
    certificates.
-   **Trust chain:** The certificates used to validate that a presented
    certificate chains to a trusted authority.

### Simplified challenge-response

1.  A verifier sends a fresh random challenge.
2.  The device signs the challenge using its private key.
3.  The verifier checks the signature using the corresponding public key
    in the trusted certificate.
4.  Successful verification provides evidence that the device possesses
    the private key associated with that identity.

A certificate identifies the device and binds its public key to an
identity. Challenge-response helps prove possession of the corresponding
private key.

Depending on deployment and release, validation can include certificate
trust and validity, device identity and serial/chassis authorization,
organisation-name consistency, device onboarding status, and correct
system time.

Do not troubleshoot certificates in isolation. Check time
synchronization, trust chain, device authorization and controller-side
logs together.

## 5. NAT traversal fundamentals

Example documentation-only addresses:

  Item                                        Example
  --------------------------------- -----------------
  Branch WAN Edge private address       `10.10.10.10`
  Branch NAT public address           `198.51.100.50`
  Validator public address             `203.0.113.10`
  Manager public address               `203.0.113.20`
  Controller public address            `203.0.113.30`

The Validator can observe the public source address and port from which
a NATed device's connection arrives. This information can help
coordinate connection establishment and NAT traversal.

Important points: - NAT changes the source address and may change the
source port. - The firewall must permit required traffic and return
traffic. - Multiple NAT layers can complicate connectivity. - Symmetric
NAT and restrictive firewall behaviour can make traversal more
difficult. - A successful ping does not prove that the required secure
control connection can be established. - Do not assume every NAT design
works automatically; validate the supported design for the specific
release and topology.

## 6. Control connections vs data-plane tunnels

  -----------------------------------------------------------------------
  Control connections                 Data-plane tunnels
  ----------------------------------- -----------------------------------
  WAN Edge to SD-WAN controllers      WAN Edge to WAN Edge

  Carry control, route, policy or     Carry user application traffic
  management information              

  DTLS/TLS-based depending on         Commonly IPsec
  connection and platform             

  Support fabric operation            Provide the overlay forwarding path
  -----------------------------------------------------------------------

A control connection being UP does not guarantee application traffic
works. A control connection failure does not always immediately stop
existing forwarding. Existing forwarding may continue using previously
learned state, depending on platform, configuration and failure
conditions.

## 7. Deployment and network requirements

Design considerations include: - Correct interface addressing and subnet
masks. - Correct default or specific routes. - Reachability through the
upstream network. - Firewall policy for required control traffic. - NAT
behaviour and return-path routing. - DNS resolution where hostnames are
used. - Reliable time synchronization (NTP). - Valid certificates and
trusted identity. - Reachability to the other required SD-WAN
controllers. - Monitoring, capacity and resilient placement.

A Validator may be deployed in a data-centre DMZ, hosted environment or
another supported location. The exact design depends on the enterprise
architecture and Cisco release.

### VPN context --- introduction

-   **VPN 0:** Commonly the transport VPN. It contains WAN-facing
    interfaces and underlay routing used to reach controllers and other
    transport endpoints.
-   **VPN 512:** Commonly the management VPN, used for out-of-band
    management where configured.
-   **Service VPNs:** Carry enterprise user/application traffic.

Do not confuse VPN 0 transport reachability with service-VPN application
reachability. A WAN Edge may have a working transport connection while a
service VPN has a separate routing or policy problem.

## 8. Troubleshooting methodology

### Initial triage

-   Is one branch affected or are multiple branches affected?
-   Is one transport affected or are all transports affected?
-   Is this a new-device onboarding issue or an established device
    losing connectivity?
-   Is the issue with Validator discovery, authentication, control
    connections, overlay tunnels or an application?
-   Did a recent firewall, NAT, routing, certificate, NTP or transport
    change occur?
-   Are other branches and controllers healthy?

### Layered checks

  -----------------------------------------------------------------------
  Layer                               What to verify
  ----------------------------------- -----------------------------------
  Physical / transport                Interface state, circuit status,
                                      errors and provider status

  Underlay IP                         Addressing, gateway, routes and IP
                                      reachability

  DNS / discovery                     Name resolution and configured
                                      discovery mechanism, where
                                      applicable

  Firewall / NAT                      Required traffic, translations,
                                      session state and return path

  Identity / certificates             Validity, trust chain, device
                                      authorization and organisation
                                      consistency

  Time                                System clock and NTP
                                      synchronization

  Validator / controllers             Service health, availability, logs
                                      and resource utilization

  Control plane                       Controller connection status and
                                      OMP peer status

  Data plane                          Tunnel status, BFD and performance
                                      measurements

  Application                         Route, service VPN, firewall,
                                      proxy, server and return path
  -----------------------------------------------------------------------

### Scenario A: WAN Edge cannot reach Validator

1.  Verify WAN interface and transport status.
2.  Check IP address, subnet mask, gateway and route.
3.  Check DNS if a hostname is used.
4.  Verify reachability to the configured Validator address.
5.  Check firewall policy and NAT translation.
6.  Verify return-path connectivity.
7.  Check onboarding and certificate details.

A successful ping is only an IP reachability clue. It does not prove
that the secure orchestration connection succeeds.

### Scenario B: Underlay is UP but control connections are DOWN

1.  Inspect control connection status and failure history.
2.  Verify reachability to relevant controller transport IPs.
3.  Check routing and source-interface selection.
4.  Check firewall policy, NAT and return traffic.
5.  Verify certificate validity and trust.
6.  Check device authorization and organisation-name consistency.
7.  Verify system clock and NTP.
8.  Review controller health and logs.
9.  Compare with a healthy branch using the same transport.

### Scenario C: Validator and Manager are UP, but Controller is DOWN

Focus on the WAN Edge-to-Controller relationship: 1. Identify the exact
failure reason in control connection history. 2. Verify Controller
transport IP and route. 3. Check source interface and transport
selection. 4. Check firewall, NAT and return path. 5. Review DTLS/TLS
establishment and relevant logs. 6. Verify device and Controller
certificates. 7. Verify organisation and identity consistency. 8. Check
Controller service health. 9. After recovery, validate OMP peers,
routes, data-plane tunnels and application traffic.

### Packet-capture reasoning

Capture at suitable points, for example the WAN Edge transport
interface, branch firewall and Validator-facing interface.

  -----------------------------------------------------------------------
  Evidence                            Likely investigation direction
  ----------------------------------- -----------------------------------
  Request never reaches Validator     Branch, ISP, upstream routing or
                                      filtering

  Request reaches Validator but       Firewall, NAT, return route or
  response does not return            asymmetric path

  Both directions visible but secure  Authentication, certificate,
  session fails                       identity, negotiation or service
                                      logs
  -----------------------------------------------------------------------

A packet capture narrows the fault domain; it does not by itself prove
the root cause. Correlate timestamps, five-tuples, NAT translations and
device logs.

## 9. Operational command reference

These are examples for supported Cisco IOS XE SD-WAN WAN Edge
environments. Syntax and availability vary by release and device mode.
They are not a universal command set for the Validator appliance itself.

``` text
show sdwan control connections
show sdwan control connection-history
show sdwan control local-properties
show sdwan certificate installed
show sdwan certificate root-ca-cert
show ip interface brief
show ip route
show clock
show ntp associations
```

  -----------------------------------------------------------------------------
  Command                                   Purpose
  ----------------------------------------- -----------------------------------
  `show sdwan control connections`          Inspect controller control
                                            connections

  `show sdwan control connection-history`   Review control connection events
                                            and failure clues

  `show sdwan control local-properties`     Inspect local SD-WAN identity and
                                            transport properties

  `show sdwan certificate installed`        Inspect installed certificate
                                            information, where supported

  `show sdwan certificate root-ca-cert`     Inspect root CA certificate
                                            information, where supported

  `show ip interface brief`                 Check interface state and
                                            addressing

  `show ip route`                           Inspect routing table

  `show clock`                              Check device time

  `show ntp associations`                   Check NTP associations
  -----------------------------------------------------------------------------

Use device-specific command help and the correct release documentation.
Do not assume IOS XE WAN Edge commands apply directly to a Validator
appliance.

## 10. What if the Validator becomes unavailable?

The Validator is primarily involved in orchestration and onboarding. An
outage can affect new device onboarding and orchestration-related
operations.

Do **not** assume every existing branch immediately loses application
forwarding when a Validator becomes unavailable. Established devices may
retain existing control connections, learned state and data-plane
tunnels. Actual impact depends on platform, release, topology,
redundancy and the nature/duration of the failure.

During an incident, assess separately: 1. New device onboarding. 2.
Existing WAN Edge control connections. 3. Manager and Controller
availability. 4. OMP route and policy state. 5. Data-plane tunnel and
BFD status. 6. Real application reachability.

## 11. Advanced topics reserved for later

-   Multiple Validator deployment patterns.
-   How WAN Edges discover and use multiple Validators.
-   Geographic and failure-domain diversity.
-   Failover behaviour and recovery timers.
-   Validator redundancy versus Manager and Controller redundancy.
-   Certificate lifecycle, renewal and replacement.
-   Detailed firewall port/protocol matrix.
-   Monitoring, logging, capacity and disaster recovery.
-   Maintenance and failover testing.

Do not assume a simple active/standby model or identical failover
behaviour across all Cisco SD-WAN releases. Confirm supported design and
behaviour in the relevant Cisco documentation.

## 12. Senior troubleshooting scenario

**Scenario:** There are 100 branches. Twenty branches lose their
Validator control connection. All 20 can ping the Validator and still
have Internet access. The other 80 branches are healthy. The affected 20
branches use the same ISP and their connection history indicates a
Validator timeout.

Investigation sequence: 1. Confirm exact affected branches, transport
and timestamps. 2. Compare affected branches with healthy branches. 3.
Identify shared dependencies: ISP, regional edge, firewall, NAT pool,
route, DNS or upstream security service. 4. Verify whether the Validator
receives the connection attempts. 5. Compare source public IP/port and
NAT translations. 6. Check return-path routing and firewall session
logs. 7. Verify Validator service health and capacity. 8. Correlate
packet captures and logs before assigning root cause. 9. Restore service
through an approved change or provider escalation. 10. Validate control
connections, OMP, tunnels, BFD and application traffic.

**Interview-quality principle:** Ping and Internet access do not prove
that the required secure control session works. Use evidence from both
sides of the connection and isolate the shared failure domain before
concluding that the ISP or Validator is at fault.

## 13. Knowledge check

1.  What is the primary role of the Validator?
2.  Does the Validator normally forward user application traffic?
3.  What is the difference between a certificate and a private key?
4.  Why does challenge-response help authenticate a device?
5.  Why can NAT complicate onboarding?
6.  Does successful ping prove that a secure control connection can
    form?
7.  If Validator is UP but Controller is DOWN, which relationship should
    be isolated?
8.  Does a Validator outage necessarily stop all existing branch
    application traffic?
9.  Why must packet captures be correlated with NAT and device logs?
10. What would you compare when only branches on one ISP are affected?

## 14. Key takeaways

-   The Validator (historically vBond) supports orchestration,
    authentication/validation and controller discovery.
-   It is not normally in the user application forwarding path.
-   Onboarding depends on underlay reachability, identity, certificates,
    organisation consistency, time, firewall/NAT and controller
    availability.
-   Control connections and data-plane tunnels serve different purposes.
-   Ping success does not prove secure control connectivity.
-   Troubleshoot by scope and layer, and validate both control-plane and
    application outcomes after recovery.
-   Release-specific behaviour must be checked against Cisco
    documentation.

## References

-   [Cisco SD-WAN
    documentation](https://www.cisco.com/c/en/us/support/routers/sd-wan/series.html)
-   [Cisco Learning Network](https://learningnetwork.cisco.com/)
-   [Cisco SD-WAN product
    information](https://www.cisco.com/site/us/en/products/networking/sdwan/index.html)

------------------------------------------------------------------------

*This document records the vBond/Validator concepts covered so far.
Advanced redundancy, installation, certificate lifecycle, detailed
ports, monitoring and production design remain future study modules.*
