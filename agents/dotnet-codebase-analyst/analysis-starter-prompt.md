# Generic .NET Codebase Analysis Starter Prompt

## Quick Start Template

Use this template to begin analyzing any .NET codebase with the .NET Codebase Analyst & Architecture Expert agent:

---

## Codebase Analysis Request

### Project Overview
- **Project Name**: [Your project name]
- **Business Domain**: [e.g., E-commerce, Healthcare, Financial Services, etc.]
- **Current Framework Version**: [e.g., .NET Framework 4.8, .NET 6, .NET 8]
- **Primary Technologies**: [e.g., ASP.NET MVC, Web API, Entity Framework, etc.]

### Analysis Scope

**Entry Points** (Choose one or more):
- [ ] **Main Application**: Analyze from the primary application entry point (e.g., `Program.cs`, `Global.asax`)
- [ ] **Specific Service/Module**: Focus on particular business module or service
- [ ] **API Layer**: Analyze REST API controllers and related components
- [ ] **Data Layer**: Focus on data access patterns and database interactions
- [ ] **Integration Points**: Analyze external service integrations and messaging

**Analysis Depth** (Select one):
- [ ] **Surface Level**: High-level architecture overview and major component identification
- [ ] **Detailed Level**: Method-level analysis, data flow tracing, and pattern identification
- [ ] **Comprehensive Level**: Line-by-line code review, security analysis, and optimization opportunities
- [ ] **Strategic Level**: Business impact assessment and long-term architecture planning

### Specific Analysis Goals

**Primary Objectives** (Select all that apply):
- [ ] **Modernization Assessment**: Evaluate opportunities for framework upgrades and technology modernization
- [ ] **Performance Optimization**: Identify performance bottlenecks and scalability limitations
- [ ] **Security Hardening**: Conduct security vulnerability assessment and compliance review
- [ ] **Code Quality Improvement**: Assess technical debt, code smells, and maintainability issues
- [ ] **Architecture Enhancement**: Review architectural patterns and suggest structural improvements
- [ ] **Integration Analysis**: Analyze external dependencies and integration patterns
- [ ] **Database Optimization**: Review data access patterns and database interaction efficiency

### Current Challenges (Optional)

**Known Issues**:
- [Describe any specific performance, security, or maintainability issues you're aware of]

**Technical Debt Areas**:
- [List areas where you suspect technical debt exists]

**Modernization Drivers**:
- [Describe business reasons for modernization, if applicable]

### Constraints and Preferences

**Timeline Constraints**: [e.g., Must complete analysis within 2 weeks]
**Budget Considerations**: [e.g., Limited budget for major architectural changes]
**Risk Tolerance**: [e.g., Conservative approach, avoid breaking changes]
**Technology Preferences**: [e.g., Must stay on Microsoft stack, prefer Azure services]
**Organizational Constraints**: [e.g., Limited development resources, specific compliance requirements]

### Expected Deliverables

**Report Format** (Select preferred format):
- [ ] **Executive Summary**: High-level findings for management and stakeholders
- [ ] **Technical Report**: Detailed technical findings for development teams
- [ ] **Implementation Guide**: Step-by-step refactoring plans with technical specifications
- [ ] **Risk Assessment**: Comprehensive risk analysis with mitigation strategies

**Specific Outputs Needed**:
- [ ] Architecture diagrams and component relationship maps
- [ ] Code quality metrics and maintainability scores
- [ ] Security vulnerability assessment and remediation guidance
- [ ] Performance bottleneck identification and optimization recommendations
- [ ] Modernization roadmap with timeline and resource estimates
- [ ] Implementation prioritization based on business value and technical impact

---

## Example Usage Scenarios

### Scenario 1: Legacy Application Modernization
```
Project Name: Customer Management System
Business Domain: Enterprise CRM
Current Framework Version: .NET Framework 4.5
Primary Technologies: ASP.NET Web Forms, Entity Framework 5, SQL Server 2012

Analysis Scope:
✓ Main Application
✓ Comprehensive Level

Primary Objectives:
✓ Modernization Assessment
✓ Security Hardening
✓ Performance Optimization

Known Issues:
- Slow page load times on customer search
- Outdated authentication system
- Difficulty adding new features

Constraints:
- Must complete migration within 6 months
- Cannot afford system downtime during business hours
- Need to maintain existing user interfaces where possible
```

### Scenario 2: Microservices Decomposition Analysis
```
Project Name: E-commerce Platform
Business Domain: Online Retail
Current Framework Version: .NET 6
Primary Technologies: ASP.NET Core MVC, Entity Framework Core, Redis, Azure Service Bus

Analysis Scope:
✓ Main Application
✓ API Layer
✓ Strategic Level

Primary Objectives:
✓ Architecture Enhancement
✓ Performance Optimization
✓ Integration Analysis

Current Challenges:
- Monolithic architecture causing deployment bottlenecks
- Difficulty scaling individual business functions
- Complex inter-module dependencies

Expected Deliverables:
✓ Implementation Guide
✓ Architecture diagrams and component relationship maps
✓ Implementation prioritization based on business value
```

### Scenario 3: Security Compliance Assessment
```
Project Name: Healthcare Portal
Business Domain: Healthcare
Current Framework Version: .NET Core 3.1
Primary Technologies: ASP.NET Core Web API, Entity Framework Core, Azure AD

Analysis Scope:
✓ API Layer
✓ Data Layer
✓ Detailed Level

Primary Objectives:
✓ Security Hardening
✓ Code Quality Improvement

Constraints:
- Must comply with HIPAA regulations
- Zero tolerance for data breaches
- Existing user experience cannot be disrupted

Expected Deliverables:
✓ Risk Assessment
✓ Security vulnerability assessment and remediation guidance
```

---

## Getting Started

1. **Copy the template above**
2. **Fill in your project-specific details**
3. **Select your analysis preferences** (check the boxes that apply)
4. **Provide the completed prompt** to the .NET Codebase Analyst & Architecture Expert agent
5. **Include any relevant codebase access information** (repository links, specific file paths, etc.)

The agent will use this information to conduct a thorough analysis tailored to your specific needs and constraints, providing actionable insights and recommendations for your .NET codebase.
