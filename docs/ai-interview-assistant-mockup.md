# AI Interview Assistant Mockup

## Overview
- **Concept**: A real-time co-pilot that supports engineering interviewers before, during, and after live sessions with AI-generated prompts, structured evaluation rubrics, and automated note-taking.
- **Format**: Browser-based web app with optional integration into existing video platforms (Google Meet, Zoom) via overlay or companion window.
- **Key Differentiator**: Context-aware assistance that adapts to interview stage, company rubric, and candidate responses, reducing interviewer cognitive load while improving consistency.

## Goals
- Give interviewers a guided experience: recommended questions, hints, timing cues, and evaluation criteria.
- Capture structured evidence with minimal typing via voice-to-text, semantic tagging, and AI summarization.
- Produce fair, data-driven evaluations that map to company-specific competencies.
- Integrate lightly with applicant tracking system (ATS) workflows for scheduling, notes, and calibration.

## Primary Users & Needs
- **Interviewers** (engineers): Need time management, question depth control, and effortless note capture without breaking flow.
- **Interview Coordinators / Recruiting Ops**: Need visibility into interview coverage, calibration quality, and follow-up tasks.
- **Hiring Managers**: Need consistent signals, quick post-interview summaries, and risk flags.
- **Candidates** (indirectly): Benefit from a structured, transparent process with fewer awkward pauses and bias mitigation.

## Experience Principles
- **Assistive, not autonomous**: AI suggests, interviewer stays in control.
- **Low friction toggle**: Keyboard shortcuts and voice commands to request help without leaving interview.
- **Bias-aware**: Prompts remind interviewers to focus on competencies, not gut feelings.
- **Privacy-first**: Explicit consent for recording; configurable data retention.

## End-to-End Flow
### 1. Pre-Interview Prep (T-24h to T-0)
- Import candidate resume + notes from ATS.
- AI produces interview brief: role summary, target competencies, recommended question set.
- Interviewer confirms or tailors outline; marks “must ask” questions.
- Optional rehearsal: AI simulates candidate answers for interviewer to practice follow-ups.

### 2. Live Interview Support (0-60 minutes)
1. **Lobby Reminder (min 0-2)**: Countdown timer, quick tips, candidate name pronunciation.
2. **Introduction Mode (min 2-5)**: Scripted intro cues, logistics checklist (recording consent, agenda).
3. **Core Question Blocks (min 5-45)**:
   - Dynamic timeline with three slot types: *Warm-up*, *Deep-dive*, *Extension*.
   - AI listens (transcription) and tags candidate responses against competencies (problem solving, coding quality, communication).
   - One-click follow-up suggestions generated contextually.
4. **Signal Collection (min 45-55)**:
   - Prompted rubric with Likert sliders, pre-filled evidence snippets.
   - Bias check reminders (“Avoid comparing to last candidate; cite evidence”).
5. **Wrap-Up (min 55-60)**: Closing script, next steps summary auto-generated.

### 3. Post-Interview Wrap (T+0 to T+24h)
- AI composes summary with strengths, concerns, recommendation, and notable quotes.
- Interviewer edits/approves, adds final recommendation (hire/lean hire/etc.).
- Auto-sync results back to ATS; flag inconsistencies vs. past interviewers for calibration.

## Screen Mockups (Textual)
### A. Pre-Interview Dashboard
```
+--------------------------------------------------------------------------------------+
| AI Interview Assistant                                                               |
|--------------------------------------------------------------------------------------|
| Candidate: Jane Doe (Senior Backend Engineer)           Interview Starts In: 00:12:34|
| Role Brief: Microservices, Go, System Design                                         |
|--------------------------------------------------------------------------------------|
| Prep Checklist        | Recommended Questions         | Rubric Focus                |
| [x] Review resume     | 1. Service scaling scenario    | □ Systems Architecture      |
| [ ] Confirm env       | 2. Debugging distributed job   | □ Execution                 |
| [ ] Calibrate rubric  | 3. Behavioural: handling debt  | □ Collaboration             |
|--------------------------------------------------------------------------------------|
| Quick Actions: [Simulate Answer] [Edit Flow] [Add Custom Question] [Review Policies] |
+--------------------------------------------------------------------------------------+
```

### B. Live Interview Workspace
```
+------------------------------------------------------------------------------------------------+
| Live with Jane Doe (Countdown 32:18)                     | AI Notes (auto-saved)              |
|------------------------------------------------------------------------------------------------|
| Question Block: Deep-Dive 1                               | Competency Tags                   |
| Prompt: "Design a rate limiter for API traffic"           |  - Systems Architecture ★★★★☆     |
| [Show follow-up options ▼]                                |  - Communication ★★★☆☆            |
|                                                          |  Snippet: "Proposes token bucket" |
| [Insert whiteboard / codepad]                             |                                   |
|------------------------------------------------------------------------------------------------|
| Voice-to-text transcript streaming here…                 | AI Suggestions                     |
| Interviewer shortcut hints:                              |  • Ask about failure modes         |
|  - Alt+Space: mark highlight                              |  • Probe on multi-region rollout   |
|  - Alt+F: flag concern                                    |  • Compare to previous candidate   |
|------------------------------------------------------------------------------------------------|
| Rubric Quick Entry: [Slider 1-5] [Add Evidence]           | Timer Milestones: 5m | 15m | 30m  |
+------------------------------------------------------------------------------------------------+
```

### C. Post-Interview Summary
```
+--------------------------------------------------------------------------------------+
| Summary Draft - Jane Doe (Pending Approval)                                         |
|--------------------------------------------------------------------------------------|
| Recommendation: Lean Hire (adjust?)                                                 |
|--------------------------------------------------------------------------------------|
| Evidence Highlights                                                                 |
| • Systems Architecture: Strong rationale for rate limiting; clear trade-offs        |
| • Execution: Needed nudges for failure handling; flagged for follow-up              |
| • Collaboration: Communicated trade-offs clearly, invited interviewer feedback      |
|--------------------------------------------------------------------------------------|
| AI-Generated Next Steps                                                             |
| • Send system design follow-up to Hiring Manager                                    |
| • Suggest pairing Jane with API platform team for final loop                        |
|--------------------------------------------------------------------------------------|
| Actions: [Approve & Sync ATS] [Edit Notes] [Share with Panel] [Request Second Opin.]|
+--------------------------------------------------------------------------------------+
```

## AI Capabilities
- **Context ingestion**: resumes, job description, previous interviews, rubric definitions.
- **Real-time transcription**: local client app or cloud service; on-device option for privacy.
- **Semantic tagging**: natural language understanding to map responses to rubric competencies.
- **Generative assistance**: follow-up questions, analogies, clarifications, closing scripts.
- **Summary synthesis**: structured evidence + metadata (timestamps, competency scores).
- **Bias guardrails**: detect subjective language (“seems like”) and prompt for evidence.

## Data, Integrations, Constraints
- Integrations: ATS (Greenhouse/Lever), calendar (Google/Outlook), video conferencing APIs.
- Storage: encrypted interview artifacts, role-specific rubrics.
- Controls: interviewer decides when to record; data retention aligned with policy.
- Audit trails: track which AI suggestions were used; log manual overrides.

## Technical Considerations
- Architecture: modular web app, real-time events via WebRTC or WebSockets, AI inference pipeline (first-party or API-based).
- Latency budget: <1.5s for live suggestions, <500ms for transcription updates.
- Edge cases: offline fallback (cached prompts), multiple interviewers joining mid-session, candidate objection to recording.
- Security: role-based access, least privilege for recruiters vs. engineers, PII handling.

## Success Metrics
- Interviewer satisfaction (CSAT) improvement.
- Reduction in average note-taking time post-interview.
- Increase in rubric completeness and evidence quality.
- Reduced calibration discrepancies between interviewers.

## Risks & Open Questions
- Legal/compliance implications of recording and AI assistance.
- Candidate perception—ensure transparency to avoid discomfort.
- Risk of interviewer over-reliance; need training + safeguards.
- How to adapt to different interview formats (pair programming, take-home reviews).

## Next Steps
- Validate concept with 3-5 engineering managers and interviewers.
- Prototype low-fidelity Figma screens using above layouts.
- Pilot with internal mock interviews; gather quantitative feedback.
- Iterate on privacy model and opt-in flows with legal/compliance team.

