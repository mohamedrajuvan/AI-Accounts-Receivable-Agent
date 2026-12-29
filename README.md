# AI-Powered Accounts Receivable Reminder Agent

## Project Overview

Developed an AI-powered Accounts Receivable Reminder Agent using n8n to automate overdue invoice monitoring and personalised customer payment reminders.

The workflow integrates OpenAI, Google Sheets and Gmail to retrieve customer invoice information, identify overdue payments and send personalised payment reminder emails.

## Project Objectives

- Automate overdue invoice monitoring.
- Reduce manual payment follow-up activities.
- Generate personalised payment reminder emails.
- Improve the efficiency of accounts receivable management.

## Workflow Implementation

### 1. Schedule Trigger
Configured a Schedule Trigger in n8n to initiate the workflow automatically at predefined intervals.

### 2. AI Agent Configuration
Created an AI Agent and provided a customised prompt defining its responsibilities, including identifying overdue invoices and generating appropriate payment reminders.

### 3. OpenAI Integration
Integrated OpenAI as the Large Language Model (LLM), acting as the intelligence behind the AI Agent.

### 4. Google Sheets Integration
Connected Google Sheets to retrieve customer invoice records, outstanding balances, due dates and payment information.

### 5. Gmail Integration
Connected Gmail as an AI Agent tool to generate and send individual personalised payment reminder emails to the respective customers.

### 6. Reminder Rules
Configured the AI Agent to exclude fully paid invoices, invoices not yet due and invoices reminded within the previous seven days.

### 7. Testing and Execution
Executed the workflow successfully and verified the delivery of reminder emails through the email inbox using dummy customer data.

## Workflow Architecture

Schedule Trigger → AI Agent → Google Sheets + Gmail

OpenAI Chat Model provides intelligence to the AI Agent.

## Technologies Used

- n8n – Workflow Automation
- OpenAI – Large Language Model
- Google Sheets – Invoice Data Management
- Gmail – Automated Email Communication

## Project Outcome

Successfully developed and executed an AI-powered accounts receivable automation workflow, demonstrating how artificial intelligence and workflow automation can streamline routine accounting operations, reduce manual follow-ups and improve receivables management.

## Project Demonstration

Workflow screenshots and the exported n8n workflow JSON file are available in this repository.

## Disclaimer

This project was developed for educational and demonstration purposes using dummy customer and invoice information.

## Workflow Overview

The following screenshot illustrates the complete n8n workflow architecture.

![Workflow Overview](AI%20agent%20Workflow%20overview.png)

## Workflow Execution

The workflow was successfully executed and the reminder emails were verified.

![Workflow Execution](AI%20Agent%20Workflow%20execution.png)

