
---
title: "Week 14 — AI Automations I"
description: "Identify repetitive tasks, create reusable prompt templates, and build custom AI assistants for real-world tasks."
---

# Week 14 — AI Automations I

## 1. Learning Objectives

By the end of this week, students will be able to:

- Understand the meaning of AI automation.
- Identify repetitive tasks that can benefit from automation.
- Differentiate between manual tasks and AI-assisted tasks.
- Create reusable prompts and prompt templates.
- Understand how custom AI assistants work.
- Explore Custom GPTs, Claude Projects, and Gemini Gems.
- Configure a custom assistant for a specific task.
- Test and improve an AI assistant.
- Understand the limitations and responsible use of AI automation.

## 2. What Is AI Automation?

AI automation means using artificial intelligence to assist with tasks that would otherwise require repeated manual effort.

Traditional automation follows predefined rules, while AI automation can also work with natural language, summarize information, generate content, and interpret instructions.

### Examples of AI Automation

| Manual Task | AI-Assisted Automation |
|---|---|
| Writing similar emails repeatedly | Generate email drafts from templates |
| Summarizing long documents | Create concise summaries |
| Answering common questions | Use a custom FAQ assistant |
| Creating social media captions | Generate captions using reusable prompts |
| Organizing meeting notes | Convert notes into action items |
| Preparing study materials | Generate quizzes and summaries |
| Drafting reports | Create reports from supplied information |

### Why Is AI Automation Useful?

- Saves time on repetitive work.
- Helps maintain consistent output.
- Reduces repeated manual writing.
- Supports brainstorming and content creation.
- Helps organize information.
- Allows people to focus on more complex tasks.

**Important:** AI automation does not guarantee accuracy. Human review is still necessary.

## 3. Spotting Repetitive Tasks That Can Be Automated

The first step in automation is identifying tasks that happen repeatedly and follow a recognizable pattern.

### Characteristics of Automatable Tasks

Look for tasks that:

1. Are performed frequently.
2. Follow similar steps each time.
3. Require repeated writing or formatting.
4. Use information that can be provided to an AI tool.
5. Produce predictable types of output.
6. Can be reviewed by a person before use.

### Examples from Everyday Life

**For students:**
- Creating weekly study summaries.
- Generating practice questions.
- Organizing assignment instructions.
- Drafting polite emails to instructors.
- Converting notes into flashcards.

**For teachers:**
- Preparing lesson outlines.
- Generating quiz questions.
- Creating classroom activity instructions.
- Drafting student feedback.

**For small businesses:**
- Drafting product descriptions.
- Preparing customer response templates.
- Creating social media captions.
- Organizing frequently asked questions.

### Automation Opportunity Worksheet

Students should identify three repetitive tasks.

| Task | How Often? | Time or Effort | Could AI Help? |
|---|---|---|---|
| Writing study summaries | Weekly | Repeated effort | Yes |
| Drafting emails | Frequently | Repeated effort | Yes |
| Creating quiz questions | Weekly | Repeated effort | Yes |

### Activity: Find an Automation Opportunity

Choose one task from your daily routine.

Answer these questions:

1. What is the task?
2. How often do you perform it?
3. Which parts are repetitive?
4. What information does the task require?
5. What output should it produce?
6. How could AI assist?

## 4. Understanding Prompt Templates

A prompt template is a reusable instruction containing fixed instructions and replaceable information.

Instead of writing a new prompt every time, you create a template and change only the necessary details.

### Regular Prompt

```text
Write a summary of this article.
```

### Reusable Prompt Template

```text
Act as a study assistant.

Summarize the following material.

Topic: [TOPIC]
Target audience: [AUDIENCE]
Summary length: [LENGTH]
Language: [LANGUAGE]

Requirements:
1. Identify the main ideas.
2. Explain important terms.
3. Use clear headings.
4. Include five key takeaways.
5. Do not add information that is not
   supported by the supplied material.

Material:
[PASTE TEXT HERE]
```

The student can reuse this template for different subjects and documents.

### Parts of a Good Prompt Template

| Component | Purpose |
|---|---|
| Role | Defines the AI's role |
| Task | Explains what to do |
| Context | Provides background |
| Input | Identifies information to process |
| Requirements | Defines instructions and limitations |
| Output format | Specifies the desired structure |
| Variables | Information that changes each time |

### Prompt Template Formula

**Role + Task + Context + Input + Requirements + Output Format**

## 5. Building a Library of Reusable Prompts

A prompt library is a collection of prompts organized for repeated use.

### Example Prompt Library

**A. Email Writing Template**

```text
Act as a professional email writing assistant.

Write an email using the following details:

Purpose: [EMAIL PURPOSE]
Recipient: [RECIPIENT]
Tone: [PROFESSIONAL / FRIENDLY / FORMAL]
Key information: [DETAILS]

Requirements:
- Include a suitable subject.
- Use clear and polite language.
- Keep the message concise.
- Do not invent facts or commitments.
```

**B. Content Creation Template**

```text
Act as a content writing assistant.

Create content for:

Platform: [PLATFORM]
Topic: [TOPIC]
Target audience: [AUDIENCE]
Tone: [TONE]
Length: [LENGTH]

Include:
- An engaging opening.
- Useful information.
- A clear conclusion.
- A relevant call to action, if appropriate.

Do not invent facts.
```

**C. Study Assistant Template**

```text
Act as a beginner-friendly study assistant.

Subject: [SUBJECT]
Topic: [TOPIC]
Student level: [LEVEL]

Create:
1. A simple explanation.
2. Important definitions.
3. Practical examples.
4. Five revision questions.
5. A short summary.

Use clear and understandable language.
```

**D. Meeting Notes Template**

```text
Act as a meeting documentation assistant.

Organize the supplied notes into:

1. Meeting title.
2. Main discussion points.
3. Decisions made.
4. Action items.
5. Assigned responsibilities.
6. Deadlines, if provided.

Do not invent missing decisions,
responsibilities, or deadlines.

Meeting notes:
[PASTE NOTES HERE]
```

### Activity: Create Your Own Prompt Template

Students should create one reusable prompt for a task they perform regularly.

Requirements:

- Include at least five prompt components.
- Use at least three replaceable variables.
- Specify the output format.
- Test the prompt with two different inputs.
- Compare the generated results.

## 6. What Are Custom AI Assistants?

A custom AI assistant is an AI tool configured for a particular purpose, role, or workflow.

Instead of explaining your requirements every time, you provide the assistant with reusable instructions and, where supported, reference material and tools.

### Examples

- A study assistant for students.
- A customer support assistant.
- A writing and editing assistant.
- A programming tutor.
- A business content assistant.
- A document summarization assistant.

### Benefits

- Consistent instructions.
- Reusable workflows.
- More focused responses.
- Reduced repeated prompting.
- Ability to organize relevant reference material.
- Easier access to a specialized assistant.

## 7. Explore Three Custom Assistant Platforms

### A. Custom GPTs — ChatGPT

<text weight="medium">Platform:</text> <Link url="https://chatgpt.com/" title="ChatGPT"/>

<AsyncImage query="ChatGPT custom GPT builder configure GPT instructions knowledge capabilities interface screenshot" aspectRatio="16:9" width="100%"/>

Custom GPTs are customized versions of ChatGPT designed for particular tasks.

Depending on available features and account access, they can include:

- Custom instructions.
- Knowledge files.
- Selected capabilities.
- Configured actions or connected services.

**Basic creation process:**

1. Open ChatGPT.
2. Find the GPT creation or GPTs area, if available.
3. Select the option to create a GPT.
4. Enter its name and description.
5. Write clear instructions.
6. Add suitable reference files if needed and supported.
7. Configure available capabilities.
8. Test the GPT with sample questions.
9. Refine the instructions.
10. Save or share it according to available settings.

**Example:** Create a Python Learning Assistant that explains basic Python concepts using beginner-friendly examples.

### B. Claude Projects

<text weight="medium">Platform:</text> <Link url="https://claude.ai/" title="Claude"/>

<AsyncImage query="Claude AI Projects interface project knowledge instructions screenshot" aspectRatio="16:9" width="100%"/>

Claude Projects provide a dedicated workspace with project-specific instructions and reference knowledge.

Students can use projects for tasks such as:

- Research assistance.
- Document analysis.
- Writing support.
- Learning a particular subject.
- Organizing project information.

**Basic creation process:**

1. Open Claude.
2. Find the Projects section.
3. Create a new project, if available.
4. Enter a project name.
5. Write project-specific instructions.
6. Add relevant reference documents where supported.
7. Start a conversation inside the project.
8. Test the assistant with relevant questions.
9. Improve the instructions when necessary.

**Example:** Create a Digital Marketing Study Project that explains marketing concepts using simple examples.

### C. Gemini Gems

<text weight="medium">Platform:</text> <Link url="https://gemini.google.com/" title="Google Gemini"/>

<AsyncImage query="Google Gemini Gems custom assistant creation interface screenshot" aspectRatio="16:9" width="100%"/>

Gemini Gems allow users to create customized versions of Gemini for specific tasks.

Depending on account availability, users can configure:

- A Gem name.
- Instructions.
- A specialized role.
- Reference knowledge or files where supported.

**Basic creation process:**

1. Open Google Gemini.
2. Find the Gems section.
3. Select the option to create a Gem, if available.
4. Give the Gem a suitable name.
5. Write its instructions.
6. Add reference material if supported.
7. Preview its responses.
8. Improve the instructions.
9. Save the Gem.

**Example:** Create an English Writing Assistant that helps students improve grammar and sentence clarity.

### Platform Comparison

| Feature | Custom GPTs | Claude Projects | Gemini Gems |
|---|---|---|---|
| Main purpose | Specialized GPT assistants | Organized AI workspaces | Specialized Gemini assistants |
| Custom instructions | Yes | Yes | Yes |
| Reference material | Supported | Supported | Supported |
| Dedicated task context | Yes | Yes | Yes |
| Availability | Depends on plan and settings | Depends on plan and settings | Depends on account and settings |

**Note:** Features, names, access requirements, and creation interfaces can change. Some functions may require a paid plan or an eligible account.

## 8. Anatomy of a Good Custom Assistant

A well-designed assistant should have the following elements:

### 1. Name

A clear and descriptive name.

Example: Beginner Python Tutor.

### 2. Description

A short explanation of what the assistant does.

Example:

"Helps beginners understand Python programming through simple explanations and practical examples."

### 3. Role

Define the assistant's identity and expertise.

Example:

"You are a patient Python tutor for beginners."

### 4. Instructions

Explain how the assistant should perform its tasks.

Example:

- Use simple language.
- Explain code step by step.
- Provide examples.
- Avoid unnecessary complexity.
- Encourage students to understand the solution.

### 5. Reference Knowledge

Add relevant documents or materials where the platform supports this feature.

Examples:
- Course notes.
- Product information.
- Frequently asked questions.
- Instruction manuals.

Only upload material that you are permitted to use.

### 6. Output Format

Specify how the assistant should organize its responses.

Examples:
- Bullet points.
- Tables.
- Step-by-step explanations.
- Short summaries.
- Code examples.

### 7. Testing

Test the assistant with realistic questions and improve its instructions.

## 9. Hands-On Practical: Build a Custom Assistant

<badge color="success">Main practical activity</badge>

### Project: Create a Student Study Assistant

**Objective:** Build a custom AI assistant that helps students understand topics, summarize notes, and prepare for examinations.

### Step 1: Select a Platform

Choose one platform that you can access:

- ChatGPT Custom GPTs.
- Claude Projects.
- Gemini Gems.

### Step 2: Choose a Name

Example:

**Smart Study Assistant**

### Step 3: Write the Description

```text
A beginner-friendly AI study assistant
that helps students understand academic
topics, organize notes, and prepare
for examinations.
```

### Step 4: Add Custom Instructions

Use the following instructions:

```text
You are Smart Study Assistant, an
educational assistant for beginner students.

Your main responsibilities are:

1. Explain difficult topics using simple
   language.
2. Summarize supplied study materials.
3. Define important terms.
4. Provide practical examples.
5. Generate revision questions.
6. Create short quizzes.
7. Help students organize study notes.

Response guidelines:

- Use clear and friendly language.
- Organize responses with headings.
- Use examples where helpful.
- Explain technical words.
- Do not invent facts or references.
- Identify uncertainty when necessary.
- Base document summaries on the
  supplied material.
- Help students understand rather than
  simply memorize answers.

When generating a quiz:
- Include multiple-choice questions.
- Provide an answer key separately.
- Explain difficult answers.
```

### Step 5: Add Reference Material

If the platform supports knowledge uploads, add suitable course materials.

Examples:

- Programming notes.
- Computer fundamentals notes.
- AI learning material.
- Class handouts.

Avoid uploading confidential or personal information.

### Step 6: Test the Assistant

Try the following questions:

```text
Explain artificial intelligence in
simple language with three examples.
```

```text
Summarize my computer fundamentals
notes into ten important points.
```

```text
Create a quiz with five multiple-choice
questions about Python variables.
```

```text
Explain the difference between
AI and traditional automation.
```

### Step 7: Evaluate the Results

Check whether the assistant:

- Follows the instructions.
- Uses understandable language.
- Produces relevant answers.
- Organizes information correctly.
- Avoids unsupported claims.
- Handles different questions appropriately.

### Step 8: Improve the Assistant

If the assistant gives overly long responses, add:

```text
Keep explanations concise unless
the student asks for more detail.
```

If it gives answers without examples, add:

```text
Include at least one simple example
when explaining a new concept.
```

If it invents information, add:

```text
Never pretend to have access to
documents or information that were
not provided.
```

### Step 9: Demonstrate Your Assistant

Show the instructor:

1. Assistant name and description.
2. Custom instructions.
3. Reference material, if used.
4. Three test questions.
5. Generated responses.
6. One improvement made after testing.

## 10. Practical Activity: Build a Second Assistant

Students who finish early can create a second assistant.

### Option A: Email Writing Assistant

Purpose: Help users draft professional emails.

Required capabilities:

- Understand email purpose.
- Adjust tone.
- Create subject lines.
- Organize email content.
- Avoid inventing facts.

### Option B: Small Business Content Assistant

Purpose: Help a small business prepare basic marketing content.

Required capabilities:

- Generate product descriptions.
- Suggest social media captions.
- Create promotional ideas.
- Maintain a consistent brand tone.
- Avoid unsupported product claims.

### Option C: Python Learning Assistant

Purpose: Help beginners learn programming.

Required capabilities:

- Explain Python concepts.
- Generate simple examples.
- Explain code line by line.
- Identify common errors.
- Suggest beginner exercises.

## 11. Testing a Custom Assistant

Testing is essential before using an assistant regularly.

### Test Categories

| Test Type | What to Check |
|---|---|
| Instruction test | Does it follow its role? |
| Accuracy test | Is its information correct? |
| Format test | Does it follow the requested structure? |
| Consistency test | Does it respond consistently to similar requests? |
| Boundary test | Does it admit when information is missing? |
| Usability test | Is it easy to interact with? |

### Assistant Evaluation Sheet

| Evaluation Question | Yes / No |
|---|---|
| Does the assistant understand its purpose? | |
| Does it follow custom instructions? | |
| Are responses clear and relevant? | |
| Does it use the required format? | |
| Does it avoid unsupported information? | |
| Does it handle different inputs? | |
| Did the student improve it after testing? | |

## 12. Responsible AI Automation

AI automation should be used carefully.

### Best Practices

- Review AI-generated content.
- Protect private and confidential information.
- Do not upload sensitive documents unnecessarily.
- Verify important information.
- Avoid using AI output without checking it.
- Respect copyright and intellectual property.
- Be transparent about AI assistance when required.
- Keep human approval for important decisions.

### What Should Not Be Fully Automated Without Appropriate Oversight?

- Important financial decisions.
- Medical decisions.
- Legal decisions.
- Student grading and disciplinary decisions.
- Decisions involving personal or confidential information.

AI should assist people rather than independently make high-impact decisions.

## 13. Classroom Activities

### Activity 1: Automation Identification

Students identify five repetitive tasks from school, home, or business activities.

For each task, explain how AI could assist.

### Activity 2: Prompt Template Challenge

Create a reusable prompt for one of these tasks:

- Email writing.
- Note summarization.
- Social media content.
- Quiz generation.
- Meeting summaries.

Test the prompt with two different inputs.

### Activity 3: Custom Assistant Creation

Create a custom assistant on an available platform.

Students should configure its instructions and test it with at least three questions.

### Activity 4: Assistant Improvement

Ask a classmate to test your assistant.

Collect feedback and improve at least one instruction.

### Activity 5: Class Demonstration

Present your assistant and explain:

- What problem it solves.
- Who can use it.
- How it works.
- How you tested it.
- What improvements you made.

## 14. Four-Hour Class Schedule

| Time | Topic |
|---|---|
| 30 minutes | Introduction to AI automation |
| 35 minutes | Identifying repetitive tasks |
| 40 minutes | Reusable prompts and templates |
| 35 minutes | Introduction to custom AI assistants |
| 15 minutes | Break |
| 55 minutes | Hands-on custom assistant creation |
| 30 minutes | Testing and improving assistants |
| 20 minutes | Student demonstrations and review |

## 15. Knowledge Assessment

### Multiple Choice Questions

**Q1. What is AI automation?**

A. Manually repeating tasks  
B. Using AI to assist with tasks  
C. Turning off a computer  
D. Creating computer hardware  

**Q2. Which task is a good candidate for AI assistance?**

A. Repeatedly summarizing similar documents  
B. Physically repairing a computer  
C. Replacing a broken keyboard  
D. Connecting a power cable  

**Q3. What is a prompt template?**

A. A computer virus  
B. A reusable AI instruction  
C. A programming language  
D. An operating system  

**Q4. What is the purpose of custom instructions?**

A. To guide an assistant's behavior  
B. To delete the internet  
C. To install a printer  
D. To change a computer screen  

**Q5. Which platform offers Custom GPTs?**

A. ChatGPT  
B. Microsoft Paint  
C. Notepad  
D. Calculator  

**Q6. What are Gemini Gems used for?**

A. Creating specialized Gemini assistants  
B. Formatting hard drives  
C. Editing computer hardware  
D. Installing Python  

**Q7. Why should an AI assistant be tested?**

A. To check its responses and instructions  
B. To increase screen brightness  
C. To delete saved documents  
D. To change its operating system  

**Q8. Should confidential information be uploaded to an AI assistant without considering privacy?**

A. Yes  
B. No  
C. Always  
D. Only for long prompts  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | B |

## 16. Homework Assignment

### Task: Create Your Own Custom AI Assistant

Create an assistant for a real task from your daily life, studies, or a small business.

Your submission must include:

1. Assistant name.
2. Assistant description.
3. Its main purpose.
4. Custom instructions.
5. At least three reusable prompt variables or task inputs.
6. Three test questions.
7. Screenshots or other evidence of testing, where permitted.
8. One improvement made after testing.
9. A short explanation of how the assistant saves time or effort.

### Additional Task

Create a reusable prompt template for another task.

Explain how the template can be reused with different inputs.

## 17. Evaluation Rubric

| Criteria | Marks |
|---|---:|
| Identifying a suitable repetitive task | 10 |
| Quality of prompt template | 15 |
| Assistant name and description | 10 |
| Quality of custom instructions | 20 |
| Successful configuration | 15 |
| Testing and improvement | 15 |
| Explanation and demonstration | 10 |
| Responsible AI practices | 5 |
| **Total** | **100** |

## 18. Frequently Asked Questions

**Q1. What is the difference between a prompt and a prompt template?**

A prompt is an instruction given to AI. A prompt template is a reusable version containing replaceable information.

**Q2. What is the difference between an AI chatbot and a custom assistant?**

A general chatbot can answer many types of questions. A custom assistant is configured with instructions and context for a particular purpose.

**Q3. Do custom assistants require programming?**

No. The basic assistants covered in this lesson can generally be configured using written instructions.

**Q4. Can one assistant perform multiple tasks?**

Yes, but it is usually easier to manage and test an assistant when its responsibilities are clearly defined.

**Q5. Can a custom assistant make mistakes?**

Yes. It may misunderstand instructions, produce incorrect information, or fail to follow the requested format.

**Q6. Is creating a custom assistant the same as automating an entire business?**

No. A custom assistant is one form of AI-assisted workflow. More advanced automation may connect multiple applications and services.

## 19. Student Completion Checklist

- [ ] I understand AI automation.
- [ ] I can identify repetitive tasks.
- [ ] I understand which tasks are suitable for AI assistance.
- [ ] I can create reusable prompt templates.
- [ ] I can use variables in prompt templates.
- [ ] I understand custom AI assistants.
- [ ] I explored Custom GPTs, Claude Projects, or Gemini Gems.
- [ ] I created a custom assistant.
- [ ] I tested my assistant with different inputs.
- [ ] I improved at least one instruction.
- [ ] I understand responsible AI automation.

## 20. Next Week Preview

# Week 15 — AI Automations II

In the next week, students will move beyond individual AI assistants and explore connecting AI tools with other applications and services.

Possible topics include:

- Introduction to workflow automation.
- Understanding triggers and actions.
- Exploring no-code automation platforms.
- Connecting applications in a workflow.
- Building a simple automated workflow.
- Testing and troubleshooting automation.

**Week 14 Final Outcome:** Each student should finish with a working custom AI assistant configured for a real task, a reusable prompt template, and evidence that the assistant has been tested and improved.
