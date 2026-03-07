# AI Vulnerability & Risk Model: Derivation & Methodology

This document outlines the conceptual mathematical framework and justifications for the AI displacement metrics powering our application. When presenting to the judges panel, you can use these exact justifications for why our algorithms are modeled the way they are.

---

## 1. AI Vulnerability Index (Role/System Level)

**Objective**: To calculate a standardized $(0-100)$ score that represents how susceptible a specific job role is to AI displacement.

### The Algorithm Design
We opted for a **Normalized Weighted Sum Model (WSM)**. This approach is highly defensible because:
1. It is deterministic and explainable (unlike fully black-box ML models).
2. It linearly combines features such that the final output domain is strictly bounded between $0$ and $100$.
3. We mapped all variables so they operate in the same vector space: *Pushing the score towards higher risk*.

### The 5 Core Parameters and Their Weights
To combine these parameters, they must sum exactly to $1.0$ (or $100\%$). Here is the rationale behind the selected distribution:

1. **Automation Susceptibility ($S$) - Weight: $30\%$**
   **Why $30\%$?**: This is the strongest direct indicator of AI displacement. If a job is based on rules, data entry, processing, or routine knowledge retrieval, LLMs and RPA (Robotic Process Automation) are immediately applicable. It holds the largest weight because current Generative AI fundamentally excels here.

2. **Task Repetitiveness ($R$) - Weight: $25\%$**
   **Why $25\%$?**: Repetitive workflows are the easiest to build software pipelines around. Even if a task isn't purely "data entry", if it happens the exact same way every day, it requires no novel thought and is highly vulnerable. Combined with Susceptibility, these two *direct risk* factors make up $55\%$ of the total score.

3. **Cognitive Complexity ($C$) - Weight: $20\%$**
   **Why $20\%$?**: We mathematically invert this factor (calculated as $100 - C_{score}$). Jobs requiring high-level strategy, architectural design, or deep research are difficult for current AI to fully automate, acting as a strong buffer against risk. It takes up $20\%$ because cognitive abstraction is the primary bottleneck of modern AI agents.

4. **Human Interaction Need ($H$) - Weight: $15\%$**
   **Why $15\%$?**: Also an inverted factor ($100 - H_{score}$). Jobs needing empathy, high-stakes negotiation, client management, or physical presence are highly insulated from software-only automation.

5. **Skill Adaptability ($A$) - Weight: $10\%$**
   **Why $10\%$?**: An inverted factor ($100 - A_{score}$). A startup environment or cross-functional agile role requires constantly shifting context. AI models suffer from context window limitations and struggle with rapid, undocumented environmental shifts.

**Final Mathematical Projection**:
$Vulnerabilty Index = (0.30 \times S) + (0.25 \times R) + (0.20 \times C_{risk}) + (0.15 \times H_{risk}) + (0.10 \times A_{risk})$

---

## 2. Individual AI Risk Score (Worker Level)

**Objective**: To calculate a specific individual worker's risk $(0-100)$ based on their personal profile, rather than just their general job title.

### The Algorithm Design
We use a **Baseline-Deduction Model**. Rather than building the score from zero, we assume a worker inherits the default risk of their sector, and their personal attributes act as *mitigating factors* (deductions from the raw risk).

### Parameter Breakdown

1. **Sector Baseline Risk ($B$)**
   **Logic**: A BPO (Business Process Outsourcing) worker starts with a high structural risk ($75/100$) because the entire industry model is targeted by AI automation startups. A non-BPO generic worker starts with a moderate structural risk ($45/100$) assuming a standard corporate environment.

2. **Experience Factor Deduction ($E$)**
   **Logic**: Experience *decreases* AI displacement risk. A junior developer writing boilerplate is easily replaced by AI; a senior developer designing resilient cloud architecture is not. 
   **Mathematical Rule**: We deduct $2.5$ points of risk for every year of experience a worker has. This creates a linear deduction, capped at 10 years ($-25$ points maximum) representing the point of diminishing returns where seniority is mostly cemented.

3. **Entry-Level Vulnerability Penalty**
   **Logic**: If experience is $< 1.0$ years, we actively *add* a $15$ point penalty. At entry-level, employees rely on executing basic instructions, exactly what current AI does cheapest.

**Final Mathematical Projection**:
$Score = Baseline Risk - Experience Reduction + Entry Penalty$ 
*(Strictly clamped to bounding box $5\le Score \le 95$)*
