<h1 align="center"> Setting Up Secure Industrial Network Architecture Multi Department Segmentation </h1>

<div style="background-color: #1e1e1e; padding: 15px; border-radius: 5px; border-left: 5px solid #007acc;">
  <strong>Tool Used:</strong>
  <ul>
    <li><a href="https://www.netacad.com/cisco-packet-tracer"> Cisco Packet Tracer </li>
  </ul>
</div>

<h2>1. Project Overview</h2>

This project demonstrates the design and implementation of a scalable, high-availability network architecture suitable for modern industrial environments. The primary goal was to create a robust "Star Topology" that provides logical segmentation between departments, optimizing performance and establishing a foundation for advanced security protocols.

<h2>2. Technical Architecture & Core Skills</h2>

- **Star Topology Implementation:** Designed a centralized distribution model to ensure network resilience and simplified management.

- **Layer 2 Segmentation (VLANs):** Partitioned the network into specific broadcast domains (VLAN 10, 20, 30) to reduce congestion and isolate departmental traffic.

- **Layer 3 Inter-VLAN Routing:** Configured a "Router-on-a-Stick" (ROAS) model using sub-interfaces to enable communication between isolated segments.

- **Trunking Protocols (IEEE 802.1Q):** Deployed 802.1Q encapsulation on inter-switch and router links to facilitate multi-VLAN data transport.

<h2>3. Step-by-Step Build Process</h2>

<p align="center">
<b>Infrastructure Layer</b>
</p>

I deployed a Cisco 1941 Router and a series of 2950T-24 Switches. By placing a distribution switch at the core, I ensured that a failure at an individual department switch would not impact the rest of the facility's operations.
<br />
<img width="98%" height="98%" alt="Screenshot 2026-01-10 204432" src="https://github.com/user-attachments/assets/192e576e-2b3c-4b45-a3bb-1abb8721d41e" />

<p align="center">
<b>Logical Segmentation</b>
</p>

I manually defined the VLAN database across all switches to ensure consistency. Each departmental port was configured as an "access port" assigned to its specific VLAN ID, ensuring that devices were locked into their designated network segment.
<br />
<img width="98%" height="98%" alt="Screenshot 2026-01-10 211504" src="https://github.com/user-attachments/assets/d8cbbbf7-d280-4269-8551-d5f487e5c56a" />

<p align="center">
<b>Gateway Configuration</b>
</p>

I established virtual sub-interfaces on the router to act as the "Default Gateway" for each VLAN. This allows the router to process and move packets between departments while maintaining logical separation.
<br />
<img width="98%" height="98%" alt="Screenshot 2026-01-10 212712" src="https://github.com/user-attachments/assets/638133be-ba86-4d2d-89b0-dfc7f6c31ec2" />

<h2>4. Technical Troubleshooting Log: Resolving Trunking and Sync Errors</h2>
During the deployment phase, I encountered a localized connectivity failure on one specific access switch (Switch 3). While the physical link was active, inter-VLAN pings were failing.

- **Diagnosis:** I used a "Known-Good" device (PC 5) as a baseline to verify the trunk path to the core. This allowed me to isolate the issue to the local port logic on Switch 3.

- **Resolution:** I discovered a synchronization mismatch within the simulation environment and an incomplete port-to-VLAN mapping. I re-applied the port assignments via the CLI and executed the write command to commit the Running-Config to Non-Volatile Random Access Memory (NVRAM). This forced a hardware re-sync, successfully restoring full connectivity across the star.

<img width="98%" height="98%" alt="Screenshot 2026-01-10 214458" src="https://github.com/user-attachments/assets/03a12d4a-16e1-454e-8deb-f6c1b0b1c661" />

<h1>5. Final Reflection</h1>

Building this multi-segment architecture provided me with a deep, hands-on understanding of how physical hardware and logical segmentation must align to create a reliable system. My biggest takeaway was the critical importance of configuration discipline; I learned that even a perfectly designed network can fail due to minor synchronization issues or incomplete port mapping across a star topology.

This project reinforced my ability to diagnose complex failures by isolating variables and using "known-good" reference points to find the root cause of a problem. By successfully implementing Inter-VLAN routing, I gained practical experience in managing traffic flow between isolated departments while maintaining the integrity of the overall infrastructure. Ultimately, this process taught me that building a resilient system requires not just technical knowledge, but the persistence to troubleshoot through simulation bugs and hardware inconsistencies until full connectivity is achieved.

Thank you for taking the time to review my project and for your consideration of my work.
