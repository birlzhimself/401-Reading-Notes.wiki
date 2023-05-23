## List 2 differences between firewalls and an IDS?

Differences between Firewalls and an IDS:

Function: Firewalls primarily focus on preventing unauthorized access to a network by controlling incoming and outgoing traffic based on predetermined rules. They act as a barrier between networks and filter traffic based on factors such as source IP, destination IP, ports, and protocols. On the other hand, Intrusion Detection Systems (IDS) monitor network or host activities to identify and alert about suspicious or malicious behavior.

Action: Firewalls take preventive action by blocking or allowing network traffic based on defined rulesets. They can drop or reject packets that violate the specified rules. In contrast, IDS systems are passive and primarily detect and alert on potential security incidents. They do not block or modify network traffic directly but rely on administrators or automated systems to respond to identified threats.

## Under what circumstances would you choose a network-based IDS over a host-based IDS?

Choosing Network-Based IDS (NIDS) over Host-Based IDS (HIDS):

Network-Based IDS (NIDS) and Host-Based IDS (HIDS) serve different purposes and are useful in different scenarios. You would choose a NIDS over a HIDS when:

Network Visibility: You want to monitor network traffic at a central point to gain visibility into overall network security. NIDS allows you to detect potential threats across multiple hosts and systems by analyzing network traffic patterns and behavior.

Network-Specific Threats: You are primarily concerned with detecting and preventing network-specific threats such as unauthorized access attempts, network scanning, network-based attacks (e.g., DDoS), or identifying malicious traffic patterns. NIDS excels at analyzing network packets and traffic to identify these types of threats.

## Name 3 major drawbacks of a NIDS?

Drawbacks of Network-Based IDS (NIDS):

Encrypted Traffic: NIDS may face challenges in analyzing encrypted traffic since the contents of the encrypted packets are not visible to the NIDS. This can limit the effectiveness of NIDS in detecting threats hidden within encrypted communications.

Network Overhead: NIDS can introduce network latency and overhead as it inspects network traffic in real-time. This can impact network performance, especially in high-traffic environments. Careful planning and deployment considerations are necessary to mitigate these performance impacts.

False Positives: NIDS systems have the potential to generate false positives, where benign or legitimate network activity is flagged as suspicious or malicious. This can lead to alert fatigue and unnecessary investigations if the NIDS rules or signatures are not properly tuned and maintained.

It's important to evaluate the specific requirements, network architecture, and security objectives when considering the use of NIDS or HIDS. Each has its strengths and weaknesses, and the choice depends on the desired scope of monitoring and the type of threats you aim to detect and mitigate.

### Source

[The Pros and Cons of Network Intrusion Detection Systems](https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

[Network Intrusion Detection and Prevention - CompTIA Security+ SY0-501 - 2.1](https://www.youtube.com/watch?v=hEgWPWIuq_s&ab_channel=ProfessorMesser)