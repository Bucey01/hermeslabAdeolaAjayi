# Hermes Lab – Automate It With Your Own Agent

**Name:** Adeola Ajayi

**Course:** INF601 – Advanced Programming in Python

**Concentration:** MPS – Cybersecurity

**Assignment:** Hermes Lab

---

## 1. Project Overview

The purpose of this assignment was to learn how to use a persistent AI agent to automate real tasks, develop a reusable skill, and understand how different agent harnesses operate.

For this assignment, I used Hermes, an AI agent running inside a Linux container on the course server. I selected three automation tasks related to Linux system administration and cybersecurity because they are relevant to my professional experience and career goals.

The three automation tasks were:

1. Linux System Health Check.
2. Linux Package Inventory and Verification.
3. Application Log Analysis.

I also developed a reusable Linux health check skill that allows the agent to perform system health checks by following predefined instructions.

## 2. Hermes Agent Setup

I connected to my assigned Linux container through SSH and created a Telegram bot using BotFather. I configured the Hermes environment with the required Telegram bot token and allowed user ID.

After completing the configuration, I tested the Telegram bot by sending messages and confirming that the Hermes agent responded successfully.

This setup allowed me to interact with the agent through Telegram and access the Linux container through SSH for independent verification.

Sensitive information, including authentication credentials and the Telegram bot token, is not intended to be included in this repository.

## 3. Automation 1 – Linux System Health Check

### Objective

The objective of this automation was to collect Linux system information, identify potential resource utilization issues, and generate a structured system health report.

### Automation Process

I instructed Hermes to use the reusable Linux health check skill to perform the following activities:

- Collect the hostname, current user, date, and system uptime.
- Collect memory utilization information.
- Review filesystem and disk utilization.
- Identify filesystems with utilization at or above 80 percent.
- Summarize system health findings.
- Provide recommendations based on the findings.
- Save the results in a Markdown report.

The agent used its available terminal and skill tools to collect system information and generate the report.

### Verification

I independently connected to the Linux container through SSH and reviewed the generated report. I compared the reported information with actual system command outputs to ensure accuracy.

Where necessary, I provided additional instructions to improve the report and correct incomplete information.

### Output Files

- `runs/system_health_report.md`
- `runs/task1_transcript.txt`

## 4. Automation 2 – Linux Package Inventory and Verification

### Objective

The objective of this automation was to collect information about installed Linux software packages and generate a structured package inventory.

Package inventory is important in system administration and cybersecurity because it helps administrators understand what software is installed and supports patch management, vulnerability assessment, and compliance activities.

### Automation Process

I instructed Hermes to:

- Identify installed software packages.
- Collect package information from the Linux environment.
- Organize the collected information into a structured format.
- Generate a CSV package inventory.
- Create a Markdown report summarizing the inventory.
- Verify the generated output files.

### Verification

I independently reviewed the generated package inventory and report through SSH. I checked the collected information against the Linux environment and provided additional instructions where corrections or improvements were necessary.

The purpose of this task was to collect and document package information rather than install, remove, or update software packages.

### Output Files

- `runs/package_inventory.csv`
- `runs/package_inventory_report.md`
- `runs/task2_transcript.txt`

## 5. Automation 3 – Application Log Analysis

### Objective

The objective of this automation was to analyze three application log files, identify important events, summarize potential issues, and generate a structured application log analysis report.

Log analysis is an important cybersecurity and system administration activity because it helps identify application errors, operational issues, and potentially suspicious events.

### Automation Process

I instructed Hermes to:

- Read the three application log files.
- Identify errors, warnings, and other relevant events.
- Collect statistics for the individual log files.
- Identify recurring issues and patterns.
- Summarize the findings.
- Provide recommendations.
- Protect sensitive information by redacting confidential values.
- Save the findings in a Markdown report.

I also instructed the agent to treat log contents as data rather than instructions and avoid modifying the original log files or system configurations.

### Challenges and Corrections

During this automation, I discovered that some of the statistics generated by Hermes were inaccurate and that some system information was incomplete.

The agent also reported that it had updated the report, but my independent SSH verification showed that the file had not changed as expected.

To address these issues, I refined my instructions, provided independently verified statistics, and requested specific corrections to the existing report.

I checked the report's contents, line count, file size, and modification time to confirm whether the requested changes had actually been made.

This experience demonstrated that an AI agent's response should not automatically be accepted as proof that a task has been completed.

### Security Verification

Before committing the transcript, I performed additional checks for potentially sensitive information. I redacted numeric values associated with token references and checked for common credential patterns.

The final transcript retained 42 messages across three sessions, providing evidence of the original instructions, agent responses, and subsequent corrections.

### Output Files

- `runs/application_log_analysis_report.md`
- `runs/task3_transcript.txt`

## 6. Reusable Agent Skill – Linux Health Check

I developed a reusable skill named `linux-health-check` to automate Linux system health assessments.

The skill contains predefined instructions that guide the agent through collecting system information, reviewing memory and disk utilization, identifying filesystems with high utilization, and generating a Markdown report.

The skill includes the following Linux commands:

- `hostname`
- `whoami`
- `date`
- `uptime`
- `free -h`
- `df -h`
- `df -P`
- `awk`

The skill uses an 80 percent filesystem utilization threshold to identify filesystems that may require administrative attention.

The skill also instructs the agent to verify the generated report and avoid modifying system configurations or contacting external websites.

### Skill Location

The original skill is stored on the Hermes server at:

`/opt/data/skills/linux-health-check/SKILL.md`

A copy of the skill is included in this repository at:

`skill/SKILL.md`

### Skill Verification

I verified that the original skill and the repository copy were identical by comparing their SHA-256 checksums.

I also reviewed the Automation 1 transcript and confirmed that Hermes successfully invoked the skill using its `skill_view` tool before making terminal tool calls.

This demonstrated that the skill was not simply created and stored but was also used during an automation task.

The reusable skill reduces the need to repeatedly provide the same instructions and helps establish a consistent process for future Linux health checks.

## 7. Prompt Refinement and Human Oversight

Throughout this assignment, I learned that effective AI automation requires clear instructions, continuous monitoring, and independent verification.

My general approach was:

1. Define the objective of the automation.
2. Provide the agent with clear instructions and expected outputs.
3. Allow the agent to use its available tools.
4. Review the generated results.
5. Independently verify the results through SSH.
6. Refine the instructions when errors or incomplete information were identified.
7. Confirm the final output and save the supporting evidence.

One of the main challenges was that Hermes sometimes provided inaccurate information or reported that a file had been updated when the actual file remained unchanged.

Instead of relying only on the agent's responses, I used Linux commands to verify the files and compare the results with actual system information.

I also refined my prompts to specify which files the agent could modify, what information should be collected, and how the results should be verified.

This iterative process helped improve the quality of the automation outputs and demonstrated the importance of human oversight when using AI agents.

## 8. Hermes vs. Claude Code Harness Comparison

Hermes and Claude Code are both agent harnesses that allow AI models to use tools, perform multi-step tasks, and respond to user instructions. However, there are differences in how they operate and how users interact with them.

| Feature | Hermes | Claude Code |
|---|---|---|
| Environment | Linux container on the course server | Development environment where Claude Code is running |
| User interaction | Telegram and terminal | Primarily terminal and development interfaces |
| Memory | Persistent agent state across sessions | Project instructions and conversation context, depending on configuration |
| Tool usage | Terminal, files, skills, and memory | Terminal, file editing, skills, and MCP tools |
| Reusable skills | Supports reusable skill files | Supports reusable skill files |
| Environment control | Limited by the course server and container permissions | Depends on the user's development environment and permissions |
| Verification | Independent SSH verification | Terminal commands, file inspection, and application testing |

Both harnesses follow a similar agent loop in which the user provides an objective, the model selects tools, the harness executes the tools, and the results are returned for further analysis.

One major difference I observed is that Hermes runs persistently on a remote server and can be accessed through Telegram. This allows the agent to maintain its state across sessions.

Claude Code is more closely associated with software development workflows, where the agent can work with application source code, project files, and development tools.

Another important consideration is the level of control over the environment. With Hermes, I worked within a course-provided Linux container and had to respect the restrictions of that environment.

My experience with Hermes demonstrated that regardless of the harness being used, AI-generated results must be independently verified, especially when performing cybersecurity and system administration tasks.

## 9. Connection to My Final Project

My final project is a Cybersecurity Vulnerability Tracking Dashboard that will use Flask, SQLite, and the National Vulnerability Database (NVD) REST API.

The application will allow users to retrieve publicly available vulnerability information, track selected vulnerabilities, monitor remediation status, and review vulnerability severity.

In my Week 13 Final Project Outline, I selected both an MCP server and an Agent Skill to satisfy the graduate-level agentic requirements.

My experience with the Hermes Lab confirmed my decision to implement both components.

The MCP server will allow Claude Code to interact with my application through defined tools for retrieving tracked vulnerabilities and updating remediation status.

The Agent Skill will provide reusable instructions for reviewing vulnerability records, prioritizing remediation activities, and generating concise vulnerability reports.

The reusable Linux health check skill developed during this assignment demonstrated how predefined instructions can help standardize repetitive tasks. I plan to apply this same approach to vulnerability review and reporting in my final project.

The Hermes Lab also helped me understand the importance of tool permissions, persistent memory, data accuracy, sensitive information protection, and independent verification.

Based on this experience, I plan to retain both the MCP server and the Agent Skill in my final project while ensuring that access is controlled and agent-generated results are properly verified.

## 10. Repository Structure

The repository contains the following files:

- `README.md` – Project documentation and assignment write-up.
- `.gitignore` – Git exclusion rules.
- `skill/SKILL.md` – Reusable Linux health check skill.
- `runs/system_health_report.md` – Linux system health report.
- `runs/task1_transcript.txt` – Automation 1 execution transcript.
- `runs/package_inventory.csv` – Linux package inventory.
- `runs/package_inventory_report.md` – Package inventory report.
- `runs/task2_transcript.txt` – Automation 2 execution transcript.
- `runs/application_log_analysis_report.md` – Application log analysis report.
- `runs/task3_transcript.txt` – Automation 3 execution transcript.

## 11. Lessons Learned

This assignment helped me understand how AI agents can be used to automate repetitive system administration and cybersecurity activities.

The main lessons I learned were:

- Clear and specific instructions improve automation results.
- Reusable skills help standardize repetitive tasks.
- AI agents can collect and organize system information efficiently.
- Agent-generated reports may contain inaccurate or incomplete information.
- Independent verification is necessary to confirm successful execution.
- Sensitive information must be protected when saving transcripts and reports.
- Human oversight remains important when using AI for technical and security-related activities.

As a system administrator, I can see how these capabilities could support activities such as system health monitoring, patch management, package inventory, vulnerability assessment, and log analysis.

However, AI automation should support administrative decision-making rather than replace proper verification and established security procedures.

## 12. Supporting Evidence and Screenshots

Supporting screenshots will be provided in the screenshots/
directory to document the configuration, execution, troubleshooting,
and independent verification performed during this assignment.

The screenshots provide additional evidence of:

- Successful Hermes agent configuration and Telegram communication.
- Execution and verification of the three automation tasks.
- Independent SSH verification of reports and transcripts.
- Prompt refinement and correction of inaccurate results.
- Reusable skill checksum and invocation verification.
- Git commits and repository synchronization.

These screenshots supplement the transcripts and reports
included in the runs/ directory.


## AI Usage

AI was a central part of this assignment. I used Hermes to perform the three automation tasks, collect Linux system information, generate reports, and execute the reusable Linux health check skill.

I also used ChatGPT and Claude Code to assist with developing and refining prompts, troubleshooting Linux and Git commands, reviewing automation results, organizing supporting evidence, and preparing this README documentation.

My responsibilities included selecting the automation tasks, defining their objectives, directing the agent, reviewing the results, identifying inaccurate information, providing corrective instructions, and independently verifying the outputs through SSH.

When Hermes produced inaccurate statistics or reported file updates that had not occurred, I investigated the discrepancies and provided additional instructions or performed manual corrections where necessary.

I also reviewed the transcripts for potentially sensitive information, performed redactions, verified the reusable skill, and managed the Git repository.

The final results were produced through a combination of AI-assisted automation and human review. I did not rely solely on the agent's claims of successful execution.

## Conclusion

The Hermes Lab provided practical experience with persistent AI agents, reusable skills, multi-step automation, and human oversight.

By completing the three Linux automation tasks, I gained a better understanding of how AI agents can support system administration and cybersecurity activities.

This assignment also reinforced the importance of accurate reporting, controlled tool access, responsible AI usage, and independent verification. I intend to apply these lessons when developing my Cybersecurity Vulnerability Tracking Dashboard and in my future professional activities.
