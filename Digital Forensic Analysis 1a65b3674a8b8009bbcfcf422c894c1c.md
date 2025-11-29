# Digital Forensic Analysis

Owner: Rushank

- **Description**: **Analysing Business Email Compromise(BEC) and Phishing Attacks**
- **Tools Used**: Wireshark, SMTP filters

---

- **Overview**
    
    Business Email Compromise (BEC) is one of the most prevalent and damaging scams affecting industries worldwide. BEC scams involve malicious actors gaining access to business email accounts to conduct unauthorised transactions, often resulting in significant financial losses. From 2016 to 2019 alone, BEC scams have caused an estimated $26 billion in losses globally.
    
    In this project, we aim to analyse and identify BEC scams through digital forensics techniques. By examining network traffic and email communications, we can uncover patterns and indicators of compromise, helping organizations to detect and prevent such fraudulent activities.
    

---

[pcap_files.zip](https://github.com/Rushank4593/assets-.gitkeep/blob/24471b7757e0e33bfed3c0e31acc30b4bf1c226c/pcap_files.zip)

---

- **Detailed Process of Filtering and Analyzing Network Traffic**
    
    **A.pcap:**
    
    1. **Open the .pcap File**: Load the A.pcap file into Wireshark.
    2. **Apply the Filter**: Use the filter `smtp contains "FROM"` to focus on SMTP packets that contain the "FROM" field.
    3. **Identify the Log**: This filter narrows down the packets to those that include the sender's email address. In this case, it identified a single log from `xxxxxx@xxxxx.co.uk` with the source IP address `192.168.1.4`.
    4. **Analysis**: Upon further investigation, it was determined that this email is from a legitimate company source and not a malicious actor. This highlights the importance of verifying the legitimacy of email sources to avoid false positives in the analysis.
    
    **B.pcap:**
    
    1. **Open the .pcap File**: Load the B.pcap file into Wireshark.
    2. **Apply the Filter**: Use the same filter `smtp contains "FROM"` to focus on SMTP packets that contain the "FROM" field.
    3. **Identify the Log**: This filter narrows down the packets to those that include the sender's email address. In this case, it identified a single log from `gurpartap@patriots.in` with the source IP address `10.10.1.4`.
    4. **Analysis**: Similar to A.pcap, this email was found to be from a legitimate company source. This reinforces the need for thorough verification processes to distinguish between legitimate and malicious emails.
    
    **C.pcap:**
    
    1. **Open the .pcap File**: Load the C.pcap file into Wireshark.
    2. **Apply the Filter**: Use the filter `smtp contains "FROM"` to focus on SMTP packets that contain the "FROM" field.
    3. **Analyze the Results**: This filter initially identified over 20 emails. Upon further inspection, it was found that all these emails originated from the same source IP address `10.6.1.104` and had "yourlife" as the first name in all of those emails.
    4. **Analysis**: The high volume of emails from the same source IP address and the repetitive use of "yourlife" as the first name are clear indicators of a potential DDOS attack. The attacker is likely trying to flood the network with phishing emails to exploit assets, which is a common tactic in BEC scams to overwhelm the target and increase the chances of successful compromise.
    

---

- **Screenshot Subject Lines of emails**
    - A.pcap
        
        ![A.pcap_mail subject.png](https://github.com/Rushank4593/assets-.gitkeep/blob/56c6d5ef9765028b88fcd5b4447dc0dcbb46d5d2/A.pcap_mail_subject.png)
        
    - B.pcap
        
        ![B.pcap_mail subject.png](https://github.com/Rushank4593/assets-.gitkeep/blob/56c6d5ef9765028b88fcd5b4447dc0dcbb46d5d2/B.pcap_mail_subject.png)
        
    - C.pcap
        
        ![C.pcap_mail subject.png](https://github.com/Rushank4593/assets-.gitkeep/blob/56c6d5ef9765028b88fcd5b4447dc0dcbb46d5d2/C.pcap_mail_subject.png)
        
    - D.pcap
        
        ![D.pcap_mail subject.png](https://github.com/Rushank4593/assets-.gitkeep/blob/56c6d5ef9765028b88fcd5b4447dc0dcbb46d5d2/D.pcap_mail_subject.png)
        
    

---

- **Key Findings**
    - **Malicious IP Addresses**: Identified IP addresses involved in BEC scams from multiple .pcap files.
    - **Analysis Process**: Detailed the steps taken to filter and analyze network traffic for BEC indicators.
    - **Phishing Email Subject Lines**: Extracted subject lines from phishing emails to understand the nature of the scams.

---

- **Conclusion**
    
    By leveraging digital forensics and network analysis tools, this project provides valuable insights into the detection and prevention of Business Email Compromise scams. The findings and techniques developed can help organizations safeguard against such fraudulent activities and mitigate financial losses.
