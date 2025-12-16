Cybersecurity Workshop Planner (420-620 Web Stream)

A single-page interactive application designed to assist instructors and coordinators in planning, structuring, and proposing a cybersecurity workshop for the final web stream course (420-620).

This tool bridges the gap between educational requirements and industry standards (EC-Council & Cisco), providing a clear pathway for integrating security concepts into a web development curriculum.

🎯 Project Goal

The primary objective is to facilitate the organization of a workshop that teaches defensive coding through practical, hands-on security labs. The planner helps users:

Select a Teaching Track: Compare Offensive (Red Team) vs. Defensive (Blue Team) methodologies.

Validate Infrastructure: Ensure student laptops meet the hardware requirements for virtualization.

Facilitate Communication: Generate professional email proposals to department coordinators.

✨ Key Features

1. Curriculum Pathways (Interactive Comparison)

Red Team vs. Blue Team: Toggle between two distinct pedagogical approaches.

Red Team: Focuses on breaking code (SQLi, XSS) using Kali Linux and Burp Suite.

Blue Team: Focuses on availability and defense (Load Testing, WAF) using JMeter and ModSecurity.

Radar Chart Visualization: A dynamic Chart.js radar chart visually compares the skill emphasis of each track (e.g., Exploitation vs. Configuration).

2. Laboratory Infrastructure Dashboard

Hardware Validation: Visual guides for Host RAM, Storage, and CPU requirements optimized for VirtualBox.

RAM Allocation Chart: A Donut chart illustrating why 16GB of RAM is the optimal recommendation (Host OS + Kali VM + Target VM).

Critical Configuration Checklist: Interactive details on essential setup steps to avoid classroom technical failures:

Disabling Hyper-V/WSL2 on Windows.

Using "NAT Network" for isolated yet connected VM environments.

3. Communication Strategy (Draft Generator)

Dynamic Email Builder: Generates ready-to-send email drafts for proposing the workshop.

Tone Selection: Choose between three distinct tones:

Detailed & Comprehensive (Recommended)

Concise & Action-Oriented

Casual & Quick

One-Click Copy: Easily copy the generated draft to the clipboard.

🛠️ Technology Stack

This is a lightweight, client-side application contained within a single HTML file.

HTML5: Semantic structure.

Tailwind CSS (CDN): Responsive styling, layout, and typography.

JavaScript (Vanilla): Logic for state management, tab switching, and chart updates.

Chart.js (CDN): Rendering the interactive Radar and Donut charts.

FontAwesome (CDN): Iconography for visual cues.

🚀 How to Use

Download: Save the Cybersecurity_Workshop_Planner_420_620.html file to your computer.

Run: Open the file in any modern web browser (Chrome, Firefox, Edge, Safari). No server or installation is required.

Explore:

Click the "Red Team" / "Blue Team" buttons to see how the curriculum focus changes.

Review the Infrastructure section to prepare lab instructions.

📝 Context & Mapping

The content within this planner is based on internal mapping to:

EC-Council: Certified Ethical Hacker (CEH) and Certified Network Defender (CND).

Cisco Networking Academy: Ethical Hacker and Cybersecurity Essentials courses.

This tool is intended for educational planning purposes within the 420-620 course context.

⚠️ Disclaimer

This application was developed by Cyber Soho as an independent educational aid.

It is not officially affiliated with, endorsed by, or sponsored by EC-Council (International Council of E-Commerce Consultants) or Cisco Systems, Inc.

Any references to specific curricula (such as CEH, CND, Ethical Hacker, or Cybersecurity Essentials) are used strictly for educational comparison, curriculum mapping, and planning purposes. All trademarks, service marks, and trade names are the property of their respective owners.