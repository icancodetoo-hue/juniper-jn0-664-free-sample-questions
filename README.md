# Service Provider Routing and Switching, Professional (JNCIP-SP) (JN0-664) Free Sample Questions

Prepare for the **Service Provider Routing and Switching, Professional (JNCIP-SP)** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/juniper/jn0-664/).*

## Sample Questions

### Question 1

Which statement is true regarding BGP FlowSpec?

- A) It is used to protect a network from denial-of-service attacks dynamically
- B) It uses dynamically created routing policies to protect a network from denial-of-service attacks
- C) It uses a remote triggered black hole to protect a network from a denial-of-service attack
- D) It verifies that the source IP of the incoming packet has a resolvable route in the routing table

<details>
<summary>Click to reveal answer</summary>

**Answer: A) It is used to protect a network from denial-of-service attacks dynamically**
</details>

---

### Question 2

When building an interprovider VPN. you notice on the PE router that you have hidden routes which are received from your BGP peer with family inet labeled-unicast configured.

Which parameter must you configure to solve this problem?

- A) Under the family inet labeled-unicast hierarchy, add the resolve-vpn parameter
- B) Under the protocols mpls hierarchy, add the traffic-engineering parameter
- C) Under the family inet labeled-unicast hierarchy, add the explicit null parameter
- D) Under the protocols ospf hierarchy, add the traffic-engineering parameter

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Under the family inet labeled-unicast hierarchy, add the resolve-vpn parameter**
</details>

---

### Question 3

You want to ensure that a single-area OSPF network will be loop free.
In this scenario, what are two requirements that satisfy this requirement? (Choose two.)

- A) The DR/BDR ensures that each node within an area has the same information in their LSDBs
- B) The Shortest Path First algorithm must prune looped paths
- C) Nodes within an area must connect in a full mesh
- D) All nodes within an area must have the same information in their LSDBs

<details>
<summary>Click to reveal answer</summary>

**Answer: B) The Shortest Path First algorithm must prune looped paths and D) All nodes within an area must have the same information in their LSDBs**
</details>

---

### Question 4

You are configuring a BGP signaled Layer 2 VPN across your MPLS enabled core network. Your PE-2 device connects to two sites within the same VPN.
In this scenario, which statement is correct?

- A) You must create a unique Layer 2 VPN routing instance for each site on the PE-2 device
- B) By default on PE-2, the site’s local ID is automatically assigned a value of 0 and must be configured to match the total number of attached sites
- C) You must use separate physical interfaces to connect PE-2 to each site
- D) By default on PE-2, the remote site IDs are automatically assigned based on the order that you add the interfaces to the site configuration

<details>
<summary>Click to reveal answer</summary>

**Answer: D) By default on PE-2, the remote site IDs are automatically assigned based on the order that you add the interfaces to the site configuration**
</details>

---

### Question 5

You are using a Layer 3 VPN to connect two customer sites. The VPN routes for the customer networks appear as hidden in the bgp.l3vpn.0 routing table on the PE routers.
What is causing this problem?

- A) The routes use overlapping IP addresses
- B) There is a routing loop in the service provider backbone
- C) There is not an established MPLS LSP between the two PE routers
- D) Route targets are not configured

<details>
<summary>Click to reveal answer</summary>

**Answer: C) There is not an established MPLS LSP between the two PE routers**
</details>

---

### Question 6

You are a network architect for a service provider and want to offer Layer 2 services to your customers. You want to use EVPN for Layer 2 services in your existing MPLS network.
Which two statements are correct in this scenario? (Choose two.)

- A) Segment routing must be configured on all PE routers
- B) EVPN uses Type 2 routes to advertise MAC address and IP address pairs learned using ARP snooping
- C) EVPN uses Type 3 routes to join a multicast tree to flood traffic
- D) VXLAN must be configured on all PE routers

<details>
<summary>Click to reveal answer</summary>

**Answer: B) EVPN uses Type 2 routes to advertise MAC address and IP address pairs learned using ARP snooping and C) EVPN uses Type 3 routes to join a multicast tree to flood traffic**
</details>

---

### Question 7

Which two statements are correct about VPLS tunnels? (Choose two.)

- A) BGP-signaled VPLS tunnels require manual provisioning of sites
- B) LDP-signaled VPLS tunnels only support control bit 0
- C) LDP-signaled VPLS tunnels use auto-discovery to provision sites
- D) BGP-signaled VPLS tunnels can use either RSVP or LDP between the PE routers

<details>
<summary>Click to reveal answer</summary>

**Answer: B) LDP-signaled VPLS tunnels only support control bit 0 and D) BGP-signaled VPLS tunnels can use either RSVP or LDP between the PE routers**
</details>

---

### Question 8

You have an L2VPN connecting two CEs across a provider network that runs OSPF. You have OSPF configured on both CEs.
Which two statements are correct in this scenario? (Choose two.)

- A) OSPF neighborship is formed between the CEs and PEs
- B) OSPF neighborship is formed between the two CEs
- C) The CE and PE OSPF areas must match
- D) The CE and PE OSPF areas can be different

<details>
<summary>Click to reveal answer</summary>

**Answer: B) OSPF neighborship is formed between the two CEs and D) The CE and PE OSPF areas can be different**
</details>

---

### Question 9

You are configuring anycast RP for load balancing and redundancy in your PIM-SM domain. You want to share active sources between RPs.
In this scenario, what are two solutions that will accomplish this task? (Choose two.)

- A) Configure MSDP on each RP router
- B) Configure anycast PIM with the rp-set statement on each RP router
- C) Configure anycast PIM with the rp-set statement on each source DR router
- D) Configure MSDP on each source DR router

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Configure MSDP on each RP router and B) Configure anycast PIM with the rp-set statement on each RP router**
</details>

---

### Question 10

Which three statements about IS-IS in a multi-area network are correct? (Choose three.)

- A) Internal L1 PDUs are flooded to all L1 routers in other areas
- B) External L2 PDUs are only flooded to the local area’s L2 routers
- C) Internal L1 PDUs are flooded to the local area’s L2 routers
- D) External L2 PDUs are flooded to all L2 routers in other areas
- E) Internal L1 PDUs are only flooded to the local area's L1 routers

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Internal L1 PDUs are flooded to the local area’s L2 routers and D) External L2 PDUs are flooded to all L2 routers in other areas and E) Internal L1 PDUs are only flooded to the local area's L1 routers**
</details>

---

### Question 11

Which two statements about IS-IS are correct? (Choose two.)

- A) CSNPs are flooded periodically
- B) PSNPs are flooded periodically
- C) PSNPs contain only descriptions of LSPs
- D) CSNPs contain only descriptions of LSPs

<details>
<summary>Click to reveal answer</summary>

**Answer: A) CSNPs are flooded periodically and C) PSNPs contain only descriptions of LSPs**
</details>

---

### Question 12

You must alter class-of-service values in packets on the outbound interface of an edge router.

In this scenario, which CoS component allows you to accomplish this task?

- A) output policer
- B) scheduler
- C) rewrite rules
- D) forwarding classes

<details>
<summary>Click to reveal answer</summary>

**Answer: C) rewrite rules**
</details>

---

### Question 13

When using 0SPFv3 for an IPv4 environment, which statement is correct?

- A) OSPFv3 only supports IPv4
- B) OSPFv3 is not backward compatible with IPv4
- C) OSPFv3 supports both IPv6 and IPv4, but not in the same routing instance
- D) OSPFv3 supports IPv4 only on interfaces with family inet6 defined

<details>
<summary>Click to reveal answer</summary>

**Answer: D) OSPFv3 supports IPv4 only on interfaces with family inet6 defined**
</details>

---

### Question 14

By default, which statement is correct about OSPF summary LSAs?

- A) The metric associated with a summary route will be equal to the lowest metric associated with an individual contributing route
- B) The area-range command must be installed on all routers
- C) Type 3 LSAs are advertised for routes in Type 1 LSAs
- D) All Type 2 and Type 7 LSAs will be summarized into a single Type 5 LSA

<details>
<summary>Click to reveal answer</summary>

**Answer: A) The metric associated with a summary route will be equal to the lowest metric associated with an individual contributing route**
</details>

---

### Question 15

Your organization manages a Layer 3 VPN for multiple customers. To support advanced route filtering on your PE routers, you must advertise more than one BGP community on advertised VPN routes to remote PE routers.

Which routing-instance configuration parameter would support this requirement?

- A) vrf-target import
- B) vrf-export
- C) vrf-target export
- D) vrf-import

<details>
<summary>Click to reveal answer</summary>

**Answer: B) vrf-export**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch JN0-664 Practice Simulator**](https://mockingowl.com/exams/juniper/jn0-664/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full JN0-664 Exam**](https://mockingowl.com/exams/juniper/jn0-664/)

---

*JN0-664 practice test, JNCIP-SP exam, JN0-664 study guide, Juniper JNCIP-SP, JN0-664 cost, Juniper SP professional certification*
