# Rishi Kumar

<p align="center">+91-8757991187 &nbsp; | &nbsp; <a href="mailto:rishikumar.jazz098@gmail.com">rishikumar.jazz098@gmail.com</a> &nbsp; | &nbsp; <a href="https://linkedin.com/in/rishi-kumar-in">linkedin.com/in/rishi-kumar-in</a> &nbsp; | &nbsp; <a href="https://github.com/rishicyber/">github.com/rishicyber</a></p>



## Professional Summary

- Product Engineer with **4.5+ years of experience** in **C and Python development**, building and maintaining **telecom charging systems** involving **Diameter ACR/ACA processing**, **AVP parsing**, **Rf interface flows**, **Cassandra persistence**, and **CDR generation**.
- Hands-on Python developer with experience building **Diameter traffic generators and test servers**, **FastAPI REST APIs**, and **data-processing and Excel automation tools**, along with containerized deployments using **Docker**, **Kubernetes/Minikube**, and **AWS**.


## Professional Experience

### Tata Consultancy Services | Bangalore, India

#### Product Engineer

<div><strong>Project: 4G-CDOT</strong><span style="float: right;"><strong>September 2025 – Present</strong></span></div>

- Optimized and maintained the core **Charging Data Function (CDF) in C**, processing **Diameter Accounting-Request (ACR) messages** from **IMS/LTE network elements** and supporting **offline charging** and downstream **CDR generation**. The production flow processes **Start, Interim, Stop, and Event** accounting data, improving performance by checking for mandatory AVPs early and returning immediately when they are missing.
- Implemented and maintained **Diameter packet-parsing logic in C**, locating **AVPs** by code, decoding typed values, and mapping charging attributes into defined **C structures** for downstream processing. The CDF implementation uses **AVP lookup** and type-specific extraction routines before populating internal ACR buffers.
- Built and deployed a **local Diameter test server on Minikube using kubectl** to receive generated ACR traffic, return **ACA responses**, and validate protocol behavior, AVP encoding, message sequencing, and error scenarios without dependency on external network elements.
- Developed a **Python-based Diameter traffic generator** using **python-diameter** to generate configurable ACR Start, Interim, Stop, and Event messages with **nested/grouped AVPs**, enabling repeatable end-to-end testing of offline charging flows.
- Worked on **session correlation and charging-data integrity**, combining Start, Interim, and Stop ACR information and maintaining **processing checkpoints** to support complete, consistent **CDR generation**. The CDF processing pipeline can recover missing values from Interim or Start records and persists its latest processing checkpoint.

#### Systems Engineer

<div><strong>Project: 5G-CORE</strong><span style="float: right;"><strong>July 2022 – August 2025</strong></span></div>

- Built a **Python/Clang source-code instrumentation tool** to parse a large **C++ codebase** and automatically insert logging templates at **function entry/exit, if/else, and switch blocks** across **70–80 source files**, eliminating manual identification of logging insertion points and improving logging coverage.
- Built a **Python-based VM setup utility** that executes shell commands to install required packages, configure system environment variables, and run the codebase installation script, reducing fresh VM setup time from **a full workday to ~2 hours**.
- Built an **asynchronous FastAPI endpoint** that accepts subscriber CSV files via file upload and updates the **Redis cache**, allowing IMS teams to add or update subscriber data directly through the web-based monitoring system.
- Built a **multithreaded Python/Pexpect load-testing framework** that reads VM IPs and SSH credentials from JSON, remotely launches configurable numbers of simulated **5G UEs**, and sends runtime commands for handover and other UE scenarios, reducing test setup from **3–4 hours of manual work by a 4-person team to ~30 minutes**.
- Built a **C++ runtime log-filtering process** that dynamically adjusts logging by **PLMN ID and log level** without restarting the application, reducing test log sizes from **20–30 GB to single-digit GB** and removing the need for config changes or manual grep filtering.
- Built a **Python performance-analysis tool** that cleans and parses CPU/memory logs from 5G Core network functions (NRF, AMF, AUSF, PCF, SMF, UDM, UDR) and generates **Matplotlib time-series graphs** for long-running load tests, helping identify memory leaks, CPU spikes, and VM resource constraints.



## Skills

**Programming Languages:** Python, Object Oriented Programming<br>
**Frameworks:** Docker + Compose, Minikube(kubectl), Nginx, Wireshark, FastAPI, Postman, RAG,  AWS, , Matplotlib, Pandas, Numpy, openpyxl, Git<br>
**AI tools:** [Microsoft Certified Github Copilot](https://learn.microsoft.com/en-gb/users/rishikumar-4376/credentials/8e1d02063bfe94b4), Ollama, Codex, LMStudio<br>
**DSA:** [Leetcode 1,000+](https://leetcode.com/u/rishi_kr/)<br>


## Education

<div><strong>Bachelor of Technology, Information Technology</strong><span style="float: right;"><strong>GPA: 9.0 / 10.0</strong></span>
<br>Institute of Engineering and Management<span style="float: right;"><strong>August 2018 - July 2022</strong></span></div>
