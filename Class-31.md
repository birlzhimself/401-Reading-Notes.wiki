
![image](https://github.com/birlzhimself/401-Reading-Notes/assets/122793759/b7b81513-ff39-41d8-a78f-e4d8f973bf2d)


## What is the main goal of Threat Hunting and how is it different from traditional threat monitoring?

The main goal of Threat Hunting is to proactively search for and identify cyber threats that may be lurking undetected in a network. It goes beyond traditional threat monitoring, which primarily relies on automated systems and alerts to detect known threats. Threat Hunting involves actively searching for indicators of compromise (IOCs) and patterns of malicious behavior that may indicate the presence of advanced or persistent threats that have evaded traditional security measures. The aim is to identify and mitigate threats before they cause significant damage or loss.

## What are the four types of YARA rules and what does each one of them use to identify and classify malicious software?

There are four types of YARA rules that can be used to identify and classify malicious software:

File-based Rules: These rules analyze the content and structure of files to identify specific patterns, signatures, or characteristics associated with malicious software. They can target file metadata, file headers, or file sections to detect known malware or specific behavior.

String-based Rules: String-based rules focus on searching for specific text strings or sequences of characters that are commonly found in malware code or behavior. These rules can target specific function names, API calls, URLs, or other strings associated with malicious activities.

Hexadecimal-based Rules: Hexadecimal-based rules utilize hexadecimal representations of bytes to match specific byte sequences commonly found in malware. These rules can be useful for identifying specific code patterns or malicious instructions within files.

Regular Expression-based Rules: Regular expression-based rules use powerful pattern matching techniques to define complex patterns or behaviors associated with malware. These rules can provide more flexibility and advanced matching capabilities, allowing for the detection of complex or polymorphic malware.

## How are YARA rules similar to how Anti-Virus programs detect malicious software?

YARA rules and Anti-Virus programs share similarities in how they detect malicious software. Both utilize pattern matching techniques to identify specific characteristics or behaviors associated with malware. They analyze files, strings, or other indicators to determine if they match known patterns or signatures of malicious software. However, YARA rules provide greater flexibility and customization options compared to traditional Anti-Virus programs, allowing security professionals to create and tailor rules based on their specific environment or security requirements. YARA rules can complement or even replace the signatures database of Anti-Virus programs, offering a more proactive and adaptable approach to detecting and classifying malicious software.

### Source

[What Are YARA Rules?](https://archerint.com/what-are-yara-rules/)

[Threat Hunting using YARA](https://www.geeksforgeeks.org/threat-hunting-using-yara/)