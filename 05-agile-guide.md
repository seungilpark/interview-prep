# Agile Methodology & Project Management Guide

## Table of Contents
1. [Agile Philosophy](#agile-philosophy)
2. [Scrum Framework](#scrum)
3. [Kanban Methodology](#kanban)
4. [Team Roles & Responsibilities](#roles)
5. [Sprint Planning & Execution](#sprints)
6. [Common Ceremonies](#ceremonies)
7. [Metrics & Reporting](#metrics)
8. [Tools & Implementation](#tools)

---

## Agile Philosophy {#agile-philosophy}

### Core Values (Agile Manifesto)

1. **Individuals and interactions** over processes and tools
2. **Working software** over comprehensive documentation
3. **Customer collaboration** over contract negotiation
4. **Responding to change** over following a plan

### Key Principles

- Early and continuous delivery of valuable software
- Welcome changing requirements
- Frequent delivery (weeks to months)
- Business and developers work together daily
- Build projects around motivated individuals
- Face-to-face communication is most effective
- Working software is measure of progress
- Sustainable pace
- Technical excellence and good design
- Simplicity
- Self-organizing teams
- Regular reflection and improvement

### Agile vs Waterfall

| Aspect | Agile | Waterfall |
|--------|-------|-----------|
| Approach | Iterative | Sequential |
| Requirements | Evolving | Fixed upfront |
| Testing | Continuous | At end |
| Delivery | Frequent sprints | Single release |
| Flexibility | High | Low |
| Documentation | Minimal | Comprehensive |
| Customer involvement | Continuous | Initial & final |
| Risk | Early detection | Late detection |

---

## Scrum Framework {#scrum}

### Scrum Artifacts

**Product Backlog** - Prioritized list of features, enhancements, fixes:
```
Feature: User authentication
  Story: User login with email/password
  Story: Password reset functionality
  Story: OAuth integration
  
Feature: Dashboard
  Story: Display user stats
  Story: Real-time notifications
  Story: Export data to CSV
```

**Sprint Backlog** - Items selected for current sprint:
```
Sprint 5 (2 weeks)
Total Story Points: 34

[ ] Implement login form (8 points)
[ ] Add password reset (5 points)
[ ] Create dashboard UI (13 points)
[ ] Write API endpoints (8 points)
```

**Increment (Done Product)** - Working software at end of sprint:
- Code is written, tested, reviewed
- Integrated into main codebase
- Ready for production (or release)

### Sprint Cycle (2-week typical)

```
Day 1: Sprint Planning (2-4 hours)
  ↓
Days 2-9: Development (daily standup)
  ↓
Day 9: Sprint Review (1-2 hours)
  ↓
Day 9: Sprint Retrospective (1-2 hours)
  ↓
Day 10: Next Sprint Planning begins
```

### Definition of Done (DoD)

```
Code must:
□ Be written following style guide
□ Have unit tests (80%+ coverage)
□ Pass code review
□ Be merged to main branch
□ Pass integration tests
□ Have documentation
□ Be verified by QA
□ Be ready for production
```

### User Story Format

```
As a [user role]
I want to [action]
So that [benefit/value]

Acceptance Criteria:
1. Given [context], when [action], then [result]
2. Given [context], when [action], then [result]

Story Points: 5
Priority: High
```

**Example:**
```
As a student
I want to submit assignments online
So that I don't have to print documents

Acceptance Criteria:
1. Given I'm logged in, when I navigate to assignments, 
   then I see a file upload button
2. Given I select a file, when I click upload, 
   then the system shows success message
3. Given I submit, when the deadline passes, 
   then no more submissions are allowed

Story Points: 8
Priority: Must Have
```

---

## Kanban Methodology {#kanban}

### Kanban Board Structure

```
┌─────────────┬──────────┬─────────┬─────────────┐
│  Backlog    │   Todo   │  Doing  │   Done      │
├─────────────┼──────────┼─────────┼─────────────┤
│ Feature A   │          │         │             │
│ Feature B   │ Task 1   │ Task 2  │ Task 3      │
│ Bug C       │ Bug D    │ Task 4  │ Feature 1   │
│ Feature E   │          │ Bug E   │ Task 5      │
│             │ Task 6   │         │             │
└─────────────┴──────────┴─────────┴─────────────┘
```

### Work in Progress (WIP) Limits

Prevent bottlenecks by limiting items in progress:

```
Backlog (unlimited)
  ↓
Todo (WIP: 10)      - Maximum 10 items
  ↓
In Progress (WIP: 5) - Maximum 5 items
  ↓
Code Review (WIP: 3) - Maximum 3 items
  ↓
Done (unlimited)
```

### Pull System

- Team pulls work from backlog when ready
- Never pushed to work (team self-manages)
- Respect WIP limits
- When an item is done, pull the next

### Kanban Metrics

**Lead Time** - From request to completion
**Cycle Time** - From in-progress to done
**Throughput** - Items completed per period

```
Goal: Reduce lead time by improving process
Monitor: Cycle time trends, bottleneck identification
```

---

## Team Roles & Responsibilities {#roles}

### Product Owner (PO)

**Responsibilities:**
- Define and maintain product vision
- Create and prioritize product backlog
- Accept completed work
- Make business decisions
- Communicate with stakeholders

**Skills needed:**
- Business acumen
- Communication
- Decision-making
- Understanding of customer needs

### Scrum Master (SM)

**Responsibilities:**
- Facilitate ceremonies (standups, retros)
- Remove blockers/impediments
- Coach team on Scrum practices
- Protect team from distractions
- NOT a project manager

**Skills needed:**
- Servant leadership
- Conflict resolution
- Facilitation
- Technical understanding (helpful)

### Development Team

**Responsibilities:**
- Deliver working software
- Estimate story points
- Self-organize work
- Maintain code quality
- Continuous improvement

**Important:**
- No sub-teams
- Cross-functional
- 5-9 people ideal
- No titles (developers, testers, designers work together)

---

## Sprint Planning & Execution {#sprints}

### Sprint Planning Meeting

**Duration:** 2-4 hours for 2-week sprint

**Attendees:** PO, SM, Development team

**Agenda:**
```
1. PO presents top backlog items (0.5 hours)
2. Team discusses and asks clarifying questions (0.5 hours)
3. Team estimates using story points (1 hour)
4. Team selects items for sprint (1 hour)
5. Team breaks stories into tasks (0.5 hours)
6. Agree on sprint goal (0.5 hours)

Sprint Goal Example:
"Implement user authentication system and deploy to staging"
```

### Story Point Estimation (Planning Poker)

**Scale:** 1, 2, 3, 5, 8, 13, 21 (Fibonacci)

```
1 Point: Trivial task (change button color)
2 Points: Simple task (add new form field)
3 Points: Small feature (user profile page)
5 Points: Medium feature (authentication)
8 Points: Large feature (payment system)
13 Points: Very large (major feature)
21+ Points: Too big, break down further
```

**Process:**
```
1. PO explains story
2. Team asks questions
3. Everyone estimates privately
4. Reveal estimates simultaneously
5. If different, discuss why
6. Re-estimate until agreement
```

### Daily Standup

**Duration:** 15 minutes (time-boxed)

**When:** Start of day, same time/place

**Each person answers:**
1. What did I complete yesterday?
2. What will I complete today?
3. What blockers am I facing?

**Example:**
```
Developer 1: "Finished login form testing. Today I'll work on 
password reset. No blockers."

Developer 2: "Merged UI components. Today I'll implement the 
dashboard. Blocked: waiting for API spec."

QA: "Tested 5 stories. Today I'll test the new features. 
No blockers."
```

---

## Common Ceremonies {#ceremonies}

### Sprint Review (Demo)

**Duration:** 1-2 hours

**Attendees:** Team, PO, stakeholders

**Goal:** Demonstrate completed work, gather feedback

```
Agenda:
1. PO explains what was requested (10 min)
2. Team demos completed stories (20-40 min)
3. Stakeholders provide feedback (10-20 min)
4. Discuss what didn't get done & why (5-10 min)
5. Discuss priorities for next sprint (5-10 min)
```

**Important:** Demo only completed, tested work

### Sprint Retrospective

**Duration:** 1-2 hours

**Attendees:** Team, SM (optional: PO)

**Goal:** Reflect and improve processes

```
Format: Start-Stop-Continue
or: Went Well-Didn't Go Well-Actions

Start doing:
- Pair programming on complex tasks
- Automated testing for frontend

Stop doing:
- Long-running standups
- Merging without code review

Continue doing:
- Daily standups
- Clear communication with PO

Action Items:
□ Implement automated tests (assigned to X, deadline: next sprint)
□ Create pair programming guidelines (assigned to Y, deadline: 3 days)
```

---

## Metrics & Reporting {#metrics}

### Velocity

Stories completed per sprint (measured in story points):

```
Sprint 1: 20 points
Sprint 2: 23 points
Sprint 3: 25 points
Sprint 4: 22 points

Stable Velocity (~23-24 points) indicates predictability
```

### Burndown Chart

Shows progress during sprint:

```
Story Points
        |     Start: 35 points
     35 ├────o
        |   / \
     25 ├  /   o
        | /     \
     15 ├/       o─ Ideal burn
        |        /
      5 ├───────o
        |
      0 └─────────── Days (1-10)
```

**Healthy:** Line below ideal (ahead of schedule)
**Unhealthy:** Line above ideal (behind schedule)

### Burnup Chart

Shows completed work over time:

```
Story Points
    100 ├─────────────────o  Total Scope
     80 ├────────────o
     60 ├──────o
     40 ├──o
     20 ├o
      0 └────────────────────  Sprints (1-6)
```

### Common Metrics

| Metric | How to Calculate | Goal |
|--------|-----------------|------|
| Velocity | Sum of completed story points | Stable & predictable |
| Cycle Time | Time from start to done | Decreasing |
| Lead Time | Time from request to delivery | Decreasing |
| Defect Rate | Bugs found per sprint | Decreasing |
| On-time Delivery | % of stories done by sprint end | 90%+ |

---

## Tools & Implementation {#tools}

### Popular Agile Tools

**Jira** (Atlassian)
- Full Scrum & Kanban support
- Extensive customization
- Works with GitHub/GitLab
- $7/user/month

**Asana**
- Flexible project management
- Timeline, list, board views
- Good for distributed teams
- $10.99/user/month

**Azure DevOps** (Microsoft)
- Complete DevOps suite
- Good for enterprise
- Integrates with Azure
- $6/user/month

**Trello**
- Simple Kanban boards
- Good for small teams
- Limited reporting
- Free or $9.99/month

**Miro/Mural** (Whiteboarding)
- Remote planning & retros
- Collaborative diagrams
- Visualization tools
- $12+/user/month

### Implementation Roadmap

```
Month 1: Foundation
□ Train team on Agile principles
□ Choose process (Scrum/Kanban/Hybrid)
□ Set up tool
□ Define DoD
□ Create initial backlog

Month 2: Execution
□ Run first sprint/cycle
□ Hold ceremonies
□ Track metrics
□ Gather feedback

Month 3: Optimization
□ Improve estimation accuracy
□ Increase velocity
□ Optimize workflow
□ Celebrate wins
```

### Tips for Success

1. **Start simple** - Don't over-engineer processes
2. **Be consistent** - Keep same sprint length
3. **Protect the team** - Minimize interruptions
4. **Communicate clearly** - Over-communication is better
5. **Measure what matters** - Focus on leading indicators
6. **Embrace change** - Agile means flexibility
7. **Invest in tooling** - Right tools accelerate team
8. **Continuous improvement** - Retros are sacred
9. **Empower team** - Let them self-organize
10. **Customer focus** - Always ask: what's the value?

---

## Best Practices Checklist

- [ ] Define clear sprint goals
- [ ] Estimate realistically (not optimistically)
- [ ] Limit work in progress (WIP)
- [ ] Prioritize ruthlessly
- [ ] Break down large stories
- [ ] Definition of Done is clear
- [ ] Ceremonies are time-boxed
- [ ] Retrospectives drive action items
- [ ] Team has authority to commit
- [ ] PO is available for questions
- [ ] Metrics tracked regularly
- [ ] Blameless culture in incidents
- [ ] Technical debt addressed
- [ ] Team is empowered to say "no"
- [ ] Continuous delivery/deployment