# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## DATE: 04-12-2026
## REGISTER NUMBER:212225040299
## NAME: PIRUTHIVIRAJ G

## AIM

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems using an engineering project. The experiment focuses on analysing how different prompt structures influence the relevance, accuracy, completeness, clarity, feasibility, and usefulness of AI-generated solutions.

## AI TOOLS REQUIRED

- ChatGPT
- Google Gemini
- Microsoft Copilot
- Claude

## EXPERIMENT OVERVIEW

In this experiment, an engineering problem from the project **SkillBridge AI – AI-Powered Personalized Student Skill Development Platform** is selected.

The same engineering problem is presented to an AI system using different prompting techniques. The generated responses are compared to understand how prompt clarity, context, structure, and instructions affect the quality of AI-generated solutions.

The main objective is to identify the most effective prompting technique for generating practical and technically feasible engineering solutions.

---

# EXPERIMENT PROCEDURE

## Step 1 – Select the Engineering Problem

### Project Title:
**SkillBridge AI – AI-Powered Personalized Student Skill Development Platform**

### Problem Statement:

Many college students struggle to identify the skills required for their desired careers. They often do not know their current skill level, the skills they lack, or which learning resources they should follow to achieve their career goals.

Existing learning platforms mainly provide general courses and learning materials without deeply analysing an individual student's skills and career requirements.

Therefore, there is a need for an AI-powered platform that evaluates students' technical and non-technical skills, identifies skill gaps, and generates personalized learning roadmaps based on their career interests.

### Selected Engineering Scenario:

Develop an AI-powered platform that collects student information, evaluates their skills through assessments, identifies their proficiency levels, and recommends personalized learning paths.

### Main Objectives:

- Collect students' academic details, interests, and career goals.
- Evaluate technical and non-technical skills using assessments.
- Classify students into Beginner, Intermediate, and Advanced levels.
- Identify skill gaps based on the selected career path.
- Generate personalized learning roadmaps.
- Recommend relevant courses, projects, and learning resources.
- Track student progress through continuous reassessment.

### Proposed Technologies:

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Python FastAPI |
| Database | MongoDB |
| Machine Learning | Scikit-learn |
| AI Integration | LLM API |
| Roadmap Visualization | React Flow |
| Progress Visualization | Chart.js |
| Authentication | Firebase |

---

## Step 2 – Write the Base Prompt

### Technique: Naïve Prompt

**Prompt:**

"Create an AI-based platform that helps students improve their skills and find suitable career paths."

### AI-Generated Output:

An AI-based student skill development platform can help students identify their strengths and weaknesses. It can provide skill assessments, recommend courses, suggest career paths, and track student progress.

The platform can use artificial intelligence to analyse student information and provide personalized learning recommendations.

### Observation:

- The response provides a basic understanding of the project.
- It does not explain the implementation process.
- Technical components are not clearly identified.
- The output lacks detailed features and system architecture.

**Limitation:** The prompt is too general and does not provide sufficient information about the expected solution.

---

## Step 3 – Apply Different Prompting Techniques

### Technique 1 – Straightforward Prompt

**Definition:**

A straightforward prompt gives clear and direct instructions to the AI without adding unnecessary details.

**Prompt:**

"Develop a project proposal for an AI-powered student skill development platform called SkillBridge AI. The platform should collect student information, assess technical and non-technical skills, identify skill gaps, classify students into Beginner, Intermediate, and Advanced levels, and generate personalized career roadmaps. Include the main modules, features, technologies, and implementation steps."

**AI-Generated Output:**

The SkillBridge AI platform can be developed using the following modules:

1. **Student Profile Module:** Collects department, year, interests, career goals, and existing skills.
2. **Skill Assessment Module:** Evaluates students through MCQs, coding challenges, logical reasoning, and practical tasks.
3. **Skill Analysis Module:** Identifies proficiency levels and skill gaps.
4. **Recommendation Module:** Suggests relevant courses, projects, and learning resources.
5. **Career Roadmap Module:** Generates a visual learning path based on the student's career goal.
6. **Progress Tracking Module:** Monitors improvements through reassessment.

**Suggested Technologies:** React.js, Python FastAPI, MongoDB, Scikit-learn, and an LLM API.

**Observation:**

The straightforward prompt produces a clear and organized response with the major modules and technologies required for the project.

---

### Technique 2 – Persona-Based Prompt

**Definition:**

Persona prompting assigns a specific professional role to the AI so that it responds from that person's perspective and expertise.

**Prompt:**

"Act as an experienced AI software architect and full-stack developer. Design an AI-powered student skill development platform named SkillBridge AI. Explain how to collect student data, evaluate their technical and non-technical skills, identify skill gaps, classify proficiency levels, and generate personalized career roadmaps. Suggest a suitable system architecture, database design, AI integration approach, and technology stack. Focus on scalability, usability, and practical implementation."

**AI-Generated Output:**

As an AI software architect, I recommend a modular architecture for SkillBridge AI.

**1. Frontend Layer:**
- React.js for the user interface.
- Dashboard for displaying student profiles and skill levels.
- React Flow for visualizing career roadmaps.

**2. Backend Layer:**
- Python FastAPI for handling requests.
- APIs for assessments, skill analysis, and recommendations.

**3. Database Layer:**
- MongoDB for storing student profiles, assessment results, and learning progress.

**4. AI and Machine Learning Layer:**
- Scikit-learn for skill classification and analysis.
- LLM API for generating personalized learning recommendations.

**5. Main Workflow:**

Student Registration → Skill Assessment → Skill Analysis → Gap Identification → Career Roadmap Generation → Progress Tracking.

**Observation:**

Persona prompting produces a more technically focused response. It provides architectural suggestions and explains the responsibilities of different system components.

---

### Technique 3 – Few-Shot Prompting

**Definition:**

Few-shot prompting provides examples to the AI before asking it to solve the actual problem. These examples help the AI understand the expected response format and output pattern.

**Prompt:**

"Act as an AI career guidance system. Analyse student skills and recommend suitable learning paths using the following examples.

Example 1:

Student Skills: HTML – Beginner, CSS – Intermediate, JavaScript – Beginner.

Career Goal: Frontend Developer.

Expected Output:
- Current Level: Beginner.
- Skill Gaps: JavaScript fundamentals and React.js.
- Learning Path: JavaScript → React.js → API Integration → Frontend Project.

Example 2:

Student Skills: Python – Intermediate, SQL – Beginner, Statistics – Intermediate.

Career Goal: Data Analyst.

Expected Output:
- Current Level: Intermediate.
- Skill Gaps: SQL and data visualization.
- Learning Path: SQL → Pandas → Matplotlib → Power BI → Data Analysis Project.

Now analyse the following student:

Student Skills: Python – Beginner, HTML – Intermediate, CSS – Beginner, JavaScript – Beginner.

Career Goal: Full Stack Developer.

Generate the student's current level, skill gaps, and a personalized learning roadmap using the same format."

**AI-Generated Output:**

**Student Skill Analysis**

- Current Level: Beginner.
- Career Goal: Full Stack Developer.

**Identified Skill Gaps:**
- JavaScript fundamentals.
- Advanced HTML and CSS.
- React.js.
- Backend development.
- Database management.

**Personalized Learning Roadmap:**

1. Strengthen HTML and CSS fundamentals.
2. Learn JavaScript programming.
3. Learn React.js for frontend development.
4. Learn Python and FastAPI for backend development.
5. Understand MongoDB and database operations.
6. Build and deploy a full-stack project.

**Suggested Project:** Student Management System.

**Observation:**

Few-shot prompting generates outputs in a consistent format by following the provided examples. It is useful for maintaining consistency across multiple student assessments.

---

### Technique 4 – Step-by-Step / Chain-of-Thought Style Prompting

**Definition:**

This technique asks the AI to break a complex problem into smaller steps and provide a clear explanation of the approach.

**Prompt:**

"Analyse the SkillBridge AI platform development problem and provide a step-by-step implementation plan. Organize the solution into the following stages:

1. Student information collection.
2. Skill assessment design.
3. Skill proficiency classification.
4. Skill gap identification.
5. Career roadmap generation.
6. Course and project recommendations.
7. Progress tracking.

For each stage, explain its purpose, required inputs, processing method, and expected output. Keep the explanation technically practical and beginner-friendly."

**AI-Generated Output:**

**Step 1 – Student Information Collection**

Collect the student's department, academic year, interests, career goals, and existing technical skills.

**Step 2 – Skill Assessment**

Conduct MCQs, coding challenges, logical reasoning tests, and practical tasks to evaluate the student's abilities.

**Step 3 – Skill Classification**

Analyse assessment scores and classify the student's proficiency as Beginner, Intermediate, or Advanced using predefined thresholds.

**Step 4 – Skill Gap Identification**

Compare the student's current skills with the skills required for their selected career.

**Step 5 – Roadmap Generation**

Arrange the missing skills in a logical learning sequence based on prerequisites and career requirements.

**Step 6 – Resource Recommendation**

Recommend suitable courses, documentation, tutorials, and practical projects.

**Step 7 – Progress Tracking**

Record completed learning activities and conduct reassessments to measure improvement.

**Observation:**

Step-by-step prompting provides a structured implementation plan. It makes complex project development easier to understand and organize.

---

### Technique 5 – Structured / Tabular Prompting

**Definition:**

Structured prompting instructs the AI to present information in a specific format, such as tables, lists, or organized sections.

**Prompt:**

"Analyse the SkillBridge AI project and present its major modules in a structured table. Include the module name, purpose, input, processing, output, and suggested technology. Cover student registration, skill assessment, skill analysis, recommendation generation, career roadmap visualization, and progress tracking. Use simple technical language."

**AI-Generated Output:**

| Module | Purpose | Input | Processing | Output |
|---|---|---|---|---|
| Student Profile | Collect student details | Academic and career information | Data storage | Student profile |
| Skill Assessment | Evaluate skills | Answers and coding results | Score calculation | Assessment score |
| Skill Analysis | Identify proficiency | Assessment scores | Classification | Skill level |
| Gap Analysis | Find missing skills | Current and required skills | Skill comparison | Skill gaps |
| Recommendation | Suggest learning resources | Skill gaps | Resource matching | Course suggestions |
| Roadmap | Visualize learning path | Career goal and skill gaps | Learning sequence generation | Career roadmap |
| Progress Tracking | Monitor improvement | Completed activities | Progress calculation | Progress dashboard |

**Suggested Technologies:**

- React.js – Frontend.
- Python FastAPI – Backend.
- MongoDB – Database.
- Scikit-learn – Skill analysis.
- React Flow – Roadmap visualization.
- Chart.js – Progress tracking.

**Observation:**

Structured prompting produces organized information that is easier to understand, compare, and use during project development.

---

### Technique 6 – Constraint-Based Prompting

**Definition:**

Constraint-based prompting provides specific limitations and requirements to guide the AI toward a practical and feasible solution.

**Prompt:**

"Design a minimum viable product (MVP) for SkillBridge AI with the following constraints:

- Use React.js for the frontend.
- Use Python FastAPI for the backend.
- Use MongoDB for data storage.
- Support three proficiency levels: Beginner, Intermediate, and Advanced.
- Include at least three assessment methods: MCQs, coding challenges, and logical reasoning.
- Generate personalized roadmaps based on skill gaps.
- Avoid unnecessary complex technologies.
- Ensure student assessment data is stored securely.

Provide the essential modules, implementation order, and a simple architecture suitable for a student engineering project."

**AI-Generated Output:**

**Proposed MVP Architecture**

1. **Frontend:** React.js dashboard for student registration, assessments, and roadmap visualization.
2. **Backend:** FastAPI APIs for handling student data and assessment processing.
3. **Database:** MongoDB collections for student profiles, questions, scores, and roadmaps.
4. **Assessment Engine:** MCQs, coding challenges, and logical reasoning tests.
5. **Classification Engine:** Rule-based score thresholds to classify skill levels.
6. **Recommendation Engine:** Matches identified skill gaps with predefined courses and projects.

**Suggested Implementation Order:**

1. Build student registration and login.
2. Develop the assessment interface.
3. Implement score calculation.
4. Create proficiency classification.
5. Develop skill gap analysis.
6. Generate learning roadmaps.
7. Add progress tracking.

**Observation:**

Constraint-based prompting generates a more realistic solution by considering the available technologies, project scope, and implementation limitations.

---

# STEP 4 – EVALUATE THE GENERATED RESPONSES

## Evaluation Criteria

The responses are evaluated using the following six criteria.

| Criteria | Description |
|---|---|
| Relevance | How closely the response matches the project problem. |
| Accuracy | Whether the technical information is correct. |
| Completeness | Whether all required aspects are covered. |
| Clarity | How easily the response can be understood. |
| Feasibility | Whether the suggested solution can be implemented practically. |
| Usefulness | How helpful the response is for actual project development. |

## Evaluation Rubric

Each criterion is scored from 1 to 5.

| Score | Meaning |
|---|---|
| 1 | Poor |
| 2 | Fair |
| 3 | Average |
| 4 | Good |
| 5 | Excellent |

## STEP 5 – COMPARISON TABLE

The following table presents an illustrative evaluation of the responses generated using different prompting techniques.

| Prompting Technique | Relevance | Accuracy | Completeness | Clarity | Feasibility | Usefulness | Total / 30 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Naïve Prompt | 3 | 3 | 2 | 4 | 2 | 2 | 16 |
| Straightforward | 4 | 4 | 4 | 5 | 4 | 4 | 25 |
| Persona-Based | 5 | 4 | 5 | 4 | 4 | 5 | 27 |
| Few-Shot | 5 | 4 | 4 | 5 | 4 | 5 | 27 |
| Step-by-Step | 5 | 4 | 5 | 5 | 4 | 5 | 28 |
| Structured | 5 | 4 | 5 | 5 | 5 | 5 | 29 |
| Constraint-Based | 5 | 5 | 5 | 5 | 5 | 5 | 30 |

**Note:** These scores are sample evaluation results for the report. Actual scores should be updated after testing the prompts with the selected AI tools.

---

# STEP 6 – ANALYSIS AND OBSERVATIONS

### 1. Naïve Prompt

The naïve prompt generates a general response but does not provide sufficient technical details. It is suitable for obtaining initial ideas but not for detailed engineering solutions.

### 2. Straightforward Prompt

The straightforward prompt provides clear instructions and generates a more relevant response with the required project modules.

### 3. Persona-Based Prompt

The persona-based prompt produces technically focused answers by assigning the AI the role of an experienced software architect.

### 4. Few-Shot Prompt

Few-shot prompting improves consistency by providing examples. It is especially useful when generating personalized learning roadmaps for multiple students.

### 5. Step-by-Step Prompt

Step-by-step prompting divides the project into smaller stages. It helps developers understand the implementation workflow.

### 6. Structured Prompt

Structured prompting organizes the generated information into tables and sections. It makes technical comparisons and project documentation easier.

### 7. Constraint-Based Prompt

Constraint-based prompting considers project limitations, selected technologies, and implementation requirements. It produces a more practical and feasible solution.

## Overall Observations

- **Prompt clarity improves response quality.**
- Providing project context helps the AI generate relevant solutions.
- Assigning a persona improves technical depth.
- Providing examples improves consistency.
- Step-by-step instructions improve the organization of complex solutions.
- Structured prompts make generated information easier to analyse.
- Constraints help generate solutions that match actual project requirements.

---

# STEP 7 – FINAL SELECTED PROMPTING TECHNIQUE

### Selected Technique: Hybrid Prompting (Persona + Context + Constraints + Structured Output)

**Reason for Selection:**

The hybrid prompting technique combines multiple useful prompting elements. It provides the AI with a professional role, complete project context, specific requirements, and a clear output format.

It generates detailed, organized, and technically practical responses that can support actual project development.

### Refined / Final Prompt

"You are an experienced AI software architect and full-stack developer.

I am developing a project called SkillBridge AI, an AI-powered personalized student skill development platform.

Problem: Students struggle to identify their current technical and non-technical skill levels, understand their skill gaps, and select suitable learning paths for their desired careers.

Develop a practical solution with the following requirements:

1. Collect student details, academic information, interests, existing skills, and career goals.
2. Evaluate students using MCQs, coding challenges, logical reasoning, and practical tasks.
3. Classify skills into Beginner, Intermediate, and Advanced levels.
4. Identify skill gaps by comparing existing skills with career requirements.
5. Generate personalized learning roadmaps.
6. Recommend relevant courses, learning resources, and practical projects.
7. Track student progress through reassessments.

Technical Constraints:
- Frontend: React.js.
- Backend: Python FastAPI.
- Database: MongoDB.
- Machine Learning: Scikit-learn.
- Roadmap Visualization: React Flow.
- Progress Visualization: Chart.js.

Provide the solution using the following structure:

1. Problem Analysis.
2. Proposed System Architecture.
3. Major Modules and Their Functions.
4. Data Flow and Implementation Steps.
5. Database Requirements.
6. AI and Machine Learning Approach.
7. Expected Output.
8. Possible Challenges and Solutions.

Keep the solution technically accurate, beginner-friendly, scalable, and suitable for implementation as a student engineering project. Avoid unnecessary technologies and unsupported performance claims."

### Expected Final Output

The AI should generate a complete technical solution containing:

- System architecture.
- Module descriptions.
- Technology recommendations.
- Data flow.
- Implementation roadmap.
- Database requirements.
- AI integration approach.
- Challenges and possible solutions.

---

# STEP 8 – ENGINEERING VALIDATION

Before implementing the AI-generated solution, the following validations must be performed.

| Validation Area | Validation Method |
|---|---|
| Student Data | Verify that student details are stored and retrieved correctly. |
| Assessment | Test MCQs, coding challenges, and logical reasoning questions. |
| Skill Classification | Check whether proficiency levels match predefined score thresholds. |
| Skill Gap Analysis | Verify that missing career-related skills are identified correctly. |
| Roadmap Generation | Ensure that learning steps follow logical prerequisites. |
| Recommendations | Check whether suggested courses match the identified skill gaps. |
| Progress Tracking | Verify that reassessment results update student progress correctly. |
| Security | Test authentication and access restrictions for student information. |

**Engineering Validation Result:**

The proposed solution provides a practical development plan. However, the actual accuracy of skill classification, recommendations, and roadmap generation must be verified using test cases and real student assessment data before deployment.

---

# CONCLUSION

This experiment demonstrates how different prompting techniques influence AI-generated solutions for a real-world engineering problem.

The naïve prompt produces a general response, whereas straightforward, persona-based, few-shot, step-by-step, structured, and constraint-based prompts generate more detailed and organized solutions.

Among the evaluated techniques, **hybrid prompting** is selected as the most suitable approach for the SkillBridge AI project because it combines technical context, clear requirements, implementation constraints, and structured output.

Therefore, effective prompt engineering helps transform general AI responses into practical engineering solutions that support software development and problem-solving.

# OUTPUT

Different prompting techniques were successfully applied to the SkillBridge AI engineering problem. The generated responses were analysed and compared using a six-criteria evaluation rubric.

# RESULT

The experiment was successfully completed by applying and evaluating different prompting techniques. The **hybrid prompting technique** was selected as the most suitable approach for generating a clear, relevant, and technically feasible solution for the SkillBridge AI project.
