# PS9: Online Store Session Explorer (enhanced prompt)

> 24-hour hackathon build prompt, bulletified. Source: Minakshi's PS prompt set. Paste into an AI assistant for planning only; the team must lead design, build and validation (Udbhav AI rule).

- Act as a senior applied machine learning engineer, e-commerce analytics architect, data scientist, and pragmatic hackathon technical lead.
- Analyze the problem statement: "Online Store Session Explorer".
- The objective is to build a web application that estimates the likelihood of a purchase from an individual online browsing session using a small set of inputs, including product pages viewed, time spent on those pages, and visitor type.
- Analysts must be able to select sample sessions or enter values manually, inspect purchase likelihood scores, and examine misclassified examples.
- The backend must validate inputs, run a lightweight classification model, and return predictions.
- The evaluation must use sessions held out during development and exclude variables that reveal the purchase outcome.

- Develop a technically defensible MVP that a student team can build within 24 hours.

## 1. Problem Definition

- Identify the affected actors, particularly e-commerce analysts, online retailers, and marketing decision-makers.
- Define the current session-analysis workflow and explain why understanding purchase likelihood at the session level is valuable.
- Identify limitations of manual analysis and potentially misleading purchase predictions.
- Separate the business problem from the modeling problem.
- Establish the intended prediction point and explain why input availability at that moment matters.
- Identify assumptions regarding session data, visitor types, page-view behavior, time spent, and purchase labels.
- Formulate one concise, testable problem statement.

## 2. MVP And Scope

- Define the smallest working workflow: sample session selection/manual entry → input validation → feature preprocessing → model inference → purchase likelihood display → misclassified session inspection.
- Specify the user, scenario, inputs, outputs, and interactions.
- Define the minimum viable session attributes and exclude variables that reveal the eventual purchase outcome.
- Identify which parts can use preloaded sample sessions and which must operate dynamically.
- Define explicit scope exclusions such as personalized advertising, recommendation engines, customer profiling, and real-time behavioral tracking.

## 3. Features And Technical Approach

- Recommend a lightweight classification model, such as logistic regression, decision tree, or random forest, based on interpretability, training time, and available data.
- Identify a suitable public e-commerce session dataset and explain its target variable, feature structure, preprocessing requirements, and potential leakage risks.
- Define feature selection based on the intended scoring point.
- Explain missing-value handling, categorical encoding, class imbalance, train/test separation, and probability calibration considerations.
- Define the backend prediction API, frontend input form, sample-session selector, likelihood display, and misclassification viewer.
- Specify how false positives and false negatives will be identified and presented.

## 4. Measurable Success Criteria

- Define dataset validation, model performance, prediction consistency, input validation, and API response-time metrics.
- Include purchase-class precision and recall, confusion matrix, and at least one false-positive and one false-negative example.
- Establish a leakage-resistant held-out evaluation strategy.
- Set measurable acceptance criteria before training.
- Explain why a high accuracy score alone does not establish usefulness, especially under class imbalance.
- Distinguish predicted probability from guaranteed purchase likelihood.

## 5. Three-Phase Execution Roadmap

- Create exactly three sequential phases:

### Phase 1: Dataset selection, target/feature audit, leakage prevention, preprocessing, and baseline model training.

### Phase 2: Backend prediction API, frontend session form, sample-session selection, likelihood display, and misclassification inspection.

### Phase 3: Held-out evaluation, precision/recall analysis, error interpretation, UI refinement, and final demonstration.

- For each phase specify tasks, deliverables, owner roles, effort ranges, dependencies, acceptance criteria, and contingencies.
- Allocate the complete 24-hour development window.

## 6. Final Demonstration

- Define a reproducible demonstration using several sample browsing sessions.
- Show predictions for contrasting session profiles, explain the model output, and inspect at least one false positive and one false negative from the held-out dataset.
- Explain why each input is available at the prediction point.
- Present evaluation results honestly and distinguish a prototype from a production e-commerce prediction system.

- OUTPUT: Deliver an implementation-ready AI/ML MVP blueprint with defensible dataset selection, leakage-resistant feature engineering, model selection, measurable metrics, and a realistic three-phase 24-hour execution roadmap.
- Prioritize prediction integrity and inspectability over complex machine learning architectures or unsupported claims about purchasing behavior.

