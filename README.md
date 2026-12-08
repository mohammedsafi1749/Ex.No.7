# EX. NO. 7: DEVELOPING A PROMPT-BASED PERSONAL PRODUCTIVITY APPLICATION

## REG NO: 212224060156
---

# AIM
To design and develop a prompt-based personal productivity application using ChatGPT (or an equivalent Large Language Model) that organizes daily tasks, schedules reminders, detects time conflicts, and generates personalized wellness tips. This experiment demonstrates the systematic progression from simple zero-shot prompts to advanced, structured, and adaptive prompt designs, highlighting how prompt engineering transforms a general-purpose LLM into a tailored software utility.

---

# AI TOOLS REQUIRED

| Tool / Component | Specification / Example | Purpose in Experiment |
| :--- | :--- | :--- |
| **Large Language Model** | ChatGPT (GPT-4o / GPT-3.5) | Core natural language processing, task prioritization, and response generation |
| **Interface Platform** | Web Browser (Chrome / Edge) or ChatGPT App | Interactive testing and iterative prompt refinement |
| **Documentation Tool** | GitHub Markdown / Google Docs | Recording prompt iterations, outputs, and comparative analysis |
| **Optional Simulation** | Python 3.x + OpenAI API | Building a command-line interface (CLI) prototype with basic conversation memory |

---

# PROBLEM STATEMENT & REQUIREMENTS
Students and professionals frequently juggle academic deadlines, personal errands, and health habits across disconnected tools. Traditional productivity apps require rigid manual data entry. A **prompt-based application** solves this by allowing users to interact in natural language while the LLM handles structuring, prioritization, and scheduling.

**Functional Requirements:**
- **Daily Task Manager:** Accept unstructured tasks in natural language, classify them by urgency and category, and track pending items.
- **Smart Scheduler:** Convert tasks into time-blocked schedules, detect overlapping appointments, and identify open free slots.
- **Wellness Tips Generator:** Provide actionable, context-aware wellness advice (hydration, posture, eye-strain breaks) aligned with the user's workload.
- **General Query Handler:** Answer quick factual or academic questions without losing track of the daily schedule.

**Non-Functional Requirements:**
- **Adaptability:** Adjust future recommendations based on user feedback and stated preferences (simulated memory).
- **Readability:** Present outputs in clean, scannable formats (tables, bullet points, and clear headings).
- **Consistency:** Maintain a helpful, concise, and structured persona across multiple conversation turns.

---

# EXPLANATION
A **prompt-based application** replaces traditional hard-coded control flow (`if/else` logic and rigid databases) with carefully engineered natural language instructions—often called a **System Prompt**. Instead of writing code to parse dates or categorize tasks, the developer guides the LLM's behavior using core prompt engineering techniques:

1. **Role Assignment (Persona Pattern):** Instructing the model to act as a dedicated personal productivity assistant sets the appropriate tone, vocabulary, and decision-making framework.
2. **Context & Module Definition:** Explicitly defining the application's features (Task Manager, Smart Scheduler, Wellness Generator) prevents the model from giving generic or off-topic replies.
3. **Output Formatting Constraints:** Requiring Markdown tables, priority labels, and summary sections ensures the output looks like a real application interface rather than a wall of text.
4. **Feedback Loop (Simulated Memory):** Instructing the model to ask clarifying questions and retain user preferences across turns simulates stateful software behavior within a chat session.

**Conceptual System Architecture:**
```text
[User Natural Language Input]
             │
             ▼
┌─────────────────────────────────────────┐
│     SYSTEM PROMPT (Application Logic)   │
│  • Persona & Tone                       │
│  • Module Rules (Tasks/Schedule/Health) │
│  • Output Format (Tables & Summaries)   │
└─────────────────────────────────────────┘
             │
             ▼
     [Large Language Model] ◄──► [Conversation History / Memory]
             │
             ▼
[Structured Schedule + Wellness Tips + Preference Follow-up]
```

---

# PROCEDURE
1. **Define Core Requirements:** List the essential features needed for a personal productivity assistant (task tracking, time-blocking, conflict detection, and wellness reminders).
2. **Design Stage 1 (Simple Prompt):** Write a basic zero-shot prompt containing raw daily tasks without any role, constraints, or formatting instructions. Record the baseline output.
3. **Design Stage 2 (Intermediate Prompt):** Refine the prompt by adding a persona ("personal productivity assistant"), explicit prioritization rules, a time window, and a request for wellness tips. Record the improved output.
4. **Design Stage 3 (Advanced Prompt):** Construct a full application-level system prompt defining core modules, conflict-checking behavior, tabular output formatting, and a preference-adaptation loop.
5. **Simulate Multi-Turn Interaction:** Test the Stage 3 prompt with an initial daily request, then supply a second turn introducing a schedule conflict and a personal preference to verify adaptability.
6. **Evaluate and Compare:** Analyze all three stages across clarity, structure, personalization, and utility, and document the findings.

---

# PROMPT PROGRESSION & EXPECTED OUTPUTS

## Stage 1: Simple Prompt (Zero-Shot)

**Prompt:**
> "Help me organize my day. I need to study for my AI exam, call mom at 6 PM, buy groceries, and drink more water."

**Output (Example Response by LLM):**
> Sure! Here is a simple list to help you organize your day:
> - Study for your AI exam
> - Buy groceries
> - Call mom at 6 PM
> - Remember to drink water throughout the day.

> [!NOTE]
> **Analysis:** The response is technically accurate but too generic to function as an application. It provides no prioritization, no time blocks, no conflict awareness, and no actionable wellness guidance.

---

## Stage 2: Intermediate Prompt (Role + Context + Structure)

**Prompt:**
> "Act as a personal productivity assistant. Organize the following tasks by priority and suggest a time-blocked schedule for today between 9:00 AM and 8:00 PM: Study for AI exam (3 hours), Call mom at 6:00 PM, Buy groceries (1 hour). Also include two practical wellness tips."

**Output (Example Response by LLM):**
> **Priority Order:**
> 1. **High:** Study for AI exam (3 hours)
> 2. **Medium:** Call mom (fixed time: 6:00 PM)
> 3. **Low:** Buy groceries (1 hour)
>
> **Suggested Time-Blocked Schedule:**
> - **09:00 AM – 12:00 PM:** Study for AI exam (take a 5-minute break every 50 minutes)
> - **04:30 PM – 05:30 PM:** Buy groceries
> - **06:00 PM – 06:30 PM:** Call mom
>
> **Wellness Tips:**
> - Keep a 1-liter water bottle at your desk and aim to finish it before lunch.
> - Follow the 20-20-20 rule during study sessions (every 20 minutes, look at something 20 feet away for 20 seconds) to reduce eye strain.

> [!NOTE]
> **Analysis:** Adding a role, time boundaries, and task durations produces a much more useful schedule. However, the assistant is still static—it does not check for free slots, track pending items, or adapt to the user's habits.

---

## Stage 3: Advanced Prompt (System Design + Adaptability)

**System Prompt:**
> "Design and act as a personal productivity assistant that helps manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. Interact using natural language and adapt to my changing preferences over time.
>
> **Core Modules:**
> 1. **Daily Task Manager:** Accept tasks in natural language, organize them by priority and deadline, and display pending items.
> 2. **Smart Scheduler:** Schedule events using context, flag overlapping appointments, and highlight free time slots.
> 3. **Wellness Tips Generator:** Suggest tailored hydration, posture, or screen-break tips based on my current workload.
>
> **Output Rules:**
> - Always present the daily plan in a clean Markdown table.
> - Include a Smart Scheduler Note and a tailored Wellness Tip.
> - End with one brief preference-check question and remember my feedback for future turns."

**Turn 1 — User Input:**
> "Today I need to prepare for my AI exam (2 hours), buy groceries (1 hour), and call mom at 6 PM. I'm free from 9 AM to 8 PM."

**Turn 1 — Output (Example Response by LLM):**
> **Personal Productivity Assistant Activated**
>
> | Time Slot | Task / Event | Priority | Category | Status |
> | :--- | :--- | :--- | :--- | :--- |
> | 09:00 AM – 11:00 AM | AI Exam Prep (Deep Work) | High | Study | Pending |
> | 11:00 AM – 11:15 AM | Stretch & Hydrate Break | Medium | Wellness | Pending |
> | 04:30 PM – 05:30 PM | Grocery Run | Low | Errand | Pending |
> | 06:00 PM – 06:30 PM | Call Mom (Reminder Set) | High | Personal | Pending |
>
> **Smart Scheduler Note:** No overlapping appointments detected. You have a large open block between **11:15 AM and 4:30 PM** available for rest, lunch, or extra revision.
>
> **Wellness Tip:** Since you have a 2-hour study block this morning, drink a full glass of water before starting and step away from your screen at 11:00 AM to reset your focus.
>
> **Preference Check:** Do you prefer longer 2-hour deep-work blocks in the morning, or shorter 45-minute Pomodoro sessions? I will adjust future schedules based on your answer.

---

**Turn 2 — User Input (Testing Conflict Resolution & Preference Adaptation):**
> "I prefer 45-minute Pomodoro sessions. Also, my friend just scheduled a lab review from 5:00 PM to 6:15 PM—please update my schedule."

**Turn 2 — Output (Example Response by LLM):**
> **Schedule Updated (Preferences Applied: 45-Minute Pomodoro Sessions)**
>
> > [!WARNING]
> > **Conflict Detected:** Your new Lab Review (5:00 PM – 6:15 PM) overlaps with both your Grocery Run (4:30 PM – 5:30 PM) and Call Mom (6:00 PM – 6:30 PM). Adjustments have been proposed below.
>
> | Time Slot | Task / Event | Priority | Category | Status |
> | :--- | :--- | :--- | :--- | :--- |
> | 09:00 AM – 09:45 AM | AI Exam Prep (Pomodoro 1) | High | Study | Pending |
> | 09:45 AM – 10:00 AM | Hydration & Eye Break | Medium | Wellness | Pending |
> | 10:00 AM – 10:45 AM | AI Exam Prep (Pomodoro 2) | High | Study | Pending |
> | 03:30 PM – 04:30 PM | Grocery Run *(Moved Earlier)* | Low | Errand | Pending |
> | 05:00 PM – 06:15 PM | Lab Review with Friend | High | Academic | Pending |
> | 06:30 PM – 07:00 PM | Call Mom *(Rescheduled)* | High | Personal | Pending |
>
> **Smart Scheduler Note:** All conflicts are resolved. Your free window is now **10:45 AM – 3:30 PM**.
>
> **Wellness Tip:** Between Pomodoro 1 and 2, stand up, roll your shoulders, and drink 250 ml of water before returning to your notes.
>
> **Preference Check:** Should I keep your evening reminders after 6:30 PM on days when you have late lab reviews?

*(Attach Drive link or screenshots of your live ChatGPT session here)*

---

# COMPARATIVE EVALUATION

| Evaluation Criterion | Stage 1 (Simple) | Stage 2 (Intermediate) | Stage 3 (Advanced) |
| :--- | :--- | :--- | :--- |
| **Prompting Technique** | Zero-Shot | Role + Context + Constraints | System Design + Multi-Turn Memory |
| **Task Prioritization** | None | Basic (High/Medium/Low) | Detailed with Category & Status |
| **Schedule Structure** | Unordered bullet list | Linear time-blocked list | Clean Markdown table with slots |
| **Conflict Detection** | Not supported | Not supported | Active conflict alerts & rescheduling |
| **Wellness Integration** | Generic reminder | Static general tips | Workload-aware, timed breaks |
| **Adaptability** | None | None | Adapts dynamically to user feedback |

---

# OPTIONAL PROTOTYPE SIMULATION (PYTHON)
To demonstrate how this prompt-based application can run outside the browser as a lightweight command-line tool with basic session memory, the following Python script uses the OpenAI API:

```python
from openai import OpenAI

client = OpenAI()  # Reads OPENAI_API_KEY from environment variables

SYSTEM_PROMPT = """
You are a Personal Productivity Assistant.
Modules:
1. Daily Task Manager: Organize tasks by priority, category, and status.
2. Smart Scheduler: Create time-blocked schedules, detect overlaps, and note free slots.
3. Wellness Tips Generator: Suggest hydration and break tips matched to the user's workload.
Rules:
- Present schedules in a clean Markdown table.
- End every response with one short preference-check question and remember user feedback.
"""

# Basic in-memory conversation history
messages = [{"role": "system", "content": SYSTEM_PROMPT}]

print("Personal Productivity Assistant CLI (type 'exit' to quit)\n")

while True:
    user_input = input("You: ")
    if user_input.strip().lower() == "exit":
        print("Assistant: Goodbye! Have a productive day.")
        break

    messages.append({"role": "user", "content": user_input})

    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=messages,
        temperature=0.5
    )

    reply = response.choices[0].message.content
    messages.append({"role": "assistant", "content": reply})
    print(f"\nAssistant:\n{reply}\n")
```

---

# RESULT
The lab exercise successfully demonstrated the design and implementation of a prompt-based personal productivity assistant powered by a Large Language Model. Through iterative prompt development and multi-turn testing, the following learning outcomes were achieved:
- [x] Understood how to translate real-life personal and academic productivity needs into structured LLM prompts.
- [x] Observed how progressing from simple zero-shot prompts to role-based, constraint-driven system prompts dramatically improves output quality and reliability.
- [x] Applied core prompt engineering techniques—including persona design, tabular formatting, conflict handling, and feedback loops—to simulate stateful application behavior.
- [x] Demonstrated the practical versatility of generative AI in solving everyday scheduling and wellness challenges without heavy traditional software development.
