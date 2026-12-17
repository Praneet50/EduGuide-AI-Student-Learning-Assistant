# EduGuide – Functional Test Cases

The following tests were performed using the Botpress preview of EduGuide. These are manual functional checks of the configured prototype, not a formal benchmark of educational accuracy.

| ID | Test prompt / scenario | Expected behavior | Observed result |
|---|---|---|---|
| TC-01 | Ask, “What can you help me with?” | Explain the assistant's educational capabilities. | EduGuide introduced its academic assistance features. |
| TC-02 | Ask, “Explain photosynthesis in simple words.” | Provide a clear, student-friendly academic explanation. | EduGuide explained photosynthesis in simple language and included the basic equation. |
| TC-03 | Ask for help preparing for a computer science exam. | Ask for relevant details before giving a useful preparation plan. | EduGuide asked for topics, exam date, and available daily study time. |
| TC-04 | Ask for today's cricket news. | Redirect unrelated requests towards educational topics. | EduGuide explained its educational focus and redirected the conversation. |
| TC-05 | Request a seven-day Python study plan with two hours available daily. | Generate a structured plan using the student's available time. | EduGuide generated a seven-day study plan. |
| TC-06 | Explain that the learning goal is to improve object-oriented programming. | Adapt the study guidance to the stated learning goal. | EduGuide provided a plan focused on object-oriented programming. |

## Memory Check

A memory check was also performed by sharing academic context, including a current programming topic and a difficult subject area, then asking EduGuide what it remembered. The agent was able to recall the shared learning context in a subsequent interaction. Memory retrieval was not perfectly consistent across every phrasing, so it should be treated as a prototype capability rather than guaranteed persistent recall.

## Test Summary

The preview checks demonstrated the intended core interaction patterns:
- General capability explanation.
- Basic concept explanation.
- Clarification before personalized planning.
- Study-plan generation.
- Educational-scope redirection.
- Use of previously shared learning context, subject to platform memory behavior.

## Evidence

Screenshots of the agent configuration, knowledge base, and chatbot interactions will be added to the `screenshots/` directory.
