# Smart College Admission and Student Support Agent

An Agentic AI-powered college admission assistant designed to simplify
the admission journey for students and parents through personalized
guidance, reliable information retrieval, and coordinated AI agents.

## Project Information

-   **Project title:** An Agentic AI-Powered Smart College Admission and
    Student Support System
-   **Domain:** Education & Student Services
-   **Project theme:** Exploring the Power of Agentic AI with IBM Cloud
    Orchestrate
-   **GitHub repository:**
    https://github.com/Jayesh2890/IBM-AI-agent-Project-

## Problem Statement

Students and parents often find college admission procedures complicated
because information about courses, eligibility criteria, fees,
scholarships, required documents, and application deadlines is scattered
across multiple websites and documents. Educational institutions also
receive many repetitive admission enquiries, making timely and
personalized assistance difficult.

This project proposes an AI-powered student support system that brings
important admission guidance together in one place.

## Objectives

The system aims to:

-   Recommend courses and programmes based on academic qualifications,
    interests, career goals, and preferences.
-   Assess a student's eligibility against published college admission
    requirements.
-   Generate personalized admission document checklists and explain
    application requirements.
-   Retrieve information about fees, scholarships, financial assistance,
    eligibility criteria, and deadlines.
-   Help students organize application progress, document submissions,
    upcoming deadlines, and pending activities.

## Key Features and Agents

### 1. Course Discovery Agent

Collects student details such as qualifications, interests, preferred
subjects, career goals, and location preferences to recommend suitable
courses and programmes.

### 2. Eligibility Assessment Agent

Compares student-provided academic details---including marks, subjects,
and entrance examination scores---with published admission requirements
and explains the result.

### 3. Admission Document Assistant

Creates personalized document checklists, explains application
requirements, and helps students identify missing or pending documents.

### 4. Scholarship and Fee Assistance Agent

Retrieves information about college fee structures, government and
institutional scholarships, financial assistance, eligibility criteria,
and application deadlines.

### 5. Admission Tracking Agent

Helps students monitor application progress, document submissions,
upcoming deadlines, and pending admission activities.

## Proposed Solution and Architecture

The proposed solution uses a multi-agent architecture coordinated
through **IBM watsonx Orchestrate**. A main College Student Support
Agent delegates tasks to five specialized agents, each responsible for
one admission-support function.

The solution also proposes a **Retrieval-Augmented Generation (RAG)**
pipeline. It retrieves relevant information from trusted sources such as
official college websites, admission brochures, university guidelines,
fee structures, and scholarship portals. Retrieved information can then
be used by IBM Granite models to generate relevant, context-aware
responses.

A student-facing dashboard, proposed using **Streamlit or React**, can
present course recommendations, eligibility results, document
checklists, scholarship information, application status, and upcoming
deadlines.

### High-level workflow

1.  A student submits a question or provides academic and preference
    details.
2.  The main agent in IBM watsonx Orchestrate identifies the task and
    coordinates the relevant specialized agent.
3.  The specialized agent retrieves relevant institutional information
    through the RAG workflow and connected data sources.
4.  IBM Granite is used to understand the request and generate a
    response grounded in the retrieved information.
5.  The student receives guidance and can organize the next admission
    activities through the dashboard.

## Technology Stack

  -----------------------------------------------------------------------
  Technology                          Intended role
  ----------------------------------- -----------------------------------
  IBM watsonx Orchestrate             Build and coordinate the main agent
                                      and five specialized agents; manage
                                      task delegation and admission
                                      workflows.

  IBM Granite (for example,           Natural-language understanding,
  `ibm-granite-3.2-8b`)               reasoning, summarization, and
                                      personalized admission guidance.

  IBM Cloud                           Cloud infrastructure for hosting,
                                      document storage, student
                                      information management, and
                                      deployment.

  IBM watsonx.ai                      Granite model access and
                                      deployment, embedding generation,
                                      and AI governance.

  Retrieval-Augmented Generation      Retrieve relevant admission
  (RAG)                               information from trusted
                                      institutional sources to ground
                                      generated responses.

  Streamlit or React                  Proposed student-facing dashboard
                                      interface.
  -----------------------------------------------------------------------

## Role of Agentic AI

The system is designed to do more than provide generic chatbot answers.
The main agent coordinates specialized agents, delegates tasks, and
combines relevant results to support a student's admission journey.

The multi-agent approach is intended to:

-   Use student context such as qualifications, marks, subject
    preferences, career interests, and financial requirements.
-   Route requests to the appropriate specialized agent.
-   Retrieve relevant information from institutional sources before
    generating guidance.
-   Adapt recommendations when student details or admission information
    change.
-   Help students keep track of tasks and application progress.

## Future Scope

### 1. Integration with Multiple College Databases and Admission Portals

The system can be integrated with multiple college databases and
official admission portals to retrieve updated information about
courses, eligibility criteria, fee structures, scholarships, and
admission deadlines. This would allow students to compare institutions
and receive admission guidance through a single platform.

### 2. AI-Powered Voice Assistant and Multilingual Support

Voice-enabled interaction and support for multiple languages can improve
accessibility. Students and parents could interact in languages such as
English, Hindi, and Marathi, making the system more inclusive for users
from different linguistic backgrounds.

## Project Repository

GitHub:
[IBM-AI-agent-Project-](https://github.com/Jayesh2890/IBM-AI-agent-Project-)

## Important Note

Admission requirements, fees, scholarship conditions, and deadlines can
change. Responses should be grounded in current official institutional
sources. Students should verify important details with the relevant
college or admission authority before making application or payment
decisions.

------------------------------------------------------------------------

**Project:** An Agentic AI-Powered Smart College Admission and Student
Support System
