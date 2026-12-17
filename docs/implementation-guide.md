# EduGuide – Implementation Guide

## 1. Platform

EduGuide is implemented as a cloud-based conversational agent using Botpress. The project uses Botpress agent configuration, AI response capabilities, a knowledge base, memory settings, safety instructions, and the Botpress Webchat interface.

This guide describes the configuration of the Botpress prototype. It does not represent a custom-coded web application.

## 2. Agent Purpose

EduGuide is an AI-powered educational assistant that helps students:
- Understand academic concepts.
- Prepare for examinations.
- Create study plans.
- Improve learning habits and time management.
- Find relevant educational learning support.

## 3. Agent Instructions

The agent role defines EduGuide as a patient, professional educational assistant. Its scope focuses on academic questions, concept explanations, examination preparation, study schedules, and learning recommendations.

Unrelated requests are redirected towards educational topics. The agent is instructed not to invent information and to communicate uncertainty when it cannot answer reliably.

## 4. Communication Configuration

The communication style is friendly, patient, professional, and encouraging. The agent uses simple English and explains difficult topics clearly. It is configured to disclose that it is an AI assistant.

## 5. Memory and Personalization

The memory configuration is intended to retain relevant details explicitly shared by a student, where supported by Botpress memory, such as:
- Academic level.
- Current subjects and learning topics.
- Difficult concepts.
- Learning goals and examination requirements.
- Preferred explanation style.
- Available study time and study preferences.

The agent is instructed to use available memories when relevant and not to invent missing personal details.

## 6. Knowledge Base

The knowledge configuration includes FAQs and selected educational web sources. The selected sources are intended to support reliable learning assistance:
- Khan Academy
- NCERT
- OpenStax
- W3Schools
- MDN Web Docs

The agent also has configured general educational guidance and fallback behavior for cases where relevant knowledge is unavailable.

## 7. Safety and Error Recovery

The agent is instructed to:
- Maintain an educational focus.
- Avoid facilitating cheating or plagiarism.
- Avoid harmful, illegal, or inappropriate assistance.
- Protect student privacy.
- Ask for clarification when a question is incomplete or unclear.
- State limitations rather than fabricate answers.
- Redirect unrelated conversations politely.

## 8. User Interface

Students interact with EduGuide through the Botpress Webchat interface. They can enter questions and requests in natural language.

## 9. Example Interaction Flow

1. Student opens the EduGuide chat.
2. Student asks a question or requests study assistance.
3. EduGuide interprets the request and responds using its configured instructions and available knowledge.
4. For a personalized study plan, EduGuide asks for relevant details such as the subject, duration, and learning goal.
5. EduGuide generates a structured response.

## 10. Limitations

- Responses may be inaccurate and should be checked against trusted academic materials.
- The quality of answers depends on the configured AI model and available knowledge sources.
- Memory availability and retrieval may vary depending on platform behavior and configuration.
- The prototype does not currently claim custom integrations with external student information systems or learning management systems.

## 11. Future Improvements

Potential improvements include expanding curated subject resources, adding more practice activities, evaluating answer quality with a larger test set, and gathering feedback from students.
