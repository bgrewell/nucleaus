# Nucleus — Planning Document (v0.2)

## Status

Early planning draft. This document is the baseline “memory” plan and will be expanded into formal requirements and architecture docs.

---

## Naming (major platform concepts)

* **Nucleus Engine**: core daemon running on each switch
* **Genesis Switch**: the first switch bootstrapped/configured by an admin
* **Peer Switch(es)**: additional switches that are discovered and managed
* **Network Functions**: routing, firewall, DHCP, DNS, and other pure network capabilities
* **Service Functions**: core-but-not-network capabilities (e.g., provisioning, automation)
* **Adapters**: replaceable backend boundaries (e.g., **Provisioning Adapter**, **Automation Adapter**)
* **Web Console**: the web UI for administration
* **Enrollment**: secure onboarding/enrollment flow for switches/components
* **Transparent Mode**: stretch mode where Nucleus provides provisioning/automation support without owning DHCP/DNS

---

## 1) High-level vision

Nucleus is a platform that runs directly on one or more Linux-based network switches (whitebox SONiC or similar), providing:

* Network Functions on-switch (routing, firewall, DHCP, DNS, etc.)
* Service Functions that default to on-switch but can run off-switch for bigger deployments
* A fully Web Console-driven administration experience (eliminate manual steps wherever possible)
* Secure-by-default architecture across all components and communications, including Enrollment
* An aspirational Transparent Mode that provides provisioning/automation support without owning DHCP/DNS

---

## 2) Deployment model

### 2.1 Single-switch (initial) deployment

* The Genesis Switch is configured by an administrator for platform operation.
* The Nucleus Engine runs on the switch and serves as the foundational control/service layer.

### 2.2 Multi-switch (optional) deployment

* Peer Switch(es) are automatically discovered.
* Discovered Peer Switch(es) are brought under management by the platform (details TBD in later requirements).

---

## 3) Functional areas

### 3.1 Network Functions (on-switch)

These functions live on the switch(es):

* Routing
* Firewall
* DHCP
* DNS
* Other “pure network” functions (as applicable)

### 3.2 Service Functions (core, but not strictly network)

These functions:

* Default to running on the switch
* Must support running elsewhere (e.g., a higher-powered server) for bigger/more complex deployments

Initial examples called out:

* Provisioning
* Automation

### 3.3 Replaceability via Adapters

* Provisioning and automation should be architected to be as replaceable as possible (not tightly bound to specific packages).
* Initial intended backends:

  * MAAS (Provisioning Adapter)
  * Puppet (Automation Adapter)
* Expectation: a shim / abstraction layer exists where feasible to provide consistent interfaces.

---

## 4) Administration experience (Web Console first)

* 100% of basic administration functionality will be exposed via the Web Console.
* Manual processes will be eliminated everywhere possible.

---

## 5) Security posture (secure-by-default)

* Security is baked in everywhere possible.
* Encrypted communications between platform components.
* Secure Enrollment/onboarding of parts of the system to prevent unauthorized access.
* Sensible port/service exposure that supports “plug and boot” configuration while still restricting access to only what’s needed on the required network(s).

---

## 6) Transparent Mode (stretch goal)

A mode where the system can provide provisioning/automation support while the connected network retains control of network functions like DHCP/DNS:

* The platform transparently injects boot parameter information into DHCP responses
* Performs other operations as needed so the system works without “official” control of the network

---

## 7) Target hardware profile (initial assumption)

### 7.1 Baseline target

For early development, assume Nucleus can run on and manage:

* **Arista 7170-32CD** switches (available in-hand)

This is an initial assumption for practical development velocity.

### 7.2 Implications (directional)

* Network Functions are provided by the switch NOS and must be configurable via local OS access and/or a well-defined API.
* Nucleus Engine and applicable Service Functions must be runnable on the switch OS (including container execution).
* Future portability targets include Linux/ONIE-based whitebox switches (e.g., SONiC ecosystems).

---

## 8) Notes / placeholders for later expansion (intentionally empty for now)

* Discovery/enrollment flow details (Genesis Switch vs Peer Switches)
* Component boundaries (what lives inside Nucleus Engine vs separate services)
* Exact interface boundaries for Adapters
* Web Console scope definition for “basic administration”
* Transparent Mode technical approach and constraints
