# Contribution Guidelines for Qwen Academy

Welcome to the Qwen Academy open-source community! This document outlines how you can contribute to the Qwen Academy project, including coding standards, content format requirements, and our collaborative development practices.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Code of Conduct](#code-of-conduct)
3. [How to Contribute](#how-to-contribute)
4. [Content Standards](#content-standards)
5. [Technical Standards](#technical-standards)
6. [Documentation Standards](#documentation-standards)
7. [Review Process](#review-process)
8. [Community Guidelines](#community-guidelines)

## Getting Started

### Prerequisites

Before contributing to Qwen Academy, you should:

- Have a basic understanding of the technologies covered in the track you wish to contribute to
- Read our [Ethics Guidelines](ethics_guidelines.md) to understand our responsible technology practices
- Set up your development environment according to our [setup guide](setup_guide.md)
- Join our [community forum](community_forum.md) to connect with other contributors

### Initial Setup

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/qwen-academy.git
   ```
3. Set up upstream remote:
   ```bash
   git remote add upstream https://github.com/MexbaliaMX/qwen-academy.git
   ```
4. Install required dependencies (if applicable)
5. Verify your setup by running tests

### Finding Issues to Work On

- Look for issues marked with `good-first-issue` if you're new to the project
- Check issues with `help-wanted` for areas where we need assistance
- Browse issues by track: `track:ai`, `track:cloud`, `track:iot`, etc.
- If you have an idea for improvement, open an issue first for discussion

## Code of Conduct

The Qwen Academy project adheres to the following ethical and professional standards:

### Responsible Technology Practices
- Only work with systems you own or that are explicitly designated for learning
- Respect privacy and data protection in all examples and exercises
- Follow security best practices in all implementations
- Document limitations and appropriate use cases for any technology demonstrated

### Professional Collaboration
- Be respectful and constructive in all interactions
- Provide feedback that is actionable and helpful
- Acknowledge and learn from mistakes
- Focus on the work rather than the person

### Inclusive Environment
- Use language that is welcoming and inclusive
- Respect diverse perspectives and experiences
- Be patient with newcomers to the technology or project
- Focus on impact rather than intent when addressing concerns

## How to Contribute

### Content Contributions

#### Curriculum Content
- Adding new workshops or exercises
- Improving existing content
- Updating outdated information
- Adding real-world examples and case studies

#### Documentation
- Improving setup and installation guides
- Adding best practices and tutorials
- Updating API documentation
- Creating translation resources

### Process for Contributions

1. **Identify or Create an Issue**
   - Search existing issues to avoid duplication
   - Create a new issue if needed, describing the problem or enhancement
   - Clearly state the track or area being addressed

2. **Fork and Branch**
   - Fork the repository if you haven't already
   - Create a feature branch from `development`:
     ```
     git checkout development
     git pull origin development
     git checkout -b feature/track-name/issue-description
     ```

3. **Make Changes**
   - Follow the coding and content standards outlined in this document
   - Write clear, descriptive commit messages
   - Test your changes thoroughly
   - Update documentation as needed

4. **Submit Pull Request**
   - Push your branch to your fork
   - Create a pull request to the `development` branch
   - Follow the PR template and provide necessary details
   - Link to the related issue

5. **Participate in Review**
   - Respond to feedback from reviewers
   - Make requested changes
   - Be patient during the review process

## Content Standards

### Curriculum Content Requirements

#### Learning Objectives
- Each workshop must have 2-4 specific, measurable learning objectives
- Objectives should align with the track's overall goals
- Use action verbs (define, implement, analyze, design)
- Include ethical considerations where relevant

#### Workshop Structure
```
# Workshop Title

## Learning Objectives
- Objective 1
- Objective 2
- Objective 3

## Prerequisites
- Skill/knowledge requirement 1
- Skill/knowledge requirement 2

## Content
- Theory and background information
- Step-by-step instructions
- Code examples and explanations
- Troubleshooting tips

## Assessment
- Knowledge check questions
- Practical exercises
- Self-reflection prompts

## Resources
- Additional reading
- Related workshops
- External tools and references
```

#### Code Examples
- All code examples must be tested and functional
- Include appropriate comments and documentation
- Follow language-specific style guides
- Provide context for code snippets
- Include error handling and edge cases where appropriate

### Ethical Standards for Content

#### Responsible Technology
- Include security best practices in all implementations
- Address privacy considerations when applicable
- Discuss potential negative applications and mitigation strategies
- Provide guidance on responsible use of technology

#### Legal Compliance
- Ensure all examples comply with applicable laws
- Include appropriate disclaimers for educational purposes
- Respect intellectual property rights
- Follow licensing requirements for external dependencies

## Technical Standards

### Commit Message Standards

Follow the conventional commit format:
```
<type>(<scope>): <subject>

<body>

<footer>
```

#### Types
- `feat`: New curriculum content or features
- `fix`: Corrections to existing content
- `docs`: Documentation updates
- `style`: Formatting, missing semi-colons, etc.
- `refactor`: Code changes that don't fix bugs or add features
- `test`: Adding or correcting tests
- `chore`: Other changes that don't modify content

#### Scopes
- `ai`: AI track content
- `cloud`: Cloud track content
- `iot`: IoT track content
- `industry`: Applied industry labs
- `sap`: SAP track content
- `scenarios`: Industry scenarios track
- `leadership`: Leadership track content
- `assessment`: Assessment framework
- `template`: Lab templates
- `tracking`: Progress tracking
- `onboarding`: Onboarding materials
- `certification`: Certification pathways

### File Naming Conventions
- Use kebab-case for file names: `workshop-title.md`
- Use descriptive names that indicate content purpose
- Include track prefixes where appropriate: `ai-workshop-01.md`
- Use sequential numbering for ordered content: `01-introduction.md`, `02-advanced-concepts.md`

### Code Standards

#### General
- Follow the style guide for the specific programming language
- Include appropriate error handling
- Add meaningful comments for complex logic
- Write tests for substantial code additions
- Optimize for readability and maintainability

#### Specific Language Standards
- Python: Follow PEP 8
- JavaScript: Follow StandardJS or a similar consistent style
- Java: Follow Oracle's Java Style Guide
- Markdown: Follow standard markdown with consistent formatting

### Testing Requirements

#### Content Testing
- Verify all code examples execute correctly
- Test any interactive elements or exercises
- Validate external links and references
- Confirm all learning objectives are met

#### Assessment Testing
- Ensure assessment rubrics are clear and unambiguous
- Verify that evaluation criteria are measurable
- Test that assessments align with learning objectives
- Validate scoring guidelines and thresholds

## Documentation Standards

### Writing Style
- Use clear, concise language appropriate for the target audience
- Avoid jargon and explain technical terms when first used
- Write in active voice when possible
- Use consistent terminology throughout

### Format Requirements
- Use Markdown for documentation files
- Follow consistent heading hierarchy (H1 for main title, H2 for sections, etc.)
- Include proper formatting for code blocks, lists, and tables
- Add alt text to images and describe visual content

### Accessibility
- Write alt text for all images
- Use sufficient color contrast
- Include descriptive link text
- Structure content with proper heading hierarchy
- Provide alternative formats when necessary

## Review Process

### Types of Reviews

#### Technical Review
- Validates technical accuracy
- Ensures code examples work correctly
- Checks for security and best practice compliance

#### Educational Review
- Verifies alignment with learning objectives
- Ensures appropriate difficulty level
- Confirms pedagogical effectiveness

#### Ethical Review
- Ensures compliance with ethical guidelines
- Reviews security implications
- Validates responsible technology practices

#### Accessibility Review
- Checks content accessibility
- Verifies inclusive design
- Ensures multiple learning modalities are accommodated

### Review Timeline
- Initial review: Within 3 business days
- Response to feedback: Within 1 week
- Final review after changes: Within 2 business days
- Production merge: Within 2 days of final approval

### Review Criteria
- Technical accuracy and functionality
- Alignment with learning objectives
- Ethical and security best practices
- Quality of documentation and explanations
- Accessibility and inclusive design
- Code quality and maintainability

## Community Guidelines

### Communication Standards

#### In Issues and Pull Requests
- Be specific and clear in your communication
- Provide context for your suggestions or problems
- Be respectful and professional in all interactions
- Focus on the technical issues rather than personal opinions

#### In Community Forums
- Search for existing discussions before posting
- Provide solutions as well as identifying problems
- Help others when you can
- Share knowledge and best practices

### Recognition and Attribution

#### Code Contributions
- Include appropriate attribution in code comments
- Follow copyright and licensing requirements
- Provide citations for external resources
- Respect intellectual property rights

#### Content Contributions
- Attribute external sources and references
- Follow fair use guidelines
- Respect content licensing
- Maintain academic integrity standards

### Continuous Improvement

#### Feedback Integration
- Welcome constructive feedback on your contributions
- Participate in ongoing discussions about improvements
- Share insights from your experience with the content
- Help identify areas for enhancement

#### Personal Development
- Continue learning about the technologies you're contributing to
- Stay updated on best practices and new developments
- Participate in community learning opportunities
- Share your growth and development with others

## Getting Help

### Support Resources
- [Community Forum](community_forum.md) for questions and discussions
- [Documentation](documentation.md) for project information
- [FAQ](faq.md) for common questions and answers
- [Issue Tracker](issue_tracker.md) for bug reports and feature requests

### Mentorship
- Experienced contributors are available for mentorship
- New contributors can request guidance on their first contribution
- Pair programming sessions are available upon request
- Regular community office hours are held weekly

## Recognition

### Contributor Recognition
- Contributors are acknowledged in release notes
- Significant contributions are highlighted in community communications
- Top contributors may be invited to join the core team
- Contributions support your professional development and portfolio

### Impact Measurement
- Contributions that improve learning outcomes are valued highly
- Content that helps many learners succeed is particularly appreciated
- Improvements to accessibility and inclusion are especially welcomed
- Ethical and security improvements are crucial contributions

Thank you for your interest in contributing to Qwen Academy! Your contributions help create an exceptional learning experience for engineers worldwide while maintaining our commitment to responsible and ethical technology practices.