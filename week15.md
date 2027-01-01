
---
title: "Week 15 — AI Automations II"
description: "Build multi-step AI workflows using prompt chaining, Google Workspace, Gemini, APIs, and JSON concepts."
---

# Week 15 — AI Automations II

## 1. Learning Objectives

By the end of this week, students will be able to:

- Explain what a multi-step AI workflow is.
- Understand prompt chaining and how it works.
- Divide a complex task into smaller AI-assisted steps.
- Understand how Google Forms, Sheets, and Docs can work together.
- Explore Gemini features in Google Workspace.
- Use AI to summarize and organize collected information.
- Understand the basic purpose of APIs.
- Explain the role of JSON in exchanging information between applications.
- Design a simple end-to-end automation workflow.
- Test an automation workflow and identify possible errors.
- Understand privacy and responsible automation practices.

## 2. What Is a Multi-Step AI Workflow?

A multi-step AI workflow is a sequence of connected tasks in which the output of one step becomes the input for the next step.

Instead of asking AI to complete a large task in one instruction, we divide the task into smaller stages.

### Simple Example

Suppose a teacher wants to collect student feedback and prepare a summary.

The process could be:

1. Collect feedback using Google Forms.
2. Store responses in Google Sheets.
3. Summarize the responses using Gemini.
4. Prepare a report using Google Docs.
5. Draft an email containing the summary.

Each step contributes to the final result.

### Traditional Manual Process vs AI-Assisted Workflow

| Manual Process | AI-Assisted Workflow |
|---|---|
| Read every response individually | Organize and summarize responses |
| Manually identify common topics | Ask AI to identify common themes |
| Write a report from scratch | Generate a report draft |
| Write an email manually | Generate an email draft |
| Reformat information repeatedly | Reuse a consistent output structure |

**Important:** AI-assisted workflows still need human review, especially before sending messages or sharing reports.

## 3. Understanding Prompt Chaining

Prompt chaining means connecting multiple prompts so that the result from one prompt is used in another.

Each prompt has a specific responsibility.

### Example: From Raw Notes to Email

**Step 1: Organize Information**

```text
Act as an information organizer.

Organize the following raw notes into
clear categories.

Categories:
- Main points
- Important details
- Questions
- Suggested actions

Do not add information.

Notes:
[PASTE NOTES]
```

**Step 2: Summarize Information**

```text
Act as a summarization assistant.

Using the organized information below,
create a concise summary.

Requirements:
- Include the main points.
- Identify important findings.
- Keep the language simple.
- Do not invent information.

Organized information:
[PASTE OUTPUT FROM STEP 1]
```

**Step 3: Create an Email Draft**

```text
Act as a professional email assistant.

Using the summary below, prepare
a polite email draft.

Requirements:
- Add an appropriate subject.
- Use a professional tone.
- Include the important information.
- Do not invent dates or commitments.
- Do not send the email.

Summary:
[PASTE OUTPUT FROM STEP 2]
```

### Prompt Chaining Diagram

```text
Raw Information
      |
      v
Prompt 1: Organize
      |
      v
Organized Information
      |
      v
Prompt 2: Summarize
      |
      v
Summary
      |
      v
Prompt 3: Draft Email
      |
      v
Final Email Draft
      |
      v
Human Review
```

## 4. Why Use Prompt Chaining?

Prompt chaining is useful when a task requires several different operations.

### Benefits

- Breaks complex tasks into manageable steps.
- Makes instructions easier to understand.
- Allows individual steps to be tested.
- Improves consistency.
- Makes errors easier to identify.
- Allows students to reuse individual prompts.

### Example Applications

| Workflow | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Study preparation | Organize notes | Summarize | Create quiz |
| Customer feedback | Categorize responses | Identify themes | Prepare report |
| Content creation | Research supplied material | Create outline | Draft article |
| Meeting documentation | Organize notes | Extract actions | Draft follow-up email |
| Student feedback | Organize responses | Summarize findings | Prepare teacher report |

## 5. Creating a Reusable Multi-Step Prompt Workflow

A good workflow should have clear inputs, outputs, and instructions for each step.

### Example: Study Material Workflow

**Step 1 — Extract Important Information**

```text
Extract the important information
from the supplied study material.

Include:
- Key concepts
- Definitions
- Important examples

Material:
[STUDY MATERIAL]
```

**Step 2 — Generate a Summary**

```text
Create a concise summary using
the extracted information.

Use:
- Clear headings
- Short explanations
- Bullet points

Information:
[STEP 1 OUTPUT]
```

**Step 3 — Create a Quiz**

```text
Create five multiple-choice questions
based on the following summary.

Include:
- Four options per question.
- One correct answer.
- An answer key at the end.

Summary:
[STEP 2 OUTPUT]
```

**Step 4 — Prepare Revision Notes**

```text
Turn the following summary and quiz
into a short revision sheet.

Include important definitions,
key points, and common mistakes.

Material:
[STEP 2 AND STEP 3 OUTPUT]
```

### Student Practice

Create your own three-step workflow for one of these tasks:

- Preparing a class report.
- Creating social media content.
- Organizing meeting notes.
- Preparing a weekly study plan.

## 6. Introduction to Google Workspace Automation

Google Workspace provides applications that can work together to manage information and documents.

The main applications covered in this lesson are:

<grid columns={2} gap={3}>
  <grid-item>
    <AsyncImage query="Google Forms application logo" aspectRatio="5:3" fit="contain"/>
    **Google Forms**

    Collect information and responses.
  </grid-item>
  <grid-item>
    <AsyncImage query="Google Sheets application logo" aspectRatio="5:3" fit="contain"/>
    **Google Sheets**

    Organize and analyze information.
  </grid-item>
  <grid-item>
    <AsyncImage query="Google Docs application logo" aspectRatio="5:3" fit="contain"/>
    **Google Docs**

    Create reports and documents.
  </grid-item>
  <grid-item>
    <AsyncImage query="Google Gemini application logo" aspectRatio="5:3" fit="contain"/>
    **Google Gemini**

    Assist with analysis, writing, and summarization.
  </grid-item>
</grid>

### Application Roles

| Application | Main Responsibility |
|---|---|
| Google Forms | Collect information |
| Google Sheets | Store and organize responses |
| Gemini | Analyze, summarize, and generate content |
| Google Docs | Prepare reports and documents |
| Gmail | Prepare and manage email communication |

## 7. Google Forms: Collecting Information

Google Forms allows users to create online forms for collecting information.

### Common Uses

- Student registration.
- Customer feedback.
- Event registration.
- Surveys.
- Course evaluations.
- Assignment submissions.

### Example: Student Feedback Form

Create a form with these questions:

| Question | Question Type |
|---|---|
| Student Name | Short answer |
| Course Name | Short answer |
| How would you rate the course? | Multiple choice |
| What did you learn? | Paragraph |
| What should be improved? | Paragraph |
| Would you recommend the course? | Multiple choice |

### Practical Steps

1. Open Google Forms.
2. Select a blank form.
3. Enter the form title.
4. Add questions.
5. Select suitable question types.
6. Mark essential questions as required.
7. Preview the form.
8. Submit a test response.
9. Open the Responses section.
10. Link responses to a Google Sheet.

Website: https://forms.google.com/

## 8. Google Sheets: Organizing Form Responses

Google Sheets can automatically store responses from a linked Google Form.

### Example Response Table

| Name | Course Rating | Learning Feedback |
|---|---|---|
| Ali | Excellent | Learned Python basics |
| Sara | Good | Improved computer skills |
| Ahmed | Excellent | Learned AI tools |
| Ayesha | Average | Wants more practical activities |

### Important Spreadsheet Functions

| Formula | Purpose |
|---|---|
| `=COUNTA(A2:A)` | Count non-empty cells |
| `=COUNTIF(B2:B,"Excellent")` | Count excellent ratings |
| `=AVERAGE(C2:C)` | Calculate an average for numeric data |
| `=MAX(C2:C)` | Find the highest numeric value |
| `=MIN(C2:C)` | Find the lowest numeric value |

*Use the correct column range and data type for each formula.*

### Using Gemini with Google Sheets

Depending on account access and available Workspace features, Gemini can assist with:

- Understanding spreadsheet data.
- Suggesting formulas.
- Creating summaries.
- Identifying patterns.
- Suggesting charts.
- Explaining spreadsheet calculations.

### Example Prompt

```text
Act as a spreadsheet analysis assistant.

Review the following student feedback data.

Tasks:
1. Identify common feedback themes.
2. Summarize positive comments.
3. Identify areas for improvement.
4. Suggest three practical recommendations.

Only use the supplied information.

Do not invent statistics.

Data:
[PASTE RELEVANT DATA]
```

## 9. Google Docs: Creating Reports with Gemini

Google Docs is used to prepare and format documents.

Gemini features available in Google Docs may assist with:

- Drafting content.
- Rewriting paragraphs.
- Summarizing information.
- Improving grammar.
- Adjusting tone.
- Organizing reports.

### Example: Feedback Report Prompt

```text
Act as a professional report-writing assistant.

Prepare a student feedback report using
the information supplied below.

Report structure:

1. Report Title
2. Introduction
3. Summary of Feedback
4. Positive Observations
5. Areas for Improvement
6. Recommendations
7. Conclusion

Use professional language.

Do not invent statistics or findings.

Feedback:
[PASTE VERIFIED SUMMARY]
```

### Suggested Report Structure

**Student Course Feedback Report**

- Course name.
- Feedback collection period, if provided.
- Number of responses, if verified.
- General feedback summary.
- Positive observations.
- Improvement areas.
- Recommendations.
- Conclusion.

Website: https://docs.google.com/

## 10. Understanding How Google Workspace Applications Work Together

The applications can be used as different stages of a workflow.

### Example: Form-to-Report Workflow

```text
Google Forms
Collect student feedback
        |
        v
Google Sheets
Store and organize responses
        |
        v
Gemini
Analyze and summarize information
        |
        v
Google Docs
Prepare a feedback report
        |
        v
Gmail
Create an email draft
        |
        v
Human Review
Check and approve the content
```

### What Is Automated and What Is Assisted?

It is important to distinguish between connected automation and manually assisted AI workflows.

| Activity | Possible Method |
|---|---|
| Collecting form responses | Google Forms |
| Recording responses in Sheets | Native Forms integration |
| Summarizing data | Gemini-assisted task |
| Creating a report | Gemini-assisted Docs task |
| Preparing an email | Gemini or prompt-assisted draft |
| Sending the email | Human approval or a separately configured workflow |

Some Gemini features are integrated into Workspace, while others depend on account type, subscription, administrator settings, and regional availability.

Students should not assume that every step runs automatically just because the applications are connected.

## 11. Introduction to APIs

API stands for **Application Programming Interface**.

An API allows different software applications or services to communicate with each other using defined rules.

### Simple Explanation

Imagine two applications:

- Application A contains information.
- Application B needs that information.

An API provides a defined way for Application B to request information from Application A.

### Real-World Examples

- A weather application obtains weather information from a weather service.
- A payment application communicates with a payment service.
- A website retrieves information from a database service.
- An automation platform connects different applications.

### How an API Works

```text
Application A
      |
      v
API Request
      |
      v
Application B
      |
      v
API Processes Request
      |
      v
API Response
      |
      v
Application A Receives Data
```

### Important API Terms

| Term | Meaning |
|---|---|
| API | Rules for software communication |
| Request | A message asking for information or an action |
| Response | Information returned by a service |
| Endpoint | A specific API address |
| Authentication | Verifying permission to access a service |
| API Key | A credential used by some APIs |
| Status Code | Indicates the result of a request |

**Important:** This week covers API concepts only. Students are not required to write API code or create API integrations.

## 12. Understanding JSON

JSON stands for **JavaScript Object Notation**.

It is a lightweight format used to exchange structured information between applications.

JSON is commonly used in APIs.

### Example JSON Data

```json
{
  "student_name": "Ali",
  "course": "Programming Foundations",
  "rating": "Excellent",
  "completed": true
}
```

### Understanding the Structure

| Element | Purpose |
|---|---|
| `{ }` | Represents an object |
| `"student_name"` | Property name |
| `"Ali"` | String value |
| `"course"` | Property name |
| `"Programming Foundations"` | String value |
| `true` | Boolean value |

### Common JSON Data Types

| Data Type | Example |
|---|---|
| String | `"Ali"` |
| Number | `25` |
| Boolean | `true` |
| Null | `null` |
| Array | `["Python", "Excel"]` |
| Object | `{"name": "Ali"}` |

### JSON Example for Form Responses

```json
{
  "student": {
    "name": "Sara",
    "course": "CIT"
  },
  "feedback": {
    "rating": 5,
    "comment": "The practical lessons were helpful."
  },
  "recommend_course": true
}
```

### Why Is JSON Important?

- Applications can exchange structured information.
- Data can be organized into named fields.
- APIs commonly use JSON for requests and responses.
- Different programming languages can process JSON.
- It helps applications understand the structure of incoming data.

### API and JSON Together

```text
Application A
      |
      v
Sends API Request
      |
      v
JSON Data
      |
      v
Application B
      |
      v
Processes Information
      |
      v
JSON Response
      |
      v
Application A
```

## 13. Hands-On Practical Project

<badge color="success">Main practical activity</badge>

# Project: Automated Student Feedback Workflow

### Objective

Build a workflow that collects student feedback, organizes responses, generates a summary, and prepares an email draft.

### Tools Required

- Google Forms.
- Google Sheets.
- Google Gemini.
- Google Docs.
- Gmail, or an email draft document if Gmail integration is unavailable.

### Step 1: Create a Google Form

Create a form named:

**Student Course Feedback**

Add these questions:

1. Student Name.
2. Course Name.
3. Course Rating.
4. What did you like about the course?
5. What should be improved?
6. Additional Comments.

Use fictional classroom data for practice.

### Step 2: Connect Google Forms to Sheets

1. Open the Responses section.
2. Select the Google Sheets option.
3. Create a linked spreadsheet.
4. Submit at least five test responses.
5. Check that the responses appear in the spreadsheet.

### Step 3: Organize the Data

In Google Sheets:

- Check the column headings.
- Remove accidental duplicate test entries.
- Confirm that the responses are readable.
- Count the total responses.
- Check rating values.
- Identify blank responses.

Do not remove genuine feedback simply because it is negative.

### Step 4: Prepare Data for Gemini

Copy only the relevant practice responses.

Use this prompt:

```text
Act as a student feedback analysis assistant.

Analyze the following feedback.

Tasks:

1. Count the supplied responses.
2. Identify common positive themes.
3. Identify common improvement suggestions.
4. Summarize the overall feedback.
5. Suggest three practical actions.

Rules:

- Use only the supplied data.
- Do not invent statistics.
- Separate observations from recommendations.
- Mention if information is insufficient.
- Do not expose personal student information.

Feedback:
[PASTE RESPONSES]
```

### Step 5: Create a Summary

Review the Gemini response.

Check:

- Are the findings supported by the data?
- Are the response counts correct?
- Are positive and negative comments represented fairly?
- Are recommendations realistic?
- Is any information missing?

Correct any mistakes before moving forward.

### Step 6: Create a Google Docs Report

Create a document titled:

**Student Feedback Summary Report**

Use this structure:

```text
STUDENT FEEDBACK SUMMARY REPORT

1. Introduction

2. Feedback Overview

3. Positive Feedback Themes

4. Areas for Improvement

5. Recommendations

6. Conclusion
```

Use Gemini to help prepare the report using the verified summary.

### Step 7: Prepare an Email Draft

Use the following prompt:

```text
Act as a professional email assistant.

Prepare an email draft to the course instructor.

Purpose:
Share the student feedback summary.

Include:
1. A suitable subject line.
2. A short introduction.
3. The main feedback themes.
4. Important improvement suggestions.
5. A polite closing.

Keep the email concise and professional.

Do not invent findings or statistics.

Do not send the email.

Verified report:
[PASTE REPORT SUMMARY]
```

### Step 8: Human Review

Before considering the workflow complete:

- Check the email subject.
- Verify the findings.
- Review spelling and grammar.
- Confirm that no private student information is included.
- Make corrections where necessary.

### Step 9: Demonstrate the Workflow

Show the instructor:

1. The Google Form.
2. The linked Google Sheet.
3. The AI-generated summary.
4. The Google Docs report.
5. The final email draft.

### Final Workflow

```text
Student Feedback
       |
       v
Google Forms
       |
       v
Google Sheets
       |
       v
Gemini Analysis
       |
       v
Verified Summary
       |
       v
Google Docs Report
       |
       v
Email Draft
       |
       v
Human Review
```

## 14. Optional Extension: Make the Workflow More Automated

Students who finish the main practical can explore ways to reduce manual steps.

Possible options include:

- Google Workspace automation features.
- Google Apps Script demonstrations by the instructor.
- No-code automation platforms.
- Connected application workflows.

For example, an instructor may demonstrate how a new form response can trigger a predefined process.

The class should understand the difference between:

**Manual workflow:** A student copies information between applications.

**Assisted workflow:** AI helps process the information, but the student initiates each step.

**Connected automation:** An event in one application triggers actions in another application through configured integrations.

## 15. Common Workflow Problems

| Problem | Possible Cause | Suggested Solution |
|---|---|---|
| Form responses missing | Sheet not linked correctly | Check response destination |
| Incorrect summary | AI misunderstood information | Verify against original data |
| Missing information | Blank form responses | Identify missing fields |
| Incorrect totals | Wrong spreadsheet range | Review formulas |
| Email contains invented details | AI added unsupported information | Recheck against verified report |
| Workflow stops | Permission or connection issue | Check account access |
| Duplicate information | Repeated form submissions | Review duplicate entries |

## 16. Responsible Automation and Data Privacy

When connecting applications, students must understand that information may move between multiple services.

### Best Practices

- Use fictional or approved classroom data.
- Avoid uploading confidential student information.
- Check sharing permissions.
- Do not expose passwords or API keys.
- Review AI-generated summaries.
- Keep personal information out of unnecessary prompts.
- Do not send automated emails without appropriate authorization.
- Verify the recipients before sending messages.
- Follow the organization's data protection policies.

### Human Approval

For important workflows, keep a human approval step before:

- Sending emails.
- Publishing reports.
- Sharing personal information.
- Making important decisions.

## 17. Classroom Activities

### Activity 1: Prompt Chaining Challenge

Create a three-step prompt workflow that:

1. Organizes supplied information.
2. Summarizes the information.
3. Converts the summary into a report.

### Activity 2: Google Forms and Sheets

Create a short classroom survey and link it to Google Sheets.

Submit at least five fictional responses.

### Activity 3: API and JSON Identification

Examine a JSON example and identify:

- Property names.
- String values.
- Number values.
- Boolean values.
- Arrays.
- Objects.

Explain how an application might use the information.

### Activity 4: End-to-End Automation

Complete the Student Feedback Workflow from Google Forms through to an email draft.

### Activity 5: Workflow Improvement

Identify one manual step that could be reduced using an available automation feature.

Explain how the improvement would work.

## 18. Four-Hour Class Schedule

| Time | Topic |
|---|---|
| 30 minutes | Introduction to multi-step AI workflows |
| 35 minutes | Prompt chaining and reusable workflows |
| 40 minutes | Google Forms, Sheets, Docs, and Gemini |
| 25 minutes | APIs and JSON concepts |
| 15 minutes | Break |
| 65 minutes | Hands-on student feedback workflow |
| 25 minutes | Testing and troubleshooting |
| 25 minutes | Demonstrations and review |

## 19. Knowledge Assessment

### Multiple Choice Questions

**Q1. What is prompt chaining?**

A. Connecting several prompts into a sequence  
B. Deleting previous prompts  
C. Turning off an AI assistant  
D. Creating a computer network  

**Q2. What is the main purpose of Google Forms?**

A. Collecting information  
B. Editing videos  
C. Writing programming code  
D. Designing computer hardware  

**Q3. Which application can store responses from Google Forms?**

A. Google Sheets  
B. Google Slides  
C. Google Calendar  
D. Google Photos  

**Q4. What does API stand for?**

A. Application Programming Interface  
B. Automatic Program Installation  
C. Advanced Programming Information  
D. Application Processing Internet  

**Q5. What is JSON commonly used for?**

A. Exchanging structured data  
B. Editing photographs  
C. Creating presentations  
D. Installing applications  

**Q6. Which symbol represents a JSON object?**

A. `[ ]`  
B. `( )`  
C. `{ }`  
D. `< >`  

**Q7. What should happen before an AI-generated report is shared?**

A. Human review  
B. Automatic deletion  
C. No checking  
D. Immediate publication  

**Q8. What is the role of Gemini in the practical project?**

A. Helping analyze and summarize information  
B. Physically collecting paper forms  
C. Replacing the internet  
D. Installing spreadsheet software  

### Answer Key

| Question | Answer |
|---|---|
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | C |
| 7 | A |
| 8 | A |

## 20. Homework Assignment

### Task: Design Your Own Multi-Step AI Workflow

Choose one real task from education, personal productivity, or a small business.

Suggested ideas:

- Student registration and confirmation workflow.
- Customer feedback summary workflow.
- Assignment collection and summary workflow.
- Meeting notes to action items workflow.
- Event registration and reporting workflow.

### Requirements

1. Identify the problem.
2. Describe the manual process.
3. Design a workflow with at least three steps.
4. Create at least two reusable prompts.
5. Identify which Google applications could be used.
6. Explain where Gemini would assist.
7. Draw a workflow diagram.
8. Explain how the final result would be checked.

### Additional Concept Questions

Answer in your own words:

1. What is an API?
2. What is JSON?
3. Why do applications need APIs?
4. How does prompt chaining help with complex tasks?
5. Why is human review important in AI automation?

## 21. Evaluation Rubric

| Criteria | Marks |
|---|---:|
| Understanding of prompt chaining | 15 |
| Reusable prompt quality | 15 |
| Google Forms setup | 10 |
| Google Sheets organization | 10 |
| Gemini-assisted analysis | 15 |
| Google Docs report and email draft | 15 |
| Workflow testing | 10 |
| API and JSON understanding | 5 |
| Responsible AI practices | 5 |
| **Total** | **100** |

## 22. Frequently Asked Questions

**Q1. What is the difference between Week 14 and Week 15?**

Week 14 focused on building individual custom AI assistants. Week 15 focuses on connecting multiple tasks into a workflow.

**Q2. Does prompt chaining require programming?**

No. Students can chain prompts manually by using one response as the input for the next prompt.

**Q3. Does Google Forms automatically connect to Google Sheets?**

Yes. Google Forms offers an option to link responses to a Google Sheet.

**Q4. Can Gemini automatically create reports?**

Gemini can assist with drafting and organizing reports where the relevant features are available. Students should review the result.

**Q5. Do students need to write API code this week?**

No. APIs and JSON are taught conceptually. Coding API integrations is outside this week's scope.

**Q6. What is the difference between JSON and an API?**

An API defines how applications communicate. JSON is one common format used to structure the information they exchange.

**Q7. Is the final email sent automatically?**

Not in the main classroom exercise. Students prepare an email draft and review it before any sending action.

## 23. Student Completion Checklist

- [ ] I understand multi-step AI workflows.
- [ ] I understand prompt chaining.
- [ ] I can create a three-step prompt workflow.
- [ ] I can create a Google Form.
- [ ] I can link Google Forms to Google Sheets.
- [ ] I can organize spreadsheet responses.
- [ ] I can use Gemini to assist with analysis.
- [ ] I can prepare a report in Google Docs.
- [ ] I can generate an email draft.
- [ ] I understand APIs conceptually.
- [ ] I can identify basic JSON structures.
- [ ] I can test a workflow.
- [ ] I understand why human review matters.

## 24. Next Week Preview

# Week 16 — AI Automations III: Final Automation Project

Students will build a more complete AI-assisted workflow by combining the skills learned in Weeks 14 and 15.

Possible topics:

- Workflow planning and design.
- Connecting multiple applications.
- Understanding triggers and actions.
- Exploring no-code automation tools.
- Improving reliability and error handling.
- Building a practical automation project.
- Demonstrating and documenting the final workflow.

**Week 15 Final Outcome:** Students should be able to design and demonstrate a multi-step AI-assisted workflow that collects information, processes it, generates a useful report, and prepares an appropriate communication draft.
