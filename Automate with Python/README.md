# Python Automation: Web Scraping, RPA & Excel Reporting

This repository documents the development of automated workflows to bridge the gap between web-based data and professional reporting. These projects focus on Robotic Process Automation (RPA), converting manual data tasks into "one-click" executable solutions.

## PROJECT SCOPE

### **Phase 1: Web Automation (Selenium & ChromeDriver)**
* **Dynamic Scrapping:** Automating the news extraction process using Selenium.
* **Driver Configuration:** Implementing ChromeDriver and navigating "Headless Mode" for background execution.
* **Element Selection:** Advanced techniques for finding and interacting with dynamic web elements.
* **Deployment:** Packaging Python scripts into standalone **.exe** files for daily scheduled runs.

### **Phase 2: Excel RPA (Robotic Process Automation)**
* **Automated Reporting:** Programmatically creating Pivot Tables and writing Excel formulas via Python.
* **Data Visualization:** Generating Bar Charts and formatting cells for professional aesthetic output.
* **Batch Processing:** Converting Pivot Tables into standardized Excel reports with one-click automation.

## THE "SELENIUM BATTLE" & SYSTEM ADAPTATION

Automating modern web environments using tutorial logic presented significant technical friction:

* **Environment Discrepancy:** Navigating the major changes in Selenium syntax and ChromeDriver compatibility that have occurred since the tutorial's release.
* **AI Collaboration & Correction:** Faced several instances where AI-generated solutions resulted in errors. This required a deep-dive into documentation to "debug the AI" and find the correct path forward.
* **Meticulous File Management:** Managed **9 individual .ipynb files**, each dedicated to a specific automation hurdle, ensuring that every segment of the pipeline was stable before integration.

## CHALLENGES

* **The "Invisible" Driver:** Setting up the interaction between Python and the Chrome browser required precise pathing and version matching that was highly sensitive to errors.
* **Executable Complexity:** Converting `.py` to `.exe` presented unexpected OS-level challenges, requiring patience to ensure the final tool was portable and functional.
* **Volatile Web Elements:** Identifying web elements that changed frequently required a resilient and iterative approach to coding.

## SOLUTIONS

* **Resilience & Research:** Refused to quit when both the tutorial and AI provided non-functional code; utilized independent testing to find the working syntax.
* **Modular Development:** Broke the automation process into 9 distinct segments to isolate bugs and ensure high-quality, error-free final scripts.
* **Process-Oriented Mindset:** Focused on the "logic of automation" rather than just copying code, allowing for the successful adaptation of outdated tutorial steps to the modern web.