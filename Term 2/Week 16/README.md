# Term 2 - Holiday 1

**Dates:** 21 December - 27 December 2026

---

## What I worked on this week

Mainly individual learning-goal development, combined with individual Big Project preparation.

During the Christmas holidays, my working schedule was different from a normal project week. There was no regular meeting with my project group, which allowed me to focus more on my individual learning goals.

The main focus of this week was to investigate implementation intentions as my third planning method, develop my mathematical understanding of vectors and dot products, and explore the application of my Responsible AI assessment template outside the SignBridge project.

### Weekly time registration

| Activity | Hours |
|---|---:|
| Big Project - SignBridge | 4 |
| Goal 1 - Planning and self-regulation | 2 |
| Goal 2 - Mathematics for machine learning | 8 |
| Goal 3 - Responsible AI | 6 |
| Total | 20 |


## What I produced

Planned and draft deliverables to verify against my individual work:

- A personal list of implementation intentions.
- A comparison of the three selected planning methods.
- An updated individual learning logbook.
- Mathematics notes and exercises on vectors and dot products.
- Mathematical exercises combining dot products, sigmoid functions and logarithmic loss.
- A second Responsible AI case study based on AI employee scheduling.
- An overview of potential ethical and operational risks for the second AI application.
- Three potential SignBridge failure scenarios.
- Improvements to the structure of my Responsible AI assessment template.

## Learning goals

- **Goal 1: Planning and self-regulation**

  Following my investigation of time blocking in Week 14 and the Pomodoro Technique in Week 15, I focused on implementation intentions as my third planning method.

  While time blocking focuses on structuring my schedule and the Pomodoro Technique focuses on maintaining concentration, implementation intentions focus specifically on task initiation.

  Implementation intentions are based on if-then statements that connect a particular situation or trigger to a predefined action.

  Examples of implementation intentions relevant to my personal situation include:

  - If I finish breakfast, then I will start my first scheduled task before checking my phone.
  - If I feel overwhelmed by a large task, then I will divide it into smaller activities and immediately start the first one.
  - If I notice that I am postponing a task, then I will work on it for at least five minutes.
  - If I become distracted, then I will identify the distraction and return to the task.
  - If I miss a planned work session, then I will schedule a replacement session.

  The purpose of this method is to reduce the number of decisions required before starting a task.

  During the Christmas holidays, this method is particularly relevant because I have fewer external deadlines and less structure in my daily schedule.

  Without a fixed school or project schedule, I need to create my own structure and take responsibility for starting tasks independently.

  I also compared the three planning methods to investigate which aspects of procrastination they address.

  | Method | Main focus | Potential advantage | Potential limitation |
  |---|---|---|---|
  | Time blocking | Weekly structure | Provides a clear schedule | Requires realistic time allocations |
  | Pomodoro Technique | Concentration | Makes large tasks more manageable | Fixed breaks may interrupt concentration |
  | Implementation intentions | Task initiation | Reduces hesitation before starting | Requires consistent application |

  A potential conclusion is that these methods complement each other rather than compete with each other.

  Combining time blocking with implementation intentions could help me determine both when I should work and how I should initiate the task. The Pomodoro Technique can then be used when I experience difficulties with concentration.

  ### KPIs - Goal 1

  | KPI | Target | Holiday 1 result |
  |---|---:|---|
  | Tasks completed before Tuesday evening | At least 80% | Not comparable without regular project deadlines |
  | Eligible project hours worked on Thursday | Maximum 20% | Not applicable if no eligible project tasks |
  | Tasks started at least 72 hours before their deadline | At least 80% | To be measured where applicable |
  | Deadline reliability | 100% | To be measured where applicable |
  | Planning methods tested | 3 methods | Third method selected for testing |
  | Comparison of planning methods | 1 comparison | Initial comparison developed |
  | Individual planning development | Weekly reflection | To be completed |

  Because this week took place during the Christmas holidays, the productivity KPIs cannot automatically be compared with previous project weeks.

  Instead, I will focus on evaluating whether implementation intentions help me initiate individual learning activities without external pressure.

- **Goal 2: Mathematics for machine learning**

  Following my research into functions, exponential functions, logarithms, differentiation and the chain rule, I focused on vectors and dot products.

  The mathematical concepts relevant to this week include:

  - Vector notation.
  - Vector components.
  - Vector addition.
  - Scalar multiplication.
  - Dot products.
  - Weighted combinations of numerical input features.

  Vectors are relevant to machine learning because they allow multiple numerical features to be represented within a single mathematical object.

  For example, within the SignBridge project, information about hand landmarks can be represented as numerical feature vectors.

  A simplified machine-learning model can combine these input features with corresponding weights using a dot product.

  ### Application 1 - Dot product and sigmoid

  Given the input vector:

  x = (0.5, 0.8, 0.2)

  And the weight vector:

  w = (0.4, -0.2, 0.7)

  The dot product is calculated as:

  z = (0.5 × 0.4) + (0.8 × -0.2) + (0.2 × 0.7)

  z = 0.18

  The numerical score can then be transformed using the sigmoid function:

  sigmoid(z) = 1 / (1 + e^(-z))

  sigmoid(0.18) = approximately 0.5449

  The resulting output is approximately 54.49%.

  This example demonstrates how numerical input features and corresponding weights can be combined to generate an output in a simplified binary classification model.

  ### Application 2 - Logarithmic loss

  Given a true classification of 1, the loss is calculated using:

  L = -ln(p)

  | Prediction | Actual classification | Loss |
  |---:|---:|---:|
  | 0.90 | 1 | 0.1054 |
  | 0.60 | 1 | 0.5108 |
  | 0.30 | 1 | 1.2040 |
  | 0.10 | 1 | 2.3026 |

  This example demonstrates why confidently incorrect predictions receive a significantly larger penalty.

  The logarithmic function does not simply measure whether a prediction is correct or incorrect. It also considers the confidence associated with the prediction.

  By combining these examples with my previous research into gradient descent, I can identify the mathematical relationship between input features, weights, activation functions, loss functions and model optimisation.

  My approach is to complete the calculations independently on paper before using Python to verify the results.

  ### KPIs - Goal 2

  | KPI | Target | Holiday 1 result |
  |---|---:|---|
  | Total mathematics study hours | Approximately 20 hours | 23 cumulative hours according to the reconstructed schedule |
  | Mathematical topics covered | 4 topics | Fourth topic selected for study |
  | Mastery of vectors and dot products | At least 70% | Practice score to be recorded |
  | Mathematical ML applications | At least 3 | 3 exercises available across previous weeks |
  | Mathematical applications calculated by hand | At least 3 | To be verified |
  | Mathematical applications verified in Python | At least 3 | To be verified |
  | Final mathematics test | At least 70% | Not yet completed |

  According to my reconstructed learning logbook, the cumulative mathematics study time is:

  - Week 13: 3 hours
  - Week 14: 6 hours
  - Week 15: 6 hours
  - Holiday 1: 8 hours

  Total: 23 hours.

  Progress compared with the planned study time:

  (23 / 20) × 100 = 115%.

  These hours include initial research and preparation during Week 13. Reaching the planned study hours does not automatically demonstrate mathematical mastery. My practice scores and final test will determine whether I achieved the required learning outcomes.

- **Goal 3: Responsible AI**

  Following the development of my Responsible AI assessment template for SignBridge, I focused on investigating whether the same assessment method can be applied to a different AI application.

  For my second case study, I selected an AI-based employee scheduling system.

  I selected this application because it is relevant to my Technical Business Administration background, particularly in relation to capacity management, operational planning, efficiency and resource allocation.

  The objective is to investigate how AI can support business processes while maintaining ethical principles such as fairness, transparency, privacy and human responsibility.

  I will use the same adapted FMEA methodology as for the SignBridge project.

  Each risk is assessed based on three dimensions:

  - Severity (S).
  - Likelihood (L).
  - Detectability difficulty (D).

  The Risk Priority Number is calculated using:

  RPN = S × L × D

  Each dimension is scored on a scale from 1 to 5.

  A risk is considered high priority when severity is at least 4 or the RPN is at least 40.

  ### Potential risks of AI-based employee scheduling

  | Risk | Potential consequence | Possible mitigation |
  |---|---|---|
  | Unfair distribution of working hours | Unequal working conditions | Monitor fairness across employees |
  | Incorrect staffing predictions | Understaffing or overstaffing | Human review of staffing forecasts |
  | Ignoring employee availability | Scheduling conflicts | Mandatory availability constraints |
  | Misuse of employee data | Privacy violations | Data minimisation and access restrictions |
  | Lack of transparency | Difficulty understanding or challenging decisions | Explain scheduling decisions |
  | Excessive automation | Reduced employee autonomy | Maintain human oversight and override options |

  These risks represent possible failure scenarios rather than confirmed failures of an existing AI system.

  ### Comparison of both AI applications

  | Responsible AI aspect | SignBridge | AI employee scheduling |
  |---|---|---|
  | Accuracy | Correct sign-language translation | Correct staffing predictions |
  | Fairness | Equal recognition performance | Fair distribution of working hours |
  | Privacy | Protection of video recordings | Protection of employee information |
  | Transparency | Communication of prediction uncertainty | Explanation of scheduling decisions |
  | Human oversight | Ability to correct translations | Ability to review and override schedules |

  The main purpose of this comparison is to understand which Responsible AI risks are relevant across different applications and which risks depend on the specific context.

  I also considered potential verification scenarios for the SignBridge prototype.

  | Scenario | Expected system behaviour |
  |---|---|
  | An unfamiliar gesture is presented | The system communicates uncertainty |
  | Different users perform the same gesture | Recognition performance is evaluated across users |
  | An uncertain translation is generated | The user can recognise and correct the uncertain output |

  During the Christmas holidays, these scenarios can be developed as theoretical walkthroughs. Actual prototype testing requires a functioning system and appropriate test conditions.

  Based on these scenarios, potential improvements to my Responsible AI assessment template include:

  - Providing clearer instructions for assigning risk scores.
  - Distinguishing assumptions from empirical evidence.
  - Defining measurable mitigation measures.
  - Including human responsibility and ownership.
  - Recording how proposed mitigation measures can be verified.

  ### KPIs - Goal 3

  | KPI | Target | Holiday 1 result |
  |---|---:|---|
  | AI frameworks researched and compared | At least 3 | 3 frameworks addressed |
  | Reusable Responsible AI assessment template | 1 template | Revision proposed |
  | Different AI applications assessed | At least 2 | 2 cases selected |
  | Risks identified per AI application | At least 5 | 6 potential risks listed per case |
  | High-priority risks with mitigation measures | 100% | To be measured after risk scoring |
  | Verification scenarios | At least 3 | 3 scenarios defined |
  | Actual verification results | At least 3 scenarios documented | To be completed or distinguished as walkthroughs |
  | Final competency assessment | 10-item checklist | Not yet completed |

  This second application is intended to demonstrate that my Responsible AI assessment method is not limited to the SignBridge project and can potentially be applied to other AI-related business processes.

## What was difficult

One of the main challenges during this week was maintaining a productive working structure during the Christmas holidays.

For Goal 1, the absence of regular school activities and group meetings reduces external structure. This makes it particularly interesting to investigate whether implementation intentions help me initiate tasks independently.

For Goal 2, the main challenge was understanding how several mathematical concepts work together within a machine-learning model. Understanding individual formulas is different from being able to combine them independently in a complete calculation.

For Goal 3, a potential difficulty was applying the same assessment method to two AI systems with different stakeholders, objectives and potential consequences.

It is also important to distinguish theoretical risks and proposed mitigation measures from risks that have been demonstrated through actual testing.

## Next week

- **Goal 1:** Further evaluate the three planning methods and investigate how time blocking, the Pomodoro Technique and implementation intentions can be combined into a personal planning strategy.

- **Goal 2:** Review the four mathematical topics, practise difficult exercises and complete the remaining handwritten calculations and Python verification exercises.

- **Goal 3:** Continue developing the two Responsible AI case studies, review the proposed risk scores and mitigation measures, and further improve my reusable assessment template.

- **Portfolio:** Update my individual learning logbook and organise my learning materials for the final evaluation after the Christmas holidays.

---

### Checklist
- [ ] This week's files are in this folder
- [x] This README is filled in
- [ ] I updated the progress log in `Term 1/Learning Goals/` if I moved a goal forward
