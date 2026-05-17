# Software Requirements Specification
## For Qyasi

Version 0.1  
Prepared by Yousef Marey  
Qyasi  
05/15/2026

## Table of Contents
<!-- TOC -->
* [1. Introduction](#1-introduction)
    * [1.1 Document Purpose](#11-document-purpose)
    * [1.2 Product Scope](#12-product-scope)
    * [1.3 Definitions, Acronyms, and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    * [1.4 References](#14-references)
    * [1.5 Document Overview](#15-document-overview)
* [2. Product Overview](#2-product-overview)
    * [2.1 Product Perspective](#21-product-perspective)
    * [2.2 Product Functions](#22-product-functions)
    * [2.3 Product Constraints](#23-product-constraints)
    * [2.4 User Characteristics](#24-user-characteristics)
    * [2.5 Assumptions and Dependencies](#25-assumptions-and-dependencies)
    * [2.6 Apportioning of Requirements](#26-apportioning-of-requirements)
* [3. Requirements](#3-requirements)
    * [3.1 External Interfaces](#31-external-interfaces)
    * [3.2 Functional](#32-functional)
    * [3.3 Quality of Service](#33-quality-of-service)
    * [3.4 Compliance](#34-compliance)
    * [3.5 Design and Implementation](#35-design-and-implementation)
    * [3.6 AI/ML](#36-aiml)
* [4. Verification](#4-verification)
* [5. Appendixes](#5-appendixes)
<!-- TOC -->

## Revision History

| Name | Date | Reason For Changes | Version |
|------|------|--------------------|---------|
|      |      |                    |         |
|      |      |                    |         |

## 1. Introduction
💬 _Provides an overview of the document and orients the reader to the system being specified._

➥ Briefly summarize the SRS’s purpose, product scope, intended audience, and how the document is organized. Do not include details here; reference the relevant sections instead.

### 1.1 Document Purpose
💬 _Clarifies why this SRS exists, what it contains, and who should use it._


The purpose of this document is that expectations of all stakeholders can be set similar. Any stakeholder has the ability to view this document, but it will mostly be used by the Engineering team.


### 1.2 Product Scope
💬 _Defines the software product’s purpose, boundaries, and relationship to business goals._

Qyasi App for Nutrition & Fitness is a native and web application designed & developed to allow users to accomplish their health goals. Users can track their progress through capturing their lifestyle and integrate nutritional games/challenges into their life. Accomplishments and interactions with the application will require minimal manual effort from the user.


### 1.3 Definitions, Acronyms, and Abbreviations
➥ Help readers understand specialized terms and notation by providing a glossary of domain terms, acronyms, and abbreviations used in the SRS.

💡 Tips:
- Include terms that impact interpretation of requirements (e.g., “user,” “tenant,” “near real-time”).
- Keep entries alphabetized and consistent across the document set.

| Term | Definition                                                                                                                   |
|------|------------------------------------------------------------------------------------------------------------------------------|
| API  | Application Programming Interface - A set of definitions and protocols for building and integrating application software     |
| SRS  | Software Requirements Specification - A document that describes the intended purpose, requirements, and nature of a software |
| UI   | User Interface - The visual part of computer application through which a user interacts with a software                      |

### 1.4 References
💬 _Lists external sources that are normative or informative for this SRS._

Informative References:

[Assessment of nutrition](https://pubmed.ncbi.nlm.nih.gov/31955740/)

[An App to Improve Eating Habits of Adolescents and Young Adults](https://pubmed.ncbi.nlm.nih.gov/30903746/)

[Perspectives and Preferences of Adult Smartphone Users Regarding Nutrition and Diet Apps](https://pubmed.ncbi.nlm.nih.gov/34328425/)


### 1.5 Document Overview
💬 _Brief guide to the structure of the SRS so readers can quickly find what they need._

➥ Summarize what each major section covers (Product Overview, Requirements, Verification, Appendixes), note any document conventions, and mention how updates and revision history are managed.

💡 Tips:
- Keep to 3–5 sentences focusing on navigation and conventions.

## 2. Product Overview
💬 _Provides background and context influencing the product’s requirements._

### 2.1 Product Perspective
💬 _Places the product within a larger ecosystem or lineage._

The Qyasi app is an enhancement of current nutritional & fitness applications by leveraging efficient Artifiical Intelligence techinques to an extreme. It uses RAG & AI tools, compromising multiple AI agents to develop your nutritional plan. It also leverages several studies on the success of nutritional & fitness applications, especially the [Challenge2Go Concept](https://pubmed.ncbi.nlm.nih.gov/34328425/) . It also specializes in both fitness and nutrition, in which we believe both aspects are most of the times tightly coupled. 

This product is owned by Yousef Marey and Dr. Rasha Eladawy as of May 15th, 2026. Equity Percentages are yet to be decided.


➥ Describe context and origin of the product, whether this is a new product, replacement, or member of a family. If part of a larger system, briefly explain relationships, external interfaces, and key dependencies. Include details on ownership, service level agreements (SLAs), and support models.

💡 Tips:
- Highlight upstream/downstream systems and ownership boundaries.
- A high-level context diagram may help to orient the reader.

### 2.2 Product Functions
💬 _High-level summary of what the product enables users or systems to do._

Functional Requirements include:
   - Allow Pre-defined / AI-generated questions to be asked to the user and answers to be stored in the database
   - Allow for capturing nutrtional details regarding food
   - Capture with Camera nutritional details of food
   - Allow User to record food via capture or prompting
   - Allow Users to see their health stats
   - Provide multiple challenges users can tackle
   - Have an education center in the app


### 2.3 Product Constraints
💬 _Defines contextual limitations or conditions shaping design and implementation._

➥ Describe constraints such as mandated interfaces, technology stacks, regulatory obligations, QoS baselines, hardware limitations, AI/ML model families, and organizational policies.

Go to later
Constraints:
   - Must implement a better constraints
💡 Tips:
- State constraints as verifiable "must" statements (e.g., “must use FIPS 140–3 validated crypto modules”).
- Distinguish external/internal and mandatory/preferred constraints.
- Avoid design decisions unless truly binding.

📝 Note:
Requirements (Section 3) defines verifiable system obligations—specific behaviors or qualities the system shall exhibit in order to satisfy limits described in this section.

### 2.4 User Characteristics
💬 _Defines the user groups and the attributes that affect requirements._

➥ Identify user classes, roles, and personas, noting expertise, access levels, frequency of use, accessibility needs, and goals.

Users are grouped into 3 groups:
1. Adult
2. Adolscent
3. Child
A parent will act on behalf of a child.
For Adult and Adolscent, we have female and male.

User Groups:
   - **Adult Male (above 16)**: Most people in this category would be an already healthy person trying to be healthier. Therefore, we should just provide common sense.
   - **Adult Female (above 16)**: Most people in this category would be slightly overweight and trying to lose weight and are pretty concious of what they eat.
   - **Teenage Male (between 12 and 16)**: These teenagers would like to compare themselves with their peers, they're active and they don't get easily hurt from comments from their peers
   - **Teenage Female (between 12 and 16)**: These teenagers may be very aware of their body, and a lot of them may have mild eating disorders. Be careful when dealing with these people.
   - **Children (above 6 and under 12 but parent acting on behalf)**: The parent would be interested in getting parental advice on what is best for their child's nutrition.


### 2.5 Assumptions and Dependencies
💬 _External assumed factors or conditions, as opposed to known facts, that the project relies on._

We assume the following:
   - Cloud-based LLMs models won't skyrocket overnight and won't be that big of a cost issue for us
   - Users will enter truthful information (realistic boundaries will be set eitherway)
   - Cloud-based costs for DB and Servers won't exceed 30% of budget
   - Corrective RAG would be something that is production-ready.
➥ List assumptions about environment, hardware, usage patterns, third-party components/services, and organizational support. List dependencies on external systems, libraries, or teams. For each, indicate potential impact if proven false.

💡 Tips:
- Link assumptions to risk register with owner and mitigation when available.

### 2.6 Apportioning of Requirements
💬 _Allocation of requirements across components or increments._

➥ Map major requirements to subsystems, services, or releases/iterations. Use a cross-reference table to show allocation and to clearly identify deferred requirements.

💡 Tips:
- Note unknown allocations explicitly and track as follow-ups.

## 3. Requirements
💬 _This section specifies **verifiable** requirements of the software product to enable design and testing._

➥ State requirements to a level of detail sufficient for design and verification. Use unique identifiers, consistent keywords (shall/should/may), and clear conditions. Describe inputs, processing in response, and outputs where applicable. Reference the relevant 2.3 Product Constraints that the requirement addresses.

📃 Template (applies to **all** requirements):
```markdown
- ID: REQ-FUNC-001-0
- Title: Authentication & Authorization
- Statement: As a User, I can login and signup for an account such that no one views my personal app state
- Acceptance Criteria: Security at Frontend / Backend / DB level 
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: Additional context. Links to related artifacts.
```

```markdown
- ID: REQ-FUNC-002-0
- Title: Capture Food
- Statement: As a User, I can point my camera at food and a square of the food will pop up because I need verification that food is recognized.
- Acceptance Criteria: See a square once camera pointed within reasonable time-frame
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: Additional context. Links to related artifacts.
```

```markdown
- ID: REQ-FUNC-003-0
- Title: Loading State for Capture Food
- Statement: As a User, I can click capture on the camera when food is recognized where a processing screen of the picture in the background is displayed because I need validation that something is happening in the background.
- Acceptance Criteria: See a loading spinner with food in the background. No delay between click capture and loading spinner and also no delay between loading data and loading spinner.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: Additional context. Links to related artifacts.
```

```markdown
- ID: REQ-FUNC-004-0
- Title: Load Capture Food Results
- Statement: As a User, once REQ-FUNC-003 has finished, I want to see accurate calorie count range of the food in picture, macros in food picture range, and micros range in order to allow the user to decide pessimism or optimisim or realistic. See exact macros and micros to be disucssed later
- Acceptance Criteria: Accurate calorie/macro/micro count tested in 5 distances and 10 foods with Dr. Rasha
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: Additional context. Links to related artifacts.
```

```markdown
- ID: REQ-PERF-001-0
- Title: Speed of REQ-FUNC-004
- Statement: As a User, it should take less than 10 seconds for REQ-FUNC-004 to load from the moment user clicks.
- Acceptance Criteria: Manual Testing with Timer
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: Additional context. Links to related artifacts.
```

```markdown
- ID: REQ-FUNC-005-0
- Title: Initial Onboard Goals
- Statement: As a User and once I signup, I should be led to an onboarding page with a list of pre-defined questions/prompts for the user
- Acceptance Criteria: Manual Testing with various user groups
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: Additional context. Links to related artifacts.
```

```markdown
- ID: REQ-FUNC-006-0
- Title: Allow for left-off on REQ-FUNC-005
- Statement: As a User, I want to continue where I left off once logging in because I may signout of inital onboarding
- Acceptance Criteria: Testing with different user groups and making sure previous answers stored for user and can be altered
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: Additional context. Links to related artifacts.
```

```markdown
- ID: REQ-FUNC-007-0
- Title: Overview After Initial Onboarding
- Statement: As a user and after the initial onboarding is complete, I want to use at most 3 clicks to view all of what Qyasi offers
- Acceptance Criteria: See all of what is offered by Qyasi with at most 3 clicks after onboarding
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: Additional context. Links to related artifacts.
```

```markdown
- ID: REQ-FUNC-008-0
- Title: Categorize on need for external help 
- Statement: As the system, I should be able to categorize from questions in REQ-FUNC-005 if external psychological / fitness / nutritional (basically from a doctor) help is needed and that you continue at your own risk if you decide to pay
- Acceptance Criteria: See all of what is offered by Qyasi with at most 3 clicks after onboarding
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-009-0
- Title: Questionaire logic
- Statement: As a user, I shall be able to go signout and continue where I left off in any questionaire
- Acceptance Criteria: All questionaires I am able to login and previous answers saved
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-010-0
- Title: Questionaire-ending screen
- Statement: As a user, I shall be able to see an overview of the questions and my answers and confirm that I want to submit the questionairre.
- Acceptance Criteria: Manual Testing of 3 different questionaires with 3 different answer sets in each one and confirm that questions and answers are available
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-011-0
- Title: Profitablity
- Statement: As a system, I should be able to divide requirements into paid-features and free-features.
- Acceptance Criteria: Manual Testing with a local Egyptian credit card and 4 attempts to get a paid feature for free
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-012-0
- Title: Food Recording
- Statement: As a user, I want to be able to record food by typing or taking a picture of food to allow for being more self-concious 
- Acceptance Criteria: Type 2 local foods, Type 3 global foods, take Picture of 4 global foods, and take picture of 5 local foods. All of them should provide accruate measuremnt of macros.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-013-0
- Title: Food Recording Usage Food Capturing
- Statement: As a system, I want to use the same module and interface for REQ-FUNC-002 to calculate calories/macros/micros and prompt the user to add item to food history because that will keep a list of foods to eat or eaten
- Acceptance Criteria: Manual Testing to see same interface and add calorie and macro history for the day to user if confirm prompt. Else, it should not add
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-014-0
- Title: Food History
- Statement: As a user, I want a location where food history of things eaten and to be eaten are seperated and kept for user
- Acceptance Criteria: Manual Testing when typing and prompt confirm whether eaten or to be eaten should add to respective criteria. For food, you can't take a picture of something already eaten, so you choose to be eaten.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```
```markdown
- ID: REQ-FUNC-015-0
- Title: Allow Transfer in Food History
- Statement: As a user, I want to transfer foods between "to be eaten" and "eaten" because I might make a mistake in selecting
- Acceptance Criteria: Manual Testing to see foods in their respective parts and calorie/macros should be adjusted
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```
```markdown
- ID: REQ-FUNC-016-0
- Title: Allow Delete in Food History
- Statement: As a user, I want to be able to delete a food in case I added it by mistake and I haven't ate it or do plan on eating it and confirmed one.
- Acceptance Criteria: Manual Testing to see foods in their respective parts and calorie/macros should be adjusted
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-017-0
- Title: Add & Adjust Time of eaten in food history
- Statement: As a user, I have to add the time I ate a particular food and I should be able to update it in the future if I made a mistake
- Acceptance Criteria: Manual Testing to see foods in their respective parts and calorie/macros should be adjusted
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-018-0
- Title: Overview of Food History
- Statement: As a system, I should have a criteria for overview as the user might not fill the food history day by day
- Acceptance Criteria: If criteria (either deterministic defined by Dr. Rasha or AI-based) is satisifed then respective stats should be made.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-019-0
- Title: Health Stats
- Statement: As a system, I should push notification to the user every 30 days to do an inbody (or something similar) free at one of our partner locations in order for REQ-FUNC-020
- Acceptance Criteria: **Automatic** Testing from cloud-based services should result in sending the same notification every 30 days. After 29 days and 23 hours, no notification should be sent. Within 30 days and 30 days + 2 hours, a notification should be sent
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-020-0
- Title: Import Health Stats
- Statement: As a system, I should be able to import a PDF from our partners that do inbody (or something similar decided by Dr. Rasha) and the user should be able to upload it because it allows keeping track of history
- Acceptance Criteria: Manual Testing where importing a particular PDF results in health stats to be updated. The health stats as of right now are tightly coupled with this feature and I don't know what I am dealing with.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-021-0
- Title: User Configuration
- Statement: As a user, I want to configure the app to suit my lifestyle because my lifestyle may change over time
- Acceptance Criteria: Lifestyle is a broad word, the only thing that I can think of is waking and sleeping hours. Go back to this later
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-022-0
- Title: World Selection
- Statement: As a user, I want to select M worlds from a set of N worlds open to me where M < N after onboarding questionaire is complete
- Acceptance Criteria: There should be 0 to M worlds in-progress only after the user finished the onboarding questionaire. If the user did not finish the onboarding questionairre, the user should not be able to select worlds in frontend/backend/DB level
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-023-0
- Title: Challenge Division
- Statement: As a user, I want to see 2 columns of challenges that are user-specific and general pre-defined challenges because these 2 challenges have different characteristics
- Acceptance Criteria: A DB should differnetiate between user-specific and pre-defined. User should be able to see difference
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-024-0
- Title: Challenge Characterstics - 1.0
- Statement: As the system, a challenge should have a start date and a duration
- Acceptance Criteria: Start date is today and duration is defined in AI or pre-defined
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-024-0
- Title: Challenge Characterstics - 2.0
- Statement: As the system, a pre-defined challenge should have the following on the screen: WHAT, WHY, HOW
- Acceptance Criteria: Manual Testing and see WHAT, WHY, HOW
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-025-0
- Title: Challenge Characterstics - 2.1
- Statement: As a system, the WHAT & WHY has to be static text from a database.
- Acceptance Criteria: Manual Testing
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-026-0
- Title: Challenge Characterstics - 2.2
- Statement: As a system, the HOW should be dynamic and defined with specialized diagrams discussed later as each challenge is done differently (don't let the sugar mountain increase in attidude or recording from the Food Recording Requirement).
- Acceptance Criteria: Testing of each HOW is different and is postponed to a later version of this document.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-027-0
- Title: Challenge Characterstics - 2.3
- Statement: As the system, every pre-defined challenge is marked as recordable because it will make it easier to mark if complete or incomplete challenge.
- Acceptance Criteria: Automatic Testing Each pre-defined challenge (defined later)
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-028-0
- Title: Challenge Characterstics - 2.4
- Statement: As the system, recording of a challenge will start at M time intervals and the user is allowed to record between time M and time M + N (where N is a time offset and M is an interval length)
- Acceptance Criteria: Automatic Testing Each pre-defined challenge (defined later)
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-029-0
- Title: Challenge Characterstics - 2.5
- Statement: As the system, recording is the HOW and done differently with each pre-defined challenge. *There should not be external depenedicies in any challenge
- Acceptance Criteria: Automatic Testing Each pre-defined challenge (defined later)
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-042-0
- Title: Challenge Characterstics - 2.6
- Statement: As the system, if the user does not record in REQ-FUNC-028, then the challenge should be stopped and the option to redo must occur
- Acceptance Criteria: Automatic Testing Each pre-defined challenge (defined later)
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-030-0
- Title: Challenge Characterstics - 3.0
- Statement: As the system, AI-based challenges should be displayed not after the general questionairres (the first one after auth and the second one for pre-defined) but after a list of questions gotten from AI because Dr. Rasha already covered essential aspects with human questions.
- Acceptance Criteria: Automatic Testing Each pre-defined challenge (defined later)
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-031-0
- Title: Challenge Characterstics - 3.1
- Statement: As the system, questions (REQ-FUNC-030) for AI-based challenges should be shown one-by-one and processed one by one because future questions depend on previous questions
- Acceptance Criteria: One question is shown at a time and no **lack of common sense** questions exist (don't ask if I sleep more than 5 hours continously if I sleep 4 hours only)
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-032-0
- Title: Challenge Characterstics - 3.2
- Statement: As the system, questionaires for unlocking the AI-based challenges should have a limit of N amount of questions to be asked to the user.
- Acceptance Criteria: State of questions and how many questions to ask left are sent to the AI Agent
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-033-0
- Title: Challenge Characterstics - 3.3
- Statement: As the system, questionaires for unlocking the AI-based challenges shall respect an interface for question asking because AI should be declartive and not imperative.
- Acceptance Criteria: All interfaces are tested and can be outputted from AI
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-034-0
- Title: Challenge Characterstics - 3.4
- Statement: As the system, AI-based challenges shall be composed of WHAT, WHY, and HOW in order for users to understand what is the challenge, why am I doing the challenge, and how to do the challenge
- Acceptance Criteria: There is no challenge where there isn't a WHAT, WHY, nor HOW
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-035-0
- Title: Challenge Characterstics - 3.5
- Statement: As the user, WHAT and WHY will be typed from AI and sent statically as is because simplifcation is key.
- Acceptance Criteria: No bugs reported in the WHAT and WHY section.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-036-0
- Title: Challenge Characterstics - 3.6
- Statement: As the AI Agent, I will be aware of the user's profile and questions and users'answers to questions to make the best personal challenges fro him.
- Acceptance Criteria: Usage of LangSmith to see prompts
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```


```markdown
- ID: REQ-FUNC-037-0
- Title: Challenge Characterstics - 3.7
- Statement: As the AI Agent, I will respect an interface for recording user progress depending on the HOW of a challenge
- Acceptance Criteria: No bugs found in the HOW section
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-038-0
- Title: Challenge Characterstics - 3.8
- Statement: As the system, the challenge should be marked as the MAX number of points from 1 (easiest & least beneficial) to 10 (hardest & most beneficial) in order to implement a score board regarding points
- Acceptance Criteria: Every challenge must have a MAX points number in the DB/backend/frontend
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-040-0
- Title: Completion Challenge Score
- Statement: As a user, once a challenge is marked as complete and success, a number between 1 and challenge's score is added to the user's current score
- Acceptance Criteria: On success in a challenge, a number between 1 and challenge's points is added to user's points. On failure, nothing is added to the user's current score
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-041-0
- Title: Ability to re-do challenge
- Statement: As a user, I can re-do a challenge because maybe to get a higher score or just for fun
- Acceptance Criteria: A challenge can be started even if the challenge was completed by the same user
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-043-0
- Title: Highest Score in Challenge
- Statement: As the system, I will only add the highest score for a given challenge to the user's score
- Acceptance Criteria: Complete the same challenge more than once and make sure that only the highest score is added.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-044-0
- Title: Ability to Cancel Challenge
- Statement: As a user, I want the ability to cancel a challenge in-progress and nothing will be added to score
- Acceptance Criteria: A user's state does not include the challenge anymore and nothing is added to the score
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-045-0
- Title: Education Center
- Statement: As a user, I want an optional school where lessons opened up based on scores of challenges.
- Acceptance Criteria: A lesson depends on the challenges completed and their respective scores
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-046-0
- Title: Lesson Open
- Statement: As the system, I want each lesson to open up based on N PRE-DEFINED challenge completed + their respective scores. 
- Acceptance Criteria: A lesson depends on the challenges completed and their respective scores
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: A higher-order function that returns a function would be something to look into
```

```markdown
- ID: REQ-FUNC-047-0
- Title: Lesson Conceptually Coupled
- Statement: As the system, I want each lesson to be conceptually tightly coupled to their respective challenge.
- Acceptance Criteria: Dr. Rasha will state if the challenge/s is/are related to the lesson or not
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-048-0
- Title: Format of Lesson
- Statement: As the user, I want the format of the lesson to be an article written in a markdown format.
- Acceptance Criteria: Make sure their are headings and subheadings
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-049-0
- Title: Length of Lesson
- Statement: As the user, the reading time for the length of a lesson should not exceed M minutes of average reading time.
- Acceptance Criteria: Manual Inspection & Common Sense would be good enough
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-050-0
- Title: PDF Format
- Statement: As the user, I want to be able to convert a lesson to a PDF format because I may want to print.
- Acceptance Criteria: Manual Inspection & Common Sense would be good enough
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-051-0
- Title: End Of Challenge - 1
- Statement: As the system, I want to prompt the user N reflective questions AFTER the challenge is completed and a score is given.
- Acceptance Criteria: Make sure a score is given before answers to reflective questions
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-052-0
- Title: End Of Challenge - 2
- Statement: As the system, I want the reflective questions to be AI-based and one-by-one
- Acceptance Criteria: Make sure it's not the same each time?
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-053-0
- Title: End Of Challenge - 3
- Statement: As the system, I want the reflective questions to be optional and that a VALID answer would increase their score by N points in all challenges
- Acceptance Criteria: Make a list of valid and invalid answers. Valid answers for all chosen challenges should increase the score by N and invalid answers should not increase score
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-054-0
- Title: End Of Challenge - 4
- Statement: As a user, if I enter an invalid answer for the reflective question, say "dasfadsgas", then I should be prompted to try again or skip.
- Acceptance Criteria: Make sure trying again N times invalid and last one valid should increase score.
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-055-0
- Title: End Of Challenge - 5
- Statement: As the system, if the user enters an invalid answer N times, a modal should open "sorry, maximum attempts allowed"
- Acceptance Criteria: Make sure trying that the user cannot respond to the questions after N invalid answers 
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```
```markdown
- ID: REQ-FUNC-056-0
- Title: Food Database
- Statement: As the system, the food database starts off empty for the entire app for everyone because will be added.
- Acceptance Criteria: Database should be empty before first customer uses food capturing
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-057-0
- Title: Food Database Fetching
- Statement: As the system, I will fetch from the food database using semantic search where if no food fetched, then we look up from normal LLM and add that to the LLM for future use. Else, we return the fetched data from the database
- Acceptance Criteria: Fetching data from non-existant food in DB should add to the DB. Fetching if already in DB should not do an LLM call to OpenAI or whatever provider
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```

```markdown
- ID: REQ-FUNC-058-0
- Title: Web Subset
- Statement: As a user, I can use the web version which has a subset of features from the native application
- Acceptance Criteria: Force myself to access native features on the web, and it should not work
- Verification Method: Test | Analysis | Inspection | Demonstration | Other
- More Information: We need to refer on how we can tackle that actually?
```


Requirement ID schema and traceability:
- ID format: REQ-[AREA]-[NNN]-[VER] (optional -[VER] if versioned), where AREA ∈ {FUNC, INT, PERF, SEC, REL, AVAIL, OBS, COMP, INST, BUILD, DIST, MAINT, REUSE, PORT, COST, DEAD, POC, CM, ML}.
- Uniqueness: IDs must be unique and immutable; changes increment -[VER] and are recorded in Revision History.
- Traceability: Each test artifact may reference the requirement ID.

💡 Tips:
- Make each requirement testable and unambiguous, using standard metrics and avoiding vague terms (e.g., “user-friendly,” “fast”).

### 3.1 External Interfaces
💬 _Specifies all external inputs and outputs, covering both required and provided interfaces._

➥ Provide interface definitions sufficient for implementation and test.

💡 Tips:
- Use interface control documents or schemas where appropriate and reference them here.

#### 3.1.1 User Interfaces
💬 _Describes how users interact with the system at a logical level._

➥ Define UI elements, flows, and standards to be followed (style guides, accessibility guidelines). Include layout constraints, common controls (e.g., help, search), keyboard shortcuts, error/empty-state behavior, and localization. Keep visual designs in a separate UI specification and reference them.

💡 Tips:
- Reference accessibility standards (e.g., WCAG) and platform-specific guidelines.
- Consider organizing into subcategories for clarity: Usability/Accessibility (inputs/outputs and dialogs to fit user abstractions, abilities, and expectations), and Convenience.

#### 3.1.2 Hardware Interfaces
💬 _Details interactions with physical devices and platforms._

➥ Specify (un)supported device types, data/control signals, electrical or mechanical characteristics if relevant, and communication protocols. Include timing, throughput, and reliability expectations.

💡 Tips:
- Reference applicable hardware specs and certification requirements.

#### 3.1.3 Software Interfaces
💬 _Defines integrations with other software components and services._

➥ List connected systems (name and version), required or provided services/APIs, data items/messages exchanged, communication styles/protocols, and limit/error/timeout semantics. Identify shared data and ownership.

💡 Tips:
- Capture versioning and backward compatibility policies.
- Define authentication/authorization expectations for each integration.

### 3.2 Functional
💬 _Specifies the externally observable behaviors and functions the software shall provide._

➥ Organize functional requirements by feature, use case, or service. For each, describe triggers/inputs, processing/logic (at a black-box level), outputs, and error conditions. For AI behaviors, define determinism bounds (e.g., temperature), refusal criteria, safety rules, and human review points.

💡 Tips:
- Include edge cases and negative scenarios for completeness.
- For AI features, include fallback behaviors and thresholds for abstention.

### 3.3 Quality of Service
💬 _Quality attributes that constrain or qualify functional behavior._

➥ Use specific metrics, ranges, and conditions.

💡 Tips:
- When a quality applies only to a subset of functions, reference the related requirement IDs.
- Provide rationale when targets cut across functions to aid trade-off decisions.

#### 3.3.1 Performance
💬 _Response time, throughput, and resource usage expectations._

➥ Specify timing relationships, peak/steady-state loads, and performance targets under expected conditions. Include measurement methods, environments, and acceptance thresholds. Note any real-time constraints.

💡 Tips:
- Include scalability targets and capacity planning assumptions.
- Consider organizing into subcategories for clarity: Time (latency, throughput, etc.) and Space (memory, storage, bandwidth, etc.).

#### 3.3.2 Security
💬 _Defines the protection of data, identities, and operations._

➥ Define authentication, authorization, data protection (in transit/at rest), auditing, and privacy requirements. Address abuse/misuse and external attacks (e.g., injection, data exfiltration, or service compromise), and include secure defaults and incident response requirements.

💡 Tips:
- Distinguish mandatory controls vs. recommended practices.
- Consider organizing into subcategories for clarity: Safety (harmful external outcomes), Confidentiality (disclose data to unauthorized parties), Privacy (private data disclosed without consent), Integrity (data modified without authorization), and Availability (authorized data or resources made available when requested).

📝 Note:
Place generic security controls here (3.3.2), and cross-reference from supported controls as necessary:
- Use 3.1 External Interfaces for interface-level validation and secure protocols.
- Use 3.4 Compliance for regulatory/contractual obligations and audit evidence.
- Use 3.6 AI/ML for model-specific runtime protections and data governance.

#### 3.3.3 Reliability
💬 _Ability to consistently perform as specified._

➥ Specify reliability metrics and techniques (e.g., MTBF, error budgets, retry/backoff, idempotency, redundancy). Define conditions under which reliability is assessed and any failover behaviors. Define graceful degradation (e.g., fallback components, cached results, AI/ML deterministic heuristics), timeout/abstain policies, and rollback to previous versions.

#### 3.3.4 Availability
💬 _System uptime and readiness to deliver service._

➥ Define availability targets, maintenance windows, and mechanisms like checkpointing, recovery, and restart. Include geographical/zone redundancy if applicable.

💡 Tips:
- Express availability in terms meaningful to users (e.g., downtime per month) and tie to SLAs/SLOs.
- Capture scale-out/in behavior affecting availability (e.g., max failover time, quorum constraints).

#### 3.3.5 Observability
💬 _Ability to understand system state and behavior in production through telemetry._

➥ Define requirements for logs, metrics, traces, and profiling: events/fields, cardinality limits, sampling, retention, and privacy/PII handling in telemetry. Specify standard labels (e.g., service, version, tenant), correlation/trace IDs propagation, and redaction policies. State SLO-aligned alert rules, dashboards, and ownership.

💡 Tips:
- Avoid maintenance-process details (keep runbooks and on-call policies in 3.5.4 Maintainability).

### 3.4 Compliance
💬 _Requirements derived to satisfy external standards, regulations, or contracts._

➥ Specify mandated formats, naming conventions, accounting procedures, provider/user rights and agreements, licensing agreements, audit tracing, records retention, and reporting. For each compliance item, reference 2.3 Product Constraints if applicable, or cite the authoritative source directly.

### 3.5 Design and Implementation
💬 _Constraints or mandates affecting how the solution is designed, deployed, and maintained._

#### 3.5.1 Installation
💬 _Ensures the software runs smoothly in its target environments._

➥ Define (un)supported platforms/environments, prerequisites, installation methods, environment configuration (e.g., env vars, secrets), and rollback/uninstall procedures.

💡 Tips:
- Detail automation expectations (e.g., IaC, installer scripts, container images).
- Keep scaling mechanics (topology, multi-region) in 3.5.3 Distribution; keep scaling targets in 3.3 QoS.

#### 3.5.2 Build and Delivery
💬 _Defines the controls for building, packaging, and delivering software artifacts to ensure integrity, traceability, and reproducibility._

➥ Define how source code is transformed into deployable artifacts and moved through environments. Describe expectations for build reproducibility, dependency management, licensing, configuration management, artifact verification, and release promotion.

💡 Tips:
- Cross-reference 3.5.1 Installation and 3.5.10 Change Management for environment setup, versioning, and release traceability.
- Avoid operational topology details (those belong in 3.5.3 Distribution).

#### 3.5.3 Distribution
💬 _Addresses geographically or organizationally distributed deployments, data, and devices._

➥ Specify deployment topologies, component and data distribution/replication approaches and scale-out runbooks, and constraints imposed by organizational or network structure.

#### 3.5.4 Maintainability
💬 _Attributes that make the software easier to modify, fix, and evolve._

➥ Define expectations for modularity, code complexity, interfaces, coding standards, developer oriented observability, documentation, software delivery performance, and technical debt management.

#### 3.5.5 Reusability
💬 _Encourages leveraging components across products or contexts when appropriate._

➥ Identify components intended for reuse and any constraints on their dependencies or technology choices. Specify modularization, API stability, packaging, and documentation to enable reuse.

#### 3.5.6 Portability
💬 _Ability to run on multiple platforms or environments with minimal changes._

➥ Specify (un)supported operating systems, hardware architectures, cloud providers, or container runtimes. Define abstraction layers, configuration policies, and externalization of environment-specific settings.

#### 3.5.7 Cost
💬 _Financial considerations or cost targets._

➥ State budgetary limits, cost-per-transaction targets, licensing constraints, or cloud spend envelopes that influence design decisions.

💡 Tips:
- Keep costs high-level unless contractually defined.
- Link to a cost model or TCO assumptions where available.
- Note variable vs. fixed cost expectations impacting scaling strategies.

#### 3.5.8 Deadline
💬 _Schedule expectations that affect scope and prioritization._

➥ Specify key milestones, delivery dates, or phases/increments. Indicate dependencies between milestones and required readiness criteria.

💡 Tips:
- Use deadlines to guide apportioning of requirements (Section 2.6).

#### 3.5.9 Proof of Concept
💬 _Validates feasibility and de-risks critical assumptions before full-scale delivery._

➥ Define the objectives, scope, success criteria, and timebox for any POCs. Describe what will be validated (technical, usability, performance) and how results will influence requirements or design.

💡 Tips:
- Keep POCs narrowly focused and measurable. Focus on validation goals, not implementation details.

#### 3.5.10 Change Management
💬 _Controls how changes are introduced and communicated._

➥ Define change categories (breaking, additive, bugfix), approval workflow, and required artifacts (changelogs, evaluation summaries, migration guides, release notes). Specify backward/forward compatibility guarantees, client communication plans, deprecation timelines, and rollout/rollback procedures.

### 3.6 AI/ML
💬 _This section defines requirements unique to systems incorporating machine learning or data-driven components at their core. These requirements complement functional, quality, and design aspects in preceding sections but address ML-specific lifecycle, data, and ethical considerations._

#### 3.6.1 Model Specification
💬 _Defines what each model is intended to do and the measurable criteria for acceptable performance._

➥ Describe model(s) purpose, scope, expected behavior, key inputs and outputs, and measurable performance objectives. Note any validation datasets, benchmarks, or versioning practices used to ensure reproducibility.

💡 Tips:
- Distinguish baseline targets from aspirational improvements and define acceptable tolerance for drift.

#### 3.6.2 Data Management
💬 _Ensures integrity, traceability, and ethical lifecycle of data used in model training, validation, and operation._

➥ Specify dataset origin, ownership, consent conditions; labeling processes and quality controls; data lineage, versioning, and reproducibility (training → validation → inference); storage, access controls, and anonymization/pseudonymization standards; handling of missing, synthetic, or augmented data.

#### 3.6.3 Guardrails
💬 _Ensure that the AI system operates safely, predictably, and within approved boundaries._

➥ Specify how the system validates inputs, filters or constrains outputs, and limits available actions to prevent harm, misuse, or unintended consequences. Include mechanisms to detect and respond to malicious inputs or unsafe operational conditions.

💡 Tips:
- Treat “guardrails” across input, output, and action layers.
- Define escalation, logging, and rollback procedures when safety constraints are triggered.
- Cross-reference 3.3.2 Security for system-level protections and 3.6.4 Ethics for normative expectations.

#### 3.6.4 Ethics
💬 _Addresses fairness, transparency, and accountability in model behavior and outcomes._

➥ Define how ethical considerations will be identified, measured, and managed throughout development and operation. Include fairness objectives, explainability expectations, and documentation or review requirements.

💡 Tips:
- Use fairness metrics appropriate to context (e.g., demographic parity, equal opportunity).
- Consider organizing into subcategories for clarity: Fairness (societal bias in outcomes), Interpretability (can inspect the model and understand outputs), and Explainability (can explain an output for a given input).
- Coordinate with 3.6.3 Guardrails for enforcement mechanisms and 3.6.5 Human-in-the-Loop for human oversight.

#### 3.6.5 Human-in-the-Loop
💬 _Specifies the role of human oversight in decisions influenced or made by machine learning models._

➥ Describe where and how human review, approval, or intervention is required. Clarify review latency or throughput expectations, escalation paths, feedback mechanisms, traceability, and auditability of human actions.

💡 Tips:
- Link to applicable roles defined in 2.4 User Characteristics.

#### 3.6.6 Model Lifecycle and Operations
💬 _Defines requirements for deploying, monitoring, retraining, and retiring models in production._

➥ Outline how models transition from development to production, how their performance and data quality are monitored, and how retraining or rollback is triggered and managed. Include expectations for versioning and archival.

## 4. Verification
💬 _Describes how each requirement will be verified to provide objective evidence of compliance._

➥ Outline verification methods (test, canary metrics, analysis, inspection, demonstration) and test evidence preferably in a matrix paralleling Section 3. Consider adding environment details, tools, and test data requirements.

| Requirement ID | Verification Method | Test/Artifact Link | Status | Evidence           |
|----------------|---------------------|--------------------|--------|--------------------|
| REQ-FUNC-001   | test                | tests/UC01.md      | Passed | reports/tuc01.html |
| REQ-SEC-003    | analysis            | threat-model.md    | WIP    |                    |

💡 Tips:
- Include both positive and negative tests and include non-functional verification (performance, security, reliability).
- Verification artifacts may be versioned and linked to CI/CD.
- For AI, reference Model Cards and track eval datasets’ versions and ensure reproducibility of results.

## 5. Appendixes
💬 _Optional supporting material that aids understanding without being normative._

➥ Include glossaries, data dictionaries, models/diagrams, sample datasets, or change-impact analyses that support the main sections. Reference rather than duplicate content when possible.

💡 Tips:
- Keep appendixes organized and referenced from the main text.
