# Tomcat Penetration Testing

This project focused on identifying and exploiting vulnerabilities in Apache Tomcat, a widely used web server and servlet container. By simulating a real-world attack environment, I explored potential security risks like file upload vulnerabilities and demonstrated both automated and manual exploitation techniques.

📋 Key Highlights:
- Lab Setup: Configured Tomcat on an Ubuntu server and prepared a Kali Linux attacker machine for penetration testing.
- Enumeration: Performed network scans and identified potential entry points using tools like Nmap.
- Exploitation:
-- Leveraged Metasploit's tomcat_mgr_upload module for automated exploitation, achieving a reverse shell.
-- Conducted manual attacks by crafting and deploying .war files for reverse and web shells.
-- Utilized tools like msfvenom and Python's SimpleHTTPServer for payload delivery.
- Key Findings: Identified misconfigurations and default credential vulnerabilities that could lead to Remote Code Execution (RCE).

📚 Conclusion:
The project emphasized the critical importance of securing default configurations, updating systems, and conducting regular security assessments. Organizations using Apache Tomcat can mitigate risks by adopting these best practices.

🌟 This hands-on experience deepened my expertise in web server penetration testing, manual exploitation techniques, and vulnerability assessment.

💡 Tools Used: Metasploit, Nmap, Python, Kali Linux, Ubuntu, WAR/JSP deployment.

🔗 Let's discuss how robust testing can elevate security for web applications!