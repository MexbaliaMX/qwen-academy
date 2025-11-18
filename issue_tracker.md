# Issue Tracker Guidelines for Qwen Academy

This document explains how to use the GitHub issue tracker for the Qwen Academy project to report bugs, request features, and contribute to curriculum improvement.

## Before Creating an Issue

### Search Existing Issues
Before creating a new issue, search the issue tracker to see if your concern has already been reported. Use relevant keywords from your topic to avoid duplicates.

### Check the FAQ
Many common questions and issues are already addressed in our [FAQ](faq.md). Please review it before creating an issue.

### Verify the Problem
- Confirm the issue still exists with the latest version of the curriculum
- Try to reproduce the issue following the exact steps provided in the workshop
- Check if the problem occurs in different environments or browsers

## Types of Issues

### Bug Reports
Report errors in workshop content, incorrect instructions, or broken code examples.

### Feature Requests
Suggest new workshops, enhancements to existing content, or new tools to include.

### Documentation Issues
Report missing, unclear, or incorrect documentation.

### Technical Problems
Issues with tools, setup instructions, or technical requirements.

## Creating Issues

### Required Information
When creating an issue, please include:

1. **Clear, descriptive title** that summarizes the issue
2. **Detailed description** of the problem
3. **Steps to reproduce** (for bugs)
4. **Expected behavior** vs. **actual behavior**
5. **Environment details** (OS, browser, software versions)
6. **Relevant screenshots or error messages** when applicable
7. **Workshop or track name** where the issue occurs

### Issue Templates
Use the appropriate issue template when available:
- Bug Report
- Feature Request
- Content Improvement
- Technical Issue

## Issue Labels

Issues are categorized using labels to help maintainers and contributors:

### Type Labels
- `bug`: Something isn't working
- `enhancement`: New feature or request
- `documentation`: Improvements or additions to documentation
- `question`: Further information is requested

### Track Labels
- `track:ai`: AI/ML workshops
- `track:cloud`: Cloud engineering workshops
- `track:iot`: IoT workshops
- `track:sap`: SAP workshops
- `track:leadership`: Leadership workshops
- `track:industry`: Industry lab workshops

### Priority Labels
- `low`: Minor issue, can be addressed later
- `medium`: Important issue that should be addressed
- `high`: Critical issue that needs immediate attention

## Good Issue Examples

### Good Bug Report
**Title:** Workshop 3 Exercise 2 contains incorrect Python syntax causing error

**Description:** 
In workshop-03-automated-remediation.md, Activity 2, the Python code example on line 45 has incorrect indentation that causes an IndentationError.

**Steps to Reproduce:**
1. Go to workshop-03-automated-remediation.md
2. Navigate to Activity 2, step 3
3. Try to run the provided code example
4. Observe IndentationError

**Expected Behavior:** Code should run without syntax errors
**Actual Behavior:** IndentationError occurs due to incorrect indentation
**Environment:** Python 3.9, any OS

### Good Enhancement Request
**Title:** Add workshop on MLOps practices for AI track

**Description:**
Consider adding a workshop that covers MLOps practices including model deployment, monitoring, and lifecycle management for the AI track.

**Rationale:**
This would complement the existing AI workshops by teaching practical deployment and operational skills.

## Issue Lifecycle

### New Issues
- Created by community members or core team
- Triage process assigns appropriate labels
- Assigned to maintainers for review

### Triage Process
- Issues are reviewed within 7 days
- Appropriate labels and priority assigned
- Duplicates are closed with reference to original
- Questions may be directed to community forum instead

### Resolution Process
- Active issues are worked on by maintainers and community contributors
- Progress updates are posted in the issue thread
- Issues may be broken into smaller sub-issues when appropriate
- Pull requests reference related issues

### Closing Issues
- Issues are closed when resolved
- Issues may be closed if inactive for 30 days
- Duplicate issues are closed with reference to original
- Issues that won't be addressed are closed with explanation

## Community Participation

### Commenting on Issues
- Add information that might help resolve the issue
- Share experiences that relate to the issue
- Keep comments constructive and on-topic
- Avoid posting "+1" comments; use reactions instead

### Contributing Solutions
- If you can solve an issue, comment to let others know
- Create a pull request referencing the issue number
- Follow contribution guidelines when submitting fixes
- Test your changes before submitting

## Reporting Guidelines

### Do
- Be specific and provide sufficient details
- Be respectful and constructive
- Follow the issue template when provided
- Search before creating new issues
- Update your issue if the situation changes

### Don't
- Create duplicate issues
- Use issues for support requests (use community forum instead)
- Include personal information unnecessarily
- Be rude or unprofessional in issue comments

## Issue Management

### Maintainer Responsibilities
- Review new issues in a timely manner
- Apply appropriate labels and assignees
- Engage with community contributors
- Keep issue descriptions and comments professional
- Close resolved issues with appropriate comments

### Status Tracking
- `triage`: New issue awaiting classification
- `backlog`: Valid issue awaiting work
- `in-progress`: Work currently in progress
- `blocked`: Blocked by external factors
- `review`: Awaiting review of proposed solution
- `done`: Issue has been resolved

## Getting Help

If you have questions about using the issue tracker:
1. Check the [contribution guidelines](contribution_guidelines.md)
2. Ask in the community forum
3. Contact the maintainers through the appropriate channel

Remember, the issue tracker is a tool to help improve the Qwen Academy curriculum for everyone. Please use it responsibly and constructively.