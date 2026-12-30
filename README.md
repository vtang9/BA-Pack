# Business Analyst Template Pack

Requirements, gap analysis, process flow, and needs-vs-wants workshop templates.

Replace the `[bracketed]` text with your project details. The worked example (an online returns portal) and all its numbers are invented to show the level of detail to aim for.

The original PDF is available at [`BA Template Pack.pdf`](BA%20Template%20Pack.pdf).

## 1. Requirements Document

### 1.1 Overview

| Field | Entry |
| --- | --- |
| Project | [Name] |
| Sponsor / Product Owner | [Names] |
| Business Analyst | [Name] |
| Status / Version | Draft v0.1 |
| Problem statement | [Who is affected, what happens today, what it costs] |
| Objective | [Measurable outcome and target date] |
| In scope | [List] |
| Out of scope | [List] |
| Assumptions, constraints, dependencies | [List] |

### 1.2 Benefits Hypothesis

> We believe that [capability] for [user group] will result in [business outcome]. We will know this is true when [metric] moves from [baseline] to [target] within [timeframe].

**Example:** We believe that self-service returns for online customers will reduce support workload. We will know this is true when return-related contacts fall from 400 to 150 per month within 3 months of launch.

### 1.3 Epic, Feature and Story Register

| ID | Level | Title | Parent | MoSCoW | Points | Status |
| --- | --- | --- | --- | --- | ---: | --- |
| EP-01 | Epic | Self-service returns | None | Must | | Draft |
| FT-01 | Feature | Start a return online | EP-01 | Must | | Draft |
| US-001 | Story | Request a return label | FT-01 | Must | 5 | Draft |

### 1.4 User Story Template

```text
US-[###]: [Short title]

As a [role], I want [action], so that [benefit].

Benefit hypothesis: [Metric this story should move]

Acceptance criteria

- AC1: Given [context], when [action], then [observable result].
- AC2: Given [error or edge case], when [action], then [result].

Notes: [Business rules, designs, dependencies]
```

### 1.5 Worked Example

**US-001: Request a return label**

As an online customer, I want to generate a return label from my order history, so that I can return an item without contacting support.

- AC1: Given a delivered order within 30 days, when I select an item and a reason, then a printable label is created and emailed to me.
- AC2: Given an order older than 30 days, when I view it, then the return option is disabled and the policy is shown.
- AC3: Given the carrier service is unavailable, when I request a label, then I see a retry message and no duplicate return is created.

### 1.6 Non-Functional Requirements

| ID | Category | Requirement | How verified |
| --- | --- | --- | --- |
| NFR-01 | Performance | Label is generated within 5 seconds for 95% of requests | Load test |
| NFR-02 | Accessibility | Screens meet WCAG 2.2 AA | Accessibility audit |
| NFR-03 | Security | Customers can see only their own orders | Security test |

### 1.7 Definition of Ready and Done

- **Ready:** Value is clear, acceptance criteria are testable, dependencies are known, and the team has sized the story.
- **Done:** All acceptance criteria pass, code is reviewed, documentation is updated, the Product Owner accepts, and the benefit metric is being tracked.

### 1.8 Using It in Your Tools

| Item | Azure DevOps (Agile process) | GitHub Projects | Confluence |
| --- | --- | --- | --- |
| Epic / Feature | Epic and Feature work items | Parent issues with sub-issues | Parent and child pages |
| Story | User Story | Issue added to the project | Row or child page |
| Acceptance criteria | Acceptance Criteria field | Task list or section in issue body | Section on the story page |
| Benefit hypothesis | Description or custom field | Issue body section | Page properties or table |
| Priority / size | Priority and Story Points | Custom project fields | Table columns |

The Scrum process in Azure DevOps uses **Product Backlog Item** instead of **User Story**. Keep one system as the source of truth for story status, and link to it from Confluence.

#### Azure DevOps CSV import

Save as `.csv`, then import from **Boards > Queries**:

```csv
Work Item Type,Title,Description,Acceptance Criteria,Priority,Story Points,Tags
User Story,Request a return label,"As an online customer, I want to generate a return label so that I can return items without contacting support.","Given a delivered order within 30 days, when I select an item and reason, then a label is created.",1,5,returns
```

#### GitHub issue form

Save as `.github/ISSUE_TEMPLATE/user-story.yml`:

```yaml
name: User Story
description: Story with benefit hypothesis and acceptance criteria
title: "[US] "
body:
  - type: textarea
    id: story
    attributes:
      label: User story
      placeholder: As a ..., I want ..., so that ...
    validations:
      required: true
  - type: textarea
    id: benefit
    attributes:
      label: Benefit hypothesis
      placeholder: We believe ... We will know when ...
  - type: textarea
    id: criteria
    attributes:
      label: Acceptance criteria
      value: |
        - [ ] Given ..., when ..., then ...
    validations:
      required: true
  - type: dropdown
    id: moscow
    attributes:
      label: MoSCoW
      options: [Must, Should, Could, Won't]
```

## 2. Gap Analysis

Describe today, describe the target, then record what stands between them. Base the current state on evidence such as data, observation and interviews.

| ID | Area | Current state | Future state | Gap | Impact | Effort | Action | Owner | Linked story |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G-01 | Process | Returns requested by email | Customer self-serves online | No online return flow | High | Medium | Build portal | [Name] | US-001 |
| G-02 | Data | Return reasons not recorded | Reasons captured and reported | No reason codes | Medium | Low | Define codes | [Name] | [ID] |
| G-03 | People | Agents handle each return | Agents handle exceptions only | New role and training needed | Medium | Low | Training plan | [Name] | [ID] |
| G-04 | Technology | No carrier integration | Labels generated automatically | Carrier API connection | High | High | Technical spike | [Name] | [ID] |

**Prioritizing:** Do high-impact, low-effort gaps first; plan high-impact, high-effort gaps; fill in with low-impact, low-effort ones; question low-impact, high-effort ones.

## 3. Flow Chart

The BA flow takes a request from intake to measured benefit. Copy it and rename the steps to match your own process.

```mermaid
flowchart LR
    A[Intake] --> B[Current State]
    B --> C[Pain Points]
    C --> D[Future State]
    D --> E[Gap Analysis]
    E --> F[Requirements]
    F --> G[Stories]
    G --> H[Delivery]
    H --> I[Measured Benefit]
```

## 4. Needs vs Wants Workshop

### 4.1 Setup

- **Goal:** An agreed, prioritized list of requirements with named owners for open questions.
- **Attendees:** Sponsor (decision maker), Product Owner, end users, operations or support, a technical lead, facilitator and scribe. Aim for 6 to 10 people.
- **Pre-work:** Send the problem statement and current-state flow. Ask each person for their top 3 pain points and top 3 requests.

### 4.2 Agenda (90 Minutes)

| Time | Activity | Output |
| --- | --- | --- |
| 0-10 | Objective, scope, ground rules, who decides | Shared aim |
| 10-25 | Walk through current state and pain points | Agreed problems |
| 25-45 | Silent idea writing, then group duplicates | Candidate list |
| 45-65 | Needs vs wants test | Classified list |
| 65-80 | MoSCoW and effort check | Priorities |
| 80-90 | Decisions, open questions, next steps | Action log |

### 4.3 Needs vs Wants Test

A need is required to meet the objective or an obligation. A want improves the experience, but the objective can be met without it. Ask:

1. What happens if we do not deliver this?
2. Is it required by law, policy or contract?
3. Which objective or metric does it move?
4. Is there an acceptable workaround?
5. How many users are affected, and how often?

A legal requirement or no workable alternative points to a need. No linked objective points to a want. When someone names a solution ("I want a button"), ask what problem it solves.

### 4.4 Capture Sheet

| Request | Raised by | Problem it solves | Need or Want | MoSCoW | Effort | Decision or open question |
| --- | --- | --- | --- | --- | --- | --- |
| Print return label | Customer support | Manual label emails | Need | Must | M | Agreed |
| Live parcel map | Marketing | Tracking visibility | Want | Could | L | Revisit after launch |
| [Request] | [Role] | [Problem] | | | | |

### 4.5 Ground Rules and Follow-up

- Limit Musts: if everything is a Must, rank them against each other.
- Park off-topic items in a visible list with an owner.
- The named decision maker settles ties.
- Within 2 working days, send decisions, open questions and owners, then turn agreed needs into stories in section 1.
