---
name: client-revision-workflow
description: Manages client revision rounds professionally - time-coded feedback collection, round limits, version naming, change log, how to respond to vague or scope-creep notes, and a sign-off protocol. Use after delivering a draft to a client.
---

# Client Revision Workflow

Revisions go wrong when feedback is **unstructured, unlimited and unlogged**. Run a tight loop: one consolidated list -> one version -> one change log -> one sign-off. Protect scope while making the client feel heard.

## 1. Feedback Collection (one channel, one person)

- Send a review link (Frame.io / Vimeo Review / Google Drive) so comments are **time-coded**.
- Ask for **one consolidated list** from the decision-maker within 48 hours; others' notes go through them.
- Provide a template:

```
# | Timecode | What | Change to | Priority (must/should/nice)
1 | 0:03     | text "5 tips" is small  | make it 72px, move up | must
2 | 0:11     | music too loud under VO  | duck -4dB            | must
```

- Reject "make it pop / more energy" politely: ask "better? more energy? like what reference?". Offer 2 concrete options if you must interpret.

## 2. Round Structure

| Round | Scope | Turnaround | What counts |
| --- | --- | --- | --- |
| R1 | Core changes (hook, structure, captions, pacing, color, audio balance) | 24-48 h | Up to 10 time-coded notes |

- Contract: **2 rounds included** (R1 + R2). R2 = fixes to R1 + minor tweaks only.
- A "round" = one consolidated list within the feedback window. Feedback trickling in over days = new round.
- Round 3+ billed per hour or per round (state the rate in the brief).

## 3. Version Naming & File Management

```
Acme_Reel_v1_2026-12-31.mp4        # first draft
Acme_Reel_v2_R1_2027-01-02.mp4     # after round 1
Acme_Reel_v3_R2_2027-01-04.mp4     # after round 2
Acme_Reel_FINAL_2027-01-05.mp4     # approved
```
- One project folder per client: `/clients/Acme/2026-12_launch-reel/`, subfolders `01_footage`, `02_project`, `03_renders`, `04_review`, `05_final`, `06_licenses`.
- Never overwrite; keep every version until sign-off + 30 days.
- The review link always points at the latest version; old links stay accessible for reference.
- Add the version + date as a tiny text overlay at the first 6 frames of the draft only (not on final) so screen recordings never confuse versions.

## 4. Change Log (deliver with each revision)

```
v2 (R1) - 2027-01-02
[0:03] hook text 56->72px, moved to y 1080  (must)
[0:11] music ducked -4dB under VO from 0:11-0:24  (must)
[0:18] replaced clip with take 4  (should) - need the client's raw file? used clip 4
[0:26] caption color #F4EBDD -> #FFFFFF  (nice)
Not done: "make it more energetic" - interpreted as faster cuts at 0:08, 0:15; if you meant music, tell me.
```
- The change log is your protection: it shows every note addressed and flags what was interpreted/not done.

## 5. Handling Difficult Notes

| Note | Response |
| --- | --- |
| "Make it pop" | Ask for a reference + offer 2 options (faster cuts vs. stronger grade). |
| Scope creep ("also make a 60s cut") | "Happy to - that's a new deliverable; I can quote it at $X or swap it for X." |
| Contradicts the brief | "This changes the direction from [brief]; want to confirm before I redo 3 scenes?" |
| Round 3 after approval | "We're past the 2 included rounds - this round is $X/hr (est. 1.5h). Proceed?" |
| Client's team gives conflicting notes | Ask the decision-maker to consolidate; do not guess. |
| "Just fix everything quickly" | Send the time-coded list format and ask for the 5 must-haves. |

## 6. Escalation Protocol

1. Acknowledge the feedback within 24h (even if work starts later).
2. If a change is large (> 30 min work), flag it before doing it with a time estimate and whether it counts as a round.
3. If a round keeps reopening, stop and propose a scope call (15 min) to re-align.
4. Keep everything in writing (email/DM text), not calls only; summarize calls by message.

## 7. Sign-off Protocol

- After R2 or when the client says "looks good": send a short **sign-off message**:
```
Final check - Acme_Reel_v3_R2:
[link]
If approved, reply "APPROVED" and I'll send final files (1080x1920 MP4 + SRT + thumbnail) + invoice.
Any changes after approval are billed as a new round.
```
- Deliver finals: `Acme_Reel_FINAL_1080x1920.mp4`, `Acme_Reel_FINAL.srt`, thumbnail PNG, and a `delivery_notes.txt` (specs, loudness, sources/licences).
- Invoice + payment link; mark project done in the tracker; schedule a 30-day archive note.
- Ask for: a testimonial line + permission to use in portfolio.

## 8. Anti-Patterns

- Accepting feedback in 3 DMs + 2 voice notes + a phone call (nothing trackable).
- Unlimited revisions (kills margin).
- Rebuilding from scratch on R1 because direction was never confirmed.
- No change log -> "I thought I asked for that" arguments.
- Delivering via a link that expires in 24h (client can't find the final).
- Editing the "FINAL" file after sign-off without a new version name.
- Saying yes to every extra request then delivering late.
- Arguing with the client about taste; offer options instead.

## 9. QA Checklist

1. Review link with time-coded comments; one consolidated list from the decision-maker within 48h.
2. Each note has timecode + change + priority; vague notes clarified in writing.
3. Round budget tracked (R1/R2 included; R3+ quoted before work).
4. Version naming + folder structure followed; no overwrites.
5. Change log delivered with each revision (done/not done/interpreted).
6. Large changes flagged with estimate before doing them.
7. All agreements in writing.
8. Sign-off message sent with final specs + "changes after approval billed".
9. Final delivery pack: master MP4, SRT, thumbnail, delivery notes; invoice sent.
10. Tracker updated: rounds used, hours, payments, testimonial request sent.
