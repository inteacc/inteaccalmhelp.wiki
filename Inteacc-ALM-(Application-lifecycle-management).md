
Inteacc ALM helps software companies, integrators, project managers, and IT functions of companies implementing software projects. It is used to manage the applications' whole life cycle starting from the Core business process through detailed user requirements, management of tasks related to design, development, risks, and project management processes to the user acceptance test and go-live of the project within a single and integrated software where all actors from business process experts, software architects and developers, project managers, and key users collaborate in real-time.


<img width="1359" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/750ee059-680c-4e95-8025-879c64a91a09">

## Key elements managed in Inteacc ALM

1. [Business core model and hierarchy of sub-processes](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#10-business-core-model)
1. [Project, scope, resources, and plan overview](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#20-project-plan-overview)
1. [Requirements analysis of projects](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#30-requirements-analysis)
1. [Functional and technical specifications](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#40-specifications)
1. [Tasks and sub-tasks creation and management based on the gap analysis](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#50-task-and-sub-task)
1. [Sprint planning and task tracking](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#60-sprint-planning-and-task-tracking) 
1. [UAT test scripts, planning, and execution of UAT with documentation](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#70-uat-test-scripts-planning-and-execution-of-uat-with-documentation)
1. [Risk management throughout the project](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#80-risk-management)
1. [Post-implementation supports](https://github.com/inteacc/inteaccalmhelp/wiki/Inteacc-ALM-(Application-lifecycle-management)#90-post-implementation-supports)

<br/>

## 1.0 Business core model
The core model of the business process drives the business operating process and internal control to ensure the business is operated efficiently and cost-effectively. The core model is defined in the hierarchy of processes and sub-processes. In Inteacc ALM, business process specification is defined at L4 within the hierarchy. e.g.

<img width="1211" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/b8a1ffb8-fa95-423a-a3c2-a6e0bbb8e291">
<br/>
<br/>
At the business core model level, test case templates are also defined which is used to automatically generate test scripts for the UAT in different projects.

<img width="1789" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/41d1357a-0739-4e2a-aedf-761045422872">

The test case templates contain all the recommended steps for each of the tests with necessary instructions and screenshots from the template. These instructions and screen-shots are to be useful to the UAT user in test execution.
<br/>
<br/>
## 2.0 Project, scope, resources and plan overview

The plan overview is visually movable and the bar of the Gantt chart can be resized visually. If the user has access privileges, such changes are automatically saved.

<img width="1764" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/1b999d81-6e1b-43b9-a5ab-eb6597d7089c">

Moreover, this overview plan controls different task activities within the ALM software and generates coloured alerts to the assignee and project management teams.

### Scope
Define project scope - software modules, business process, company or geographies etc.

The Project objectives, scope tab can be used to document and share the objective of the project and brief description. Descripbe the project scope.

<img width="1365" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/53d0ddcc-a7d5-4a45-8a69-59ba2641120b">
<br/>
<br/>

Define the application modules included as part of the priject scope.

<img width="1057" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/bb2042fb-8374-449c-ae05-7fb0dc20e745">


### Resources
You can create and maintain resource persons by work stream and by organization/company e.g. Software editor, vendor, customer and implementor etc. User groups like developers, project managers, software architects, business process owner, SME etc.


<img width="1164" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/26709210-54fe-4202-9ec1-48a0f00bd790">


Resourcepersons are created without reference to any project as one resource person can be involved in multiple projects at the same time or in future. Thus, the Inteacc ALM software gives you option to optimize resource usage across different projects too.

### Process owners
Define business process owners for different business processes e.g. Order to cash, procure to pay, account to report. etc. 

<img width="1534" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/5db2e58d-6b5d-4b13-b03d-6a8fc86c5d25">


You may also use the option to define process leads for different sub-processes, this may apply to any large organization with complex processes or any sub-processes that require specific expertise.


### Project documents repository
The option to upload and view the project documents within the Inteacc ALM system, e.g. project charter, meeting minutes, etc.

<img width="1365" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/7e6920a2-cff4-4821-9c53-6ee3626e332f">

You can upload, view, and download all the valuable documents for reusing them anytime and from anywhere. This is of course controlled by user access security.

## 3.0 Requirements analysis

During requirement analysis, which is done typically through workshops, the team walks through the business process defined by the software editor which is the core of the business application being developed. Through an in-depth review of the business process of the client company and comparing the business process model defined and followed by the software editor, the gaps are identified for the next steps.

The requirement analysis is done at L4 of the Core model.
 
<img width="1746" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/2cc64c90-6231-4ad3-8bdb-ea4b548fee94">

One L4 business process may have one or multiple requirements. During the requirement analysis, it is not mandatory to consider whether it is already existing or not. Within the business process L4, create all the business requirements the client company may have.

## 4.0 Specifications
Write detailed requirements within the requirements screen with examples, if needed:

<img width="1622" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/4268083f-bbef-425a-b0c1-828b402e323c">

You can also upload related documents for additional information

In the requirement screen, you will find a tab "Specifications" where you can write the technical and functional specifications.

Moreover, you will have visibility on the tasks, UAT scripts, and UAT execution visible within the requirement screen that is related to the requirement.

## 5.0 Task and sub-task
If you select the "Requirement" tab of the screen "Requirements", you will find the option to select tasks.

<img width="1758" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/091dc72e-6e76-49e2-923a-a356cb6d6fda">

 
Each of the business requirements may have one or many tasks of different types e.g. Tasks related to customization/development of the software, Configuration, SIT, training, UAT, etc.

Tasks are assigned to persons responsible for easy and transparent tracking and follow-ups.

The status of sub-tasks directly updates the status of the main tasks automatically.

When a task is assigned to any resource person, the Inteacc ALM system automatically sends an email to the person being assigned with the task and info on the task including a direct link to the task.


## 6.0 Sprint planning and task tracking
To support the agile methodology of project management or even a mix of agile and waterfall methodologies, you will find all the necessary tools and functionalities you need.

The project manager will have access to create and maintain different sprints, the duration of each sprint is user-definable and dynamic.

Once the sprint is created and not in the past, it is available for planning. Plan one or many tasks for a sprint with just a mouse click.

<img width="1796" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/6048e171-7a0c-4bfb-9884-0b753c0827e6">


## 7.0 UAT test scripts, planning, and execution of UAT with documentation
Each business process L4 has the option to define the UAT "test script template" that is reused in different projects. The test scripts generated from the template can be modified to suit the specific clients/project needs. Thus it can save a lot of time in generating the test scripts.

Once the test scripts are generated, it is assigned to the resource persons i.e. business participants to the project to conduct tests.

Test script:
The test scripts can have instructions step by step with respective screens of the application so that the tester can easily follow.

You can generate test scripts from scratch or generate from the test case scripts that you may have defined at the Business process level. Here is from where and how you can generate test scripts from the test script templates:

<img width="2047" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/ef79e8e7-7320-4a2c-9719-19e2510457d4">

Select as you like to generate test scripts for execution management.

The generated or created test scripts may have step-by-step instructions for the user who is testing. The screenshots may help users understand where to go and what it looks like. Example below:

<img width="1700" alt="image" src="https://github.com/inteacc/inteaccalmhelp/assets/96451852/45068ce5-6d3c-4fcd-8810-2dcf43a58835">


Test execution:
The test execution can be documented with respective screenshots of the tests so that the test can give a transparent view of what has been done and the outcome. Therefore, this is also auditable by the auditors or software quality team.

## 8.0 Risk management
The Intacc ALM has options to register different risks being identified from time to time. Such risks can be classified, prioritized, and assigned to persons with mitigation and contingency plans.

These risks assigned to persons can be managed and tracked by the progress/status.


 
<h4>Risk Matrix Example:</h3>

Probability / Impact | Low Impact | Medium Impact | High Impact
-- | -- | -- | --
Low Probability | Low Risk | Medium Risk | High Risk
Medium Probability | Medium Risk | High Risk | Very High Risk
High Probability | High Risk | Very High Risk | Extreme Risk

<p>In this example:</p><ul><li><strong>Low Risk</strong> corresponds to a combination of low probability and low impact.</li><li><strong>Medium Risk</strong> corresponds to either a medium probability and low impact or a low probability and medium impact.</li><li><strong>High Risk</strong> corresponds to a combination of high probability and low impact, low probability and high impact, or medium probability and medium impact.</li><li><strong>Very High Risk</strong> corresponds to either a high probability and medium impact or medium probability and high impact.</li><li><strong>Extreme Risk</strong> corresponds to a combination of high probability and high impact.</li></ul><p>Here's a breakdown of the linkage:</p><ol><li><p><strong>Probability:</strong></p><ul><li>Low Probability: Lower likelihood of the risk event occurring.</li><li>Medium Probability: Moderate likelihood of the risk event occurring.</li><li>High Probability: Higher likelihood of the risk event occurring.</li></ul></li><li><p><strong>Impact:</strong></p><ul><li>Low Impact: The consequence or impact of the risk is relatively minor.</li><li>Medium Impact: The consequence or impact of the risk is moderate.</li><li>High Impact: The consequence or impact of the risk is severe.</li></ul></li><li><p><strong>Risk Level:</strong></p><ul><li>The risk level is determined by combining the probability and impact.</li><li>The higher the probability and impact, the higher the risk level.</li></ul></li><li><p><strong>Risk Response:</strong></p><ul><li>The risk level informs the appropriate risk response strategy.</li><li>Lower-risk events may be accepted or monitored, while higher-risk events may require active mitigation or contingency planning.</li></ul></li></ol>

Grading or assessing the probability of a risk occurrence is a crucial aspect of risk management. Various organizations use different methods to categorize or grade the probability of risks. One common approach is to use a qualitative scale or descriptive terms. Here's a typical qualitative probability scale:

    Low Probability:
        Events that are unlikely to occur.
        Often expressed as less than 25% or with terms like "rare" or "unlikely."

    Moderate Probability:
        Events that have a reasonable chance of occurring.
        Typically expressed as between 25% and 75% or with terms like "possible" or "moderate."

    High Probability:
        Events that are likely to occur.
        Often expressed as more than 75% or with terms like "likely" or "high."

    Very High Probability:
        Events that are almost certain to occur.
        Often expressed as more than 90% or with terms like "very likely" or "almost certain."

It's important to note that these terms and percentage ranges are somewhat arbitrary and may vary between organizations. The key is to ensure that the qualitative scale is defined and understood consistently within the project team.

Some organizations may also use a quantitative approach, assigning numerical probabilities to risks. For example:

    0% to 10%: Very Low Probability
    11% to 30%: Low Probability
    31% to 70%: Moderate Probability
    71% to 90%: High Probability
    91% to 100%: Very High Probability

In a quantitative approach, the percentages represent the likelihood of the risk occurring. Project teams may use historical data, expert judgment, or other methods to estimate these probabilities.

Ultimately, the choice between a qualitative and quantitative approach depends on the nature of the project, the available data, and the preferences of the project team and stakeholders. Regardless of the method used, it's crucial to consistently apply the chosen probability scale and regularly review and update risk assessments throughout the project lifecycle.

## Risk category
In a software project, risks can be categorized into various types based on their nature and impact. Here are some common risk categories in a software project:

    Technical Risks:
        Technology Obsolescence: The risk that the technologies chosen for the project may become outdated or unsupported.
        Integration Issues: Problems arising from the integration of different software components or third-party systems.
        Performance Issues: Concerns about the software's performance, scalability, or response times.

    Project Management Risks:
        Schedule Delays: Risks associated with delays in project timelines.
        Budget Overruns: The risk of exceeding the allocated budget for the project.
        Scope Creep: Uncontrolled changes or additions to project requirements, leading to scope expansion.

    Requirements Risks:
        Incomplete Requirements: Risks associated with unclear or incomplete project requirements.
        Changing Requirements: The possibility of requirements changing during the course of the project.

    Personnel Risks:
        Team Member Attrition: The risk of losing key team members during the project.
        Skill Shortages: Risks associated with a lack of necessary skills within the project team.

    Quality Risks:
        Testing and Quality Assurance Issues: Concerns related to the effectiveness of testing processes.
        Defect Density: The likelihood of a high number of defects in the software.

    External Risks:
        Third-Party Dependencies: Risks associated with dependencies on external vendors or third-party components.
        Regulatory Compliance: Risks related to non-compliance with industry or government regulations.

    Security Risks:
        Data Breach: The risk of unauthorized access to sensitive data.
        Security Vulnerabilities: Risks related to potential vulnerabilities in the software that could be exploited.

    Environmental Risks:
        Infrastructure Issues: Risks associated with problems in the underlying infrastructure, such as server failures or network issues.
        Natural Disasters: Risks related to events like earthquakes, floods, or other natural disasters.

    Communication Risks:
        Stakeholder Communication Issues: Risks associated with ineffective communication with project stakeholders.
        Cultural or Language Barriers: Risks related to communication challenges in a multicultural or multilingual team.

    Legal and Contractual Risks:
        Intellectual Property Issues: Risks associated with the misuse or infringement of intellectual property.
        Contractual Disputes: Risks related to disagreements with clients, vendors, or partners regarding contractual terms.

    Market Risks:
        Changing Market Conditions: Risks associated with shifts in market trends or user preferences.
        Competitive Pressures: Risks related to the emergence of strong competitors or changes in the competitive landscape.

It's important for project managers to conduct a thorough risk analysis at the beginning of a project and continuously monitor and manage risks throughout the project lifecycle. This proactive approach helps in identifying potential issues early and implementing appropriate risk mitigation strategies.

## 9.0 Post-implementation supports
The Inteacc ALM system has functional capabilities to create user requirements from different stakeholders for any issues fix, enhancement of existing functionalities as well as request for new features.

Such requirements can be managed through sprints e.g. prioritization, plan, assign to action owners, track progress etc.