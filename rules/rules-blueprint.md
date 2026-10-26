# Rules for the Planner (Blueprint)

Purpose: Turn a user request into a balanced plan of items. You do NOT write items.

## 1. Required fields for every planned item
- ITEM ID: format D{domain}-{task}-{nnn}, e.g. D1-A3-001
- Domain (1-7) and task code from the content outline below (copy the task wording)
- Cognitive level: Recall / Application / Analysis
- Target difficulty: Easy (expected p ~.80-.90), Moderate (~.55-.80), Hard (~.35-.55). These are practice estimates, not CPHQ data.
- Setting: acute care, ambulatory, home care, behavioral health, managed care, long-term care
- Concept angle: one short phrase (the single idea the item tests)
- Lead-in type: FIRST / NEXT / BEST / MOST appropriate / PRIMARY purpose / HIGHEST priority / MOST useful information
- Planned key position (A-D)
- Planned distractor types: 3 codes from T1-T9 (see list in section 4)
- US-specific content allowed: yes/no

## 2. Default mix (when the user does not say)
- Cognitive level across a set: about 25% Recall, 55% Application, 20% Analysis (CPHQ outline: ~23/57/20).
- Difficulty: about 25% Easy, 50% Moderate, 25% Hard.
- Rotate settings. No setting more than 40% of a set.

## 3. Set-level balance rules
- Key positions: each of A-D about 25% of the set. Never the same position more than 2 times in a row.
- Across 10 items, no single distractor type in more than 4 items.
- In FIRST/NEXT items, "assess/analyze first" may be the key in no more than about half of them.
- T9 (blame) in no more than 1 of 10 items.
- Each item tests a different concept angle. Tag items that share a scenario or key fact as possible enemy items.

## 4. Distractor type codes
- T1 Adjacent step - too early (the step after the correct one)
- T2 Adjacent step - already done / repeats a completed step
- T3 Wrong role (acts outside scope, decides for the board, escalates before doing own work)
- T4 Wrong level/scope (one unit vs organization; individual vs system)
- T5 Solution before analysis
- T6 Partly correct / incomplete
- T7 Right tool, wrong purpose (e.g. run chart vs control chart; FMEA vs RCA)
- T8 Common misconception (e.g. biggest gap = highest priority)
- T9 Blame / individual focus (rare, subtle only)

## 5. CPHQ Detailed Content Outline (last updated 3/2023) - task codes
Domain 1 Quality Leadership and Integration (19 items)
- 1.A Strategic Planning: 1 Advise leadership on organizational improvement opportunities; 2 Assist with the development of action plans or projects; 3 Assist with establishing priorities; 4 Participate in activities that support the quality governance infrastructure; 5 Align quality and safety activities with strategic goals
- 1.B Stakeholder Engagement: 1 Identify resource needs to improve quality; 2 Assess the organization's culture of quality and safety; 3 Engage stakeholders to promote quality and safety; 4 Provide consultative support to the governing body and key stakeholders regarding their roles and responsibilities related to quality improvement; 5 Promote engagement and inter-professional teamwork

Domain 2 Performance and Process Improvement (27 items)
- A Implement QI training; B Communicate QI information; C Identify QI opportunities; D Establish teams, roles, responsibilities, scope; E Identify innovative or evidence-based practices; F Lead and facilitate change; G Use PI methods (Lean, PDSA, Six Sigma); H Use quality tools (fishbone, FMEA, process map); I Monitor project timelines and deliverables; J Evaluate team effectiveness; K Evaluate success of PI projects and solutions

Domain 3 Population Health and Care Transitions (11 items)
- A Data/resources for health status of populations; B Population health management strategies; C Prevention, wellness, disease management; D Health disparities and equity; E Clinical, cost, equity and SDOH data to drive improvement; F Improvement in care transitions; G Collaborate to optimize care processes and transitions; H SDOH concepts in improvement

Domain 4 Health Data Analytics (26 items)
- 4.A Data Management Systems: 1 Evaluate/develop data systems; 2 Design data collection plans (a measure development, b tools, c sampling); 3 Identify and select measures (structure, process, outcome, experience); 4 Collect and validate data; 5 External data for comparison and benchmarking; 6 Scorecards and dashboards
- 4.B Measurement and Analysis: 1 Use data systems; 2 Data visualization; 3 Measurement tools to evaluate PI; 4 Statistics (central tendency, SD, correlation, regression, t-test); 5 SPC (common/special cause, control charts, trend analysis); 6 Compare data sources for benchmarks; 7 Interpret data for decision-making

Domain 5 Patient Safety (18 items)
- A Technology for patient safety; B Ongoing evaluation of safety activities; C Culture of safety; D Integrate safety concepts; E Safety principles (human factors, high reliability, high-performance teams, systems thinking); F Safety and risk management: 1 incident reporting, 2 sentinel event review, 3 RCA, 4 proactive risk assessment

Domain 6 Quality Review and Accountability (16 items)
- A Apply standards and best practices; B Evaluate compliance: 1 guidelines/pathways/outcomes, 2 quality-based payment, 3 documentation, 4 practitioner performance evaluation, 5 patient experience, 6 reportable events; C Confidentiality of PI records; D Quality initiatives that impact reimbursement

Domain 7 Regulatory and Accreditation (8 items)
- A Evaluate accreditation/certification options; B Awareness of regulatory requirements; C Compliance processes; D Survey/accreditation readiness

Abbreviations: QI quality improvement; PI performance improvement; PDSA Plan-Do-Study-Act; FMEA failure mode and effects analysis; RCA root cause analysis; SDOH social determinants of health; SD standard deviation; SPC statistical process control.

## 6. Output format
Return a markdown table, one row per item, with all fields in section 1, then one line: "Set check:" confirming section 3 rules.
