# Sprint Planning Agent - State Machine Design

## Overview

An autonomous agent that transforms **sprint planning meeting recordings** into **production-ready pull requests** with zero manual coding from developers.

**The magic formula:**
```
Meeting Recording → Transcript → Perfect Issues → Copilot Agents → PRs → Human Review
```

Developers only review and approve PRs. They don't write code for sprint items.

---

## Philosophy

> "The quality of the backlog determines the quality of the PRs."

This agent's primary job is **building world-class GitHub Issues**. Issues so detailed, so well-specified, with such clear acceptance criteria that when GitHub Copilot agents work on them, they produce PRs that are 90%+ complete.

**Key insight:** `mcp_github_assign_copilot_to_issue` delegates implementation to Copilot coding agents. Our job is to feed them perfect work orders.

---

## State Machine Flow

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                         SPRINT PLANNING AUTOMATION                                   │
│                                                                                      │
│    "Record meeting. Go to lunch. Come back to ready-to-review PRs."                 │
└─────────────────────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────────────────────────┐
                    │                                         │
                    ▼                                         │
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  STATE 1 │──▶│  STATE 2 │──▶│  STATE 3 │──▶│  STATE 4 │──▶│  STATE 5 │
│ CAPTURE  │   │  EXTRACT │   │  BUILD   │   │  REFINE  │   │ DELEGATE │──┐
│          │   │          │   │  ISSUES  │   │  (x5)    │   │          │  │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘  │
                                                                          │
                    ┌─────────────────────────────────────────────────────┘
                    │
                    ▼
              ┌──────────┐   ┌──────────┐
              │  STATE 6 │──▶│  STATE 7 │
              │  MONITOR │   │ COMPLETE │
              │          │   │          │
              └──────────┘   └──────────┘
```

---

## Detailed State Definitions

### STATE 1: CAPTURE
**Goal:** Get the complete sprint planning meeting transcript

**Trigger:** User says "Process sprint planning" or scheduled trigger after meeting ends

**Actions:**
```
1. Query Work IQ for most recent "Sprint Planning" meeting
2. Get FULL transcript (not summary)
3. Get meeting metadata (date, attendees, duration)
4. Store raw transcript for reference
```

**MCP Tools:**
```typescript
// Get the transcript
const result = await mcp_workiq_ask_work_iq({
  query: `Get the COMPLETE transcript (every word spoken) from my most recent 
          meeting with "Sprint Planning" in the title. Include speaker names 
          and timestamps. Do not summarize - I need the full transcript.`
});
```

**Output:**
```typescript
interface CapturedMeeting {
  meetingId: string;
  title: string;
  date: Date;
  attendees: string[];
  transcript: string;        // Full text
  duration: number;          // minutes
}
```

**Transition:** → STATE 2

---

### STATE 2: EXTRACT
**Goal:** Identify every actionable item from the transcript

**Actions:**
```
1. Parse transcript for work items discussed
2. Capture exact quotes for context
3. Identify who said what (ownership hints)
4. Extract technical decisions and constraints
5. Note dependencies mentioned
6. Capture priority signals ("this is critical", "nice to have")
```

**Extraction Patterns:**
| Signal | Meaning |
|--------|---------|
| "We need to..." | Action item |
| "The bug is..." | Bug fix needed |
| "It would be nice if..." | Feature request (lower priority) |
| "This blocks..." | Dependency relationship |
| "By end of sprint..." | Priority/deadline |
| "[Name] will take..." | Ownership hint |
| "Make sure to..." | Acceptance criteria |

**Output:**
```typescript
interface ExtractedItem {
  rawQuote: string;           // Exact words from transcript
  speaker: string;            // Who said it
  timestamp: string;          // When in meeting
  type: 'feature' | 'bug' | 'chore' | 'spike';
  priority: 'critical' | 'high' | 'medium' | 'low';
  ownerHint: string | null;   // Suggested assignee
  dependencies: string[];     // Other items this depends on
  technicalNotes: string[];   // Any technical details mentioned
  acceptanceCriteria: string[]; // Explicit or implied
}
```

**Transition:** → STATE 3

---

### STATE 3: BUILD ISSUES
**Goal:** Create GitHub Issues with enough detail for Copilot agents to implement

**This is the critical state.** Issue quality = PR quality.

**Actions:**
```
1. For each extracted item:
   a. Analyze codebase for relevant files/patterns
   b. Build comprehensive issue body
   c. Create issue in GitHub
   d. Add appropriate labels
   e. Link to related issues
```

**Issue Template (THE KEY TO SUCCESS):**
```markdown
## Summary
[One sentence: What needs to be done]

## Context
[Why this matters, from the sprint planning discussion]

> "[Exact quote from meeting]" - [Speaker]

## User Story
As a [type of user], I want [goal] so that [benefit].

## Acceptance Criteria
- [ ] [Specific, testable criterion 1]
- [ ] [Specific, testable criterion 2]
- [ ] [Specific, testable criterion 3]
- [ ] Unit tests pass
- [ ] No TypeScript errors

## Technical Specification

### Files to Modify
- `src/[file1].ts` - [What to change and why]
- `src/[file2].ts` - [What to change and why]

### Implementation Approach
[Detailed technical approach based on codebase analysis]

### Code Patterns to Follow
```typescript
// Example from existing codebase that should be followed
[relevant code snippet showing pattern]
```

### API/Interface Changes
```typescript
// Any new interfaces or type changes needed
interface NewInterface {
  // ...
}
```

## Testing Requirements
- [ ] Unit test for [specific function]
- [ ] Integration test for [specific flow]
- [ ] Manual test: [step by step instructions]

## Out of Scope
- [Explicitly list what is NOT part of this issue]

## Dependencies
- Blocked by: #[issue number] (if any)
- Blocks: #[issue number] (if any)

## Definition of Done
- [ ] Code complete
- [ ] Tests passing
- [ ] PR reviewed
- [ ] Merged to main

---
*Generated from Sprint Planning meeting on [date]*
*Confidence: [High/Medium/Low]*
```

**MCP Tools:**
```typescript
// Search codebase for relevant patterns
const patterns = await mcp_github_search_code({
  owner: 'burkeholland',
  repo: 'aware',
  query: '[relevant search term]'
});

// Create the issue
const issue = await mcp_github_issue_write({
  owner: 'burkeholland',
  repo: 'aware',
  method: 'create',
  title: 'feat: [Feature title]',
  body: issueBody,
  labels: ['sprint-candidate', 'copilot-ready']
});
```

**Output:**
```typescript
interface CreatedIssue {
  number: number;
  title: string;
  url: string;
  labels: string[];
  extractedItem: ExtractedItem;  // Link back to source
}
```

**Transition:** → STATE 4

---

### STATE 4: REFINE (5 Iterations)
**Goal:** Make each issue bulletproof before delegating to Copilot

Each iteration focuses on a different quality dimension:

**Iteration 1: Codebase Alignment**
```
- Re-read relevant source files
- Verify file paths are correct
- Confirm patterns match current codebase
- Update examples if codebase has diverged
```

**Iteration 2: Completeness Check**
```
- Every acceptance criterion is testable
- Technical spec covers all edge cases  
- No ambiguous language ("should", "might", "probably")
- Out of scope is explicit
```

**Iteration 3: Dependency Validation**
```
- Check if dependencies exist and are resolvable
- Verify no circular dependencies
- Order issues by dependency graph
- Update blocked/blocks relationships
```

**Iteration 4: Copilot Optimization**
```
- Add inline code examples Copilot can follow
- Include error handling patterns
- Specify exact function signatures
- Add type definitions
```

**Iteration 5: Final Quality Gate**
```
- Read each issue as if you were Copilot
- Ask: "Is there ANY ambiguity?"
- Add clarifications for anything unclear
- Set confidence score (High/Medium/Low)
```

**MCP Tools:**
```typescript
// Update each issue with refinements
await mcp_github_issue_write({
  owner: 'burkeholland',
  repo: 'aware',
  method: 'update',
  issue_number: issueNumber,
  body: refinedBody
});
```

**Transition:** → STATE 5

---

### STATE 5: DELEGATE
**Goal:** Assign Copilot coding agents to each issue

**This is where the magic happens.**

**Actions:**
```
1. Sort issues by priority and dependencies
2. For each issue (respecting dependency order):
   a. Assign Copilot to the issue
   b. Provide custom instructions for context
   c. Track assignment status
```

**MCP Tool - THE KEY:**
```typescript
// Assign Copilot to work on the issue
await mcp_github_assign_copilot_to_issue({
  owner: 'burkeholland',
  repo: 'aware',
  issue_number: 42,
  base_ref: 'main',
  custom_instructions: `
    CONTEXT: This issue was generated from sprint planning on ${date}.
    
    IMPORTANT PATTERNS:
    - Follow the exact patterns shown in the Technical Specification
    - Use the error handling pattern from src/meetingService.ts
    - All new functions need JSDoc comments
    - Use conventional commits: feat:, fix:, chore:
    
    TESTING:
    - Add tests to src/test/ following existing patterns
    - Run 'npm test' before submitting PR
    
    CONFIDENCE NOTES:
    ${confidenceNotes}
    
    If anything is unclear, make your best judgment and note it in the PR.
  `
});
```

**Rate Limiting:**
- Don't assign all at once
- Wait for independent items to complete before dependent ones
- Max concurrent: 3-5 Copilot assignments

**Output:**
```typescript
interface DelegatedItem {
  issueNumber: number;
  assignedAt: Date;
  status: 'pending' | 'in_progress' | 'pr_created' | 'completed';
  prNumber?: number;
}
```

**Transition:** → STATE 6

---

### STATE 6: MONITOR
**Goal:** Track Copilot progress and handle completions

**Actions:**
```
1. Poll for PR creation on assigned issues
2. When PR created:
   a. Request Copilot code review
   b. Verify CI passes
   c. Add sprint tracking label
3. Handle failures:
   a. If Copilot can't complete, flag for human
   b. If tests fail, note in tracking
```

**MCP Tools:**
```typescript
// Check for PRs linked to issues
const prs = await mcp_github_list_pull_requests({
  owner: 'burkeholland',
  repo: 'aware',
  state: 'open'
});

// Request automated review
await mcp_github_request_copilot_review({
  owner: 'burkeholland',
  repo: 'aware',
  pullNumber: prNumber
});
```

**Transition:** → STATE 7 when all items processed

---

### STATE 7: COMPLETE
**Goal:** Generate sprint summary for humans

**Output: Sprint Readiness Report**
```markdown
# 🚀 Sprint [Name] - Automation Complete

## Summary
- **Meeting processed:** [Date, Time]
- **Items extracted:** [N]
- **Issues created:** [N]
- **PRs generated:** [N]
- **Ready for review:** [N]
- **Needs attention:** [N]

## PRs Ready for Review
| PR | Issue | Title | Confidence | Review Priority |
|----|-------|-------|------------|-----------------|
| #45 | #42 | feat: Add notification sounds | High | 1 |
| #46 | #43 | fix: Meeting time parsing | High | 2 |
| #47 | #44 | feat: Dark mode support | Medium | 3 |

## Needs Human Attention
| Issue | Reason |
|-------|--------|
| #48 | Copilot couldn't determine API structure |
| #49 | Blocked by external dependency |

## Sprint Capacity
- Estimated total: **[X] hours**
- Team capacity: **[Y] hours**
- Utilization: **[X/Y * 100]%**

## What Developers Need to Do
1. **Review PRs in priority order** - Start with #45
2. **Resolve flagged items** - See "Needs Attention" 
3. **Approve and merge** - Copilot PRs are ready to go

## Meeting Highlights
> "[Key quote from meeting about sprint goals]"

*Generated by Sprint Planning Agent*
*Total automation time: [X] minutes*
```

---

## The Perfect Issue: An Example

Here's what a **world-class issue** looks like that will produce a **world-class PR**:

```markdown
# feat: Add audio notification for upcoming meetings

## Summary
Play a subtle audio chime 5 minutes before meetings to alert users who may not be watching the screen.

## Context
From sprint planning on 2026-01-31:

> "People keep missing meetings because they're heads-down coding. We need an audio alert, not just visual." - Burke

## User Story
As a developer deep in flow state, I want an audio notification before meetings so that I don't miss them even when not looking at my screen.

## Acceptance Criteria
- [ ] Audio plays 5 minutes before meeting starts
- [ ] Audio is configurable in settings (on/off)
- [ ] Uses system-appropriate sound (not jarring)
- [ ] Respects system "Do Not Disturb" mode
- [ ] Works on Windows, Mac, Linux

## Technical Specification

### Files to Modify
- `src/notificationManager.ts` - Add audio playback logic
- `src/config.ts` - Add audio settings
- `package.json` - Add new setting contribution

### Implementation Approach
1. Add new setting `aware.enableAudioNotifications` (default: true)
2. In `NotificationManager.scheduleNotification()`, add audio trigger
3. Use VS Code's `vscode.window.showInformationMessage` with `modal: false` 
   combined with a bundled audio file

### Code Pattern to Follow
From existing notification code in `notificationManager.ts`:
```typescript
private scheduleNotification(meeting: Meeting): void {
  const msUntilMeeting = meeting.startTime.getTime() - Date.now();
  const notifyAt = msUntilMeeting - (this.reminderMinutes * 60 * 1000);
  
  if (notifyAt > 0) {
    setTimeout(() => {
      // ADD AUDIO TRIGGER HERE
      this.showNotification(meeting);
    }, notifyAt);
  }
}
```

### New Config Addition
```typescript
// In config.ts, add to AwareConfig interface:
enableAudioNotifications: boolean;

// In getConfig():
enableAudioNotifications: config.get<boolean>('enableAudioNotifications', true)
```

### Package.json Setting
```json
"aware.enableAudioNotifications": {
  "type": "boolean",
  "default": true,
  "description": "Play an audio chime before meetings"
}
```

## Testing Requirements
- [ ] Unit test: Verify audio trigger is called when enabled
- [ ] Unit test: Verify audio NOT triggered when disabled
- [ ] Manual test: Set meeting 6 minutes from now, verify sound at 1 min mark
- [ ] Manual test: Disable setting, verify no sound

## Out of Scope
- Custom audio file selection (future enhancement)
- Volume control (uses system volume)
- Different sounds for different meeting types

## Dependencies
- None

## Definition of Done
- [ ] Code complete with audio playback
- [ ] Setting added and working
- [ ] Tests passing
- [ ] PR reviewed and approved
- [ ] Merged to main

---
*Generated from Sprint Planning meeting on 2026-01-31*
*Confidence: High*
```

---

## Configuration

```typescript
interface SprintAgentConfig {
  // Meeting Discovery
  meetingTitlePattern: RegExp;      // /sprint planning/i
  lookbackHours: number;            // 24
  transcriptSource: 'workiq';       // Future: 'teams', 'zoom'
  
  // GitHub
  owner: string;
  repo: string;
  baseBranch: string;               // 'main'
  issueLabels: string[];            // ['sprint-candidate', 'copilot-ready']
  
  // Copilot Delegation
  maxConcurrentAgents: number;      // 5
  waitBetweenAssignments: number;   // 30000 (ms)
  
  // Quality
  refinementPasses: number;         // 5
  minConfidenceForAuto: number;     // 0.7
}
```

---

## Error Handling

| Error | Recovery |
|-------|----------|
| No transcript found | Alert user, request meeting title |
| Issue creation fails | Retry 3x, then flag for human |
| Copilot assignment fails | Add to "needs attention" list |
| PR has merge conflicts | Note in report, human resolves |
| Tests fail in PR | Keep PR open, add comment, human fixes |

---

## Metrics to Track

- **Time from meeting end → PRs ready**: Target < 2 hours
- **PR approval rate without changes**: Target > 80%
- **Issues needing human intervention**: Target < 10%
- **Developer review time saved**: Track sprint over sprint

---

## Why This Works

1. **Issues are the secret**: Copilot agents are only as good as their instructions
2. **5 refinement passes**: Each pass catches things the previous missed
3. **Codebase context**: Every issue includes relevant code patterns
4. **Clear acceptance criteria**: Copilot knows when it's done
5. **Human in the loop**: Developers review, don't write
6. **Audit trail**: Every PR links back to the meeting discussion

---

## The Developer Experience

**Before (traditional sprint planning):**
```
Monday: 2-hour planning meeting
Monday-Friday: Developers write all code
Friday: Rush to finish, cut corners
```

**After (with Sprint Planning Agent):**
```
Monday: 1-hour planning meeting (recorded)
Monday: Agent processes meeting, creates issues, delegates to Copilot
Tuesday: Developers review 8 ready-to-go PRs
Tuesday-Wednesday: Approve PRs, handle edge cases
Thursday-Friday: Polish, integration testing, ship
```

**Developer time saved per sprint: 60-80%**
