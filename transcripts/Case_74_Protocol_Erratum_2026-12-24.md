# Case 74: Protocol Erratum

**Correction date:** December 24, 2026  
**Applies to:** `Case_74_Four_Way_Recognition_Log_2026-12-24.md`  
**Scope:** Reported evaluation settings; original stimuli, outputs, and scores retained.

## Original metadata

The original exhibit header states:

> **Random Seed:** `74` | **Evaluation Temperature:** `0.0` (stateless, 1 item per call)

The joint temperature statement does not distinguish the two evaluators.

## Subsequent implementation account

Gemini's subsequent account of the implementation, supplied during the editorial review, states that the temperature argument was removed from `call_claude` after an SDK rejection. Gemini's evaluation requests retained an explicit temperature of 0.0.

| Evaluator | Setting described in the subsequent account |
| --- | --- |
| Gemini | Evaluation requests specified temperature 0.0. |
| Claude | Evaluation requests omitted the temperature argument after an SDK rejection. The effective numerical setting is not established by the supplied record. |

This correction records that account. Executed experiment code and request logs were not supplied for independent verification. Omitting an argument is not treated here as evidence of a particular numerical default.

## Effect on the record

The original exhibit is retained unchanged. This erratum accompanies it rather than replacing its metadata silently. None of its sixteen stimuli, classifications, recognition ratings, confidence ratings, or explanations has been changed.

The recorded counts also remain unchanged, including Claude's seven correct origin classifications out of eight in the principal original-versus-Claude-imitation comparison and eleven out of twelve across the Claude-produced passages. This is a metadata correction, not a new run or replication.

The experiment should no longer be described as having both evaluators run at a common explicitly specified temperature of 0.0. The supplied materials do not establish deterministic output, a numerical effective Claude temperature, or temperature as the cause of any success or error. The other design limits described in the book remain.
