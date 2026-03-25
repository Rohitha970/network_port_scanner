 Network Port Scanner GUI
AICTE - Edunet Virtual Internship Project (Cybersecurity)

This project was developed during my internship with Edunet Foundation & VOIS for Tech. It is a Python-based security tool that utilizes the Nmap engine to perform network reconnaissance through a Graphical User Interface.

 Project Objective
The goal was to create an accessible tool for identifying active services and open ports on a network, helping to map the "attack surface" of a target system during the reconnaissance phase of a security audit.

 Technical Stack
Language: Python 3.x

Core Engine: Nmap (Network Mapper)

Library: python-nmap

Interface: Tkinter (GUI)

 Internship Test Results
 
I successfully validated the scanner using the following test cases:

Localhost Scan (127.0.0.1): Identified active Windows services:

Port 135 (MSRPC): Open

Port 445 (Microsoft-DS): Open

Remote Scan: Verified connectivity and port discovery using scanme.nmap.org.

Error Handling: Confirmed that the GUI provides a "Resolution Error" popup when invalid IP addresses are entered.

🚀 How to Run:

Install Nmap: Ensure Nmap is installed on your OS from nmap.org.
Install Library:
pip install python-nmap
Execute:
python main.py

👤 Student Information:

Name: T Rohitha

AICTE ID: STU681206e0cfb661746011872
  
Internship ID: INTERNSHIP_17703809656985dea55aec7       

Domain: Cybersecurity Internship

Organization: Edunet Foundation / VOIS for Tech
