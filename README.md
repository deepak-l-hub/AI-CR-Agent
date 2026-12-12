# AI Change Request Intake and Validation Agent

A self-initiated project that helps with the first review of IT change requests. Humans make all decisions.

## Problem
Incomplete change requests cause rework and delay approvals.

## What it does
- Checks each request for completeness
- Classifies the change
- Recommends an approver
- Drafts an email
- Records the results for audit

## How it works
Google Form → Google Sheet → Make.com → Gemini API → Parse JSON → Update Sheet

## Tools
Google Forms, Google Sheets, Make.com (free plan), Gemini 3.1 Flash-Lite

## Testing
Tested with 20 synthetic scenarios. Most errors are fixed; a few minor issues remain.

## Limitations
Prototype using sample data only. Not used in production.

All names and email addresses in this repository are fictitious.

## Screenshot
<img width="1517" height="554" alt="results" src="https://github.com/user-attachments/assets/3c8f9c00-e91d-430f-ae7f-511f83f5795a" />


![Change request results in Google Sheets](results.png)
