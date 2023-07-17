## What are the three common stages of the Penetration Testing process and what tasks are performed at each one?

Planning and Reconnaissance: In this stage, the penetration tester gathers information about the target system or network. This includes identifying the scope of the test, understanding the target's infrastructure, and performing reconnaissance to gather information about potential vulnerabilities. The tasks involved may include researching the target, identifying potential attack vectors, and gathering publicly available information.

Scanning and Enumeration: This stage involves actively scanning the target system or network to discover vulnerabilities. The penetration tester uses various tools and techniques to identify open ports, services, and potential vulnerabilities. This includes conducting vulnerability scanning, network scanning, and enumeration to gather specific details about the target. The tasks involved may include port scanning, service identification, and vulnerability assessment.

Exploitation and Reporting: In this stage, the penetration tester attempts to exploit the identified vulnerabilities to gain unauthorized access or extract sensitive information. The goal is to simulate real-world attacks and assess the potential impact of successful exploits. After successful exploitation, the tester documents the vulnerabilities and provides a detailed report to the client, including the identified security weaknesses and recommended mitigation measures. The tasks involved may include attempting to gain unauthorized access, escalating privileges, and documenting the findings in a report.

## Explain a “main-in-the-middle proxy” in non-technical terms.

A "man-in-the-middle proxy" is a term used to describe a type of attack or tool that intercepts communication between two parties, allowing the attacker to view and manipulate the data transmitted between them. In non-technical terms, imagine you have two friends, Alice and Bob, who want to exchange secret messages. However, you want to eavesdrop on their conversation without their knowledge. To achieve this, you position yourself between Alice and Bob, pretending to relay their messages to each other while secretly reading and altering the content. This way, you act as the "man-in-the-middle" and have the ability to intercept, modify, or even block their communication.

In the context of computer security, a "man-in-the-middle proxy" refers to a tool or technique that allows an attacker to intercept and manipulate network traffic between two parties, such as a client and a server. It can be used for various purposes, including monitoring and modifying data, stealing sensitive information (like login credentials), injecting malicious code, or conducting other types of attacks.

## What are the 2 spiders available for use in ZAP?

In the ZAP (Zed Attack Proxy) tool, there are two main spiders available for use:

Traditional Spider: This spider is a basic web crawler that systematically browses through a target website, following links to discover and map its structure. It's best suited for situations where you want to comprehensively analyze a website's content, identify potential vulnerabilities, and gather information about its structure and functionality.

AJAX Spider: This spider is designed specifically for websites that heavily rely on AJAX (Asynchronous JavaScript and XML) technology. AJAX allows websites to dynamically update content without requiring a full page reload. The AJAX Spider can analyze these dynamic aspects of a website, such as JavaScript-based functionality or data exchange with the server. It's best suited for situations where the target website extensively uses AJAX and you want to ensure comprehensive testing and identification of vulnerabilities related to this technology.