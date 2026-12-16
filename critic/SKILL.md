---
name: critic
description: Get an independent counter-opinion on a position, design, doc or decision. Launches a separate subagent (Fable model) that argues the other side, rates each of its points, and says where it agrees. Use when the user types /critic <text or file path> or asks for a critic, devil's advocate, or counter-opinion.
---

# Critic

Run an independent critic subagent on the subject the user names.

## Steps

1. **Pin down the subject.** Use the argument as the subject: pass it to the critic word for
   word, and read any file paths it names. The argument can be plain text, a path, or both.
   With no argument, critique the current position in the conversation. Ask only if the
   argument is empty and the conversation has no clear position.
2. **Write the brief.** The subagent sees nothing of this conversation, so give it:
   - Background: the user's goal and the context, in a few plain sentences.
   - The material: file paths to read (preferred) or the position stated in full.
   - Do NOT give it our conclusion to confirm, and do not tell it which points we doubt.
     It must argue from the material itself.
3. **Launch the subagent** with the Agent tool: `subagent_type: general-purpose`,
   `model: fable`, and the brief plus these fixed instructions:
   - Argue the strongest opposing view: why the alternative is better, and for each point
     in the material, what the other side would answer.
   - Mark each point **strong**, **weak**, or **wrong**, and flag claims that are wrong or overstated.
   - Name the costs or risks the material leaves out.
   - Say where you agree, and in which niche the position holds.
   - Stay conceptual: a few bullets per section, no edge cases or deep detail.
   - Read only: do not edit or create files.
4. **Report back.** Relay its points concisely, grouped as in its report. Then add a short
   "my take" saying which points land and which do not, and why.
   Offer (do not apply) updates to the critiqued doc.
