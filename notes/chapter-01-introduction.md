# Chapter 1 — Introduction

📖 *Machine Learning* by Tom M. Mitchell (1997)
✍️ My page-by-page notes. The book page numbers are the small numbers printed in the corners
(book page 1 starts at the chapter opening). This uploaded excerpt covers **book pages 1–6**,
i.e. the Introduction, Section 1.1, and the start of Section 1.2.

> 🧑‍🎓 **How to read this file:** each page has (a) a plain-English summary and (b) a
> "🔑 New words I looked up" box. If a word confused me on the first read, it's in that box with a
> simple meaning and a link.

---

## 🎯 The big picture of Chapter 1 (my one-paragraph summary)

Machine Learning is about writing computer programs that **get better at a job automatically as they
get more experience** — instead of a human hand-coding every rule. Chapter 1 gives a **precise
definition** of learning (the famous *Task–Performance–Experience* definition), shows real examples
(speech recognition, self-driving cars, backgammon), and then starts walking through **how you would
actually design a learning system**, using a checkers-playing program as the running example.

---

## Page 1 (book p.1) — Why we ever wanted computers to learn

**Summary:**
- Ever since computers were invented, people wondered if they could be made to **learn**.
- If we could program computers to *improve automatically with experience*, the impact would be huge.
- Cool imagined examples the author gives:
  - Computers learning from **medical records** which treatments work best for new diseases.
  - **Houses** learning their occupants' habits to save energy.
  - **Personal software assistants** learning your interests to pick relevant news for you.
- Honest admission: we still **can't** make computers learn as well as humans do. But:
  - Some algorithms already work well for *certain* tasks.
  - A *theory* of learning is starting to appear.
  - For **speech recognition**, ML already beats every other approach that was tried.
  - In **data mining**, ML is used routinely to dig useful knowledge out of huge company databases.

**🔑 New words I looked up:**

| Word | What it means (in my words) | Link |
|------|------------------------------|------|
| **Machine learning** | Getting computers to improve at a task automatically by learning from data/experience, instead of being told every rule. | [Wikipedia](https://en.wikipedia.org/wiki/Machine_learning) |
| **Algorithm** | A step-by-step recipe/procedure a computer follows to solve a problem. | [Wikipedia](https://en.wikipedia.org/wiki/Algorithm) |
| **Speech recognition** | Software that turns spoken words into text. | [Wikipedia](https://en.wikipedia.org/wiki/Speech_recognition) |
| **Data mining** | Digging through large amounts of data to find useful patterns or knowledge. | [Wikipedia](https://en.wikipedia.org/wiki/Data_mining) |
| **Autonomous** | Able to operate on its own without a human controlling it (e.g. an autonomous vehicle = self-driving). | [Wikipedia](https://en.wikipedia.org/wiki/Autonomy) |

**💡 Takeaway:** Learning = *improving automatically with experience.* That phrase is the heartbeat of the whole book.

---

## Page 2 (book p.2) — State of the art + the *definition* of learning

**Summary:**
- Real achievements that show what ML can already do:
  - Recognize spoken words.
  - Predict recovery rates of **pneumonia** patients.
  - Detect **fraudulent** credit-card use.
  - Drive autonomous vehicles on real highways.
  - Play **backgammon** near human world-champion level.
- There are also **theoretical results**: math that connects three things →
  (1) how many training examples you see, (2) how many **hypotheses** you're considering,
  and (3) how much error you should expect in what you learned.
- ML is **multidisciplinary** — it borrows from AI, probability & statistics, computational
  complexity theory, control theory, information theory, philosophy, psychology, neurobiology, etc.
  (Table 1.2 summarizes these — see my notes on page 4.)
- Good news for me: *you don't need to be an expert in all those fields* — the book introduces terms as needed.

### ⭐ The key definition (I'm memorizing this one)

> **Definition:** A computer program is said to **learn** from experience **E** with respect to some
> class of tasks **T** and performance measure **P**, if its performance at tasks in T, as measured
> by P, **improves with experience E.**

So every learning problem has **three ingredients**: **T, P, E**.

Example the book gives — a **checkers**-playing program:
- **T** = playing checkers
- **P** = its ability to win
- **E** = playing practice games against itself

**🔑 New words I looked up:**

| Word | What it means (in my words) | Link |
|------|------------------------------|------|
| **Hypothesis** (plural: hypotheses) | In ML, a candidate "guess" of the rule/function the program is trying to learn. Learning = searching for the best hypothesis. | [Wikipedia](https://en.wikipedia.org/wiki/Hypothesis) · [ML sense](https://en.wikipedia.org/wiki/Hypothesis_(machine_learning)) |
| **Training example** | One piece of experience/data the program learns from (e.g. one board position + the right move). | [Wikipedia: Training data](https://en.wikipedia.org/wiki/Training,_validation,_and_test_data_sets) |
| **Performance measure** | A number that tells us how *well* the program is doing (e.g. % of games won). | [Wikipedia: Evaluation of ML](https://en.wikipedia.org/wiki/Evaluation_of_machine_learning) |
| **Multidisciplinary** | Combining ideas from many different subjects/fields. | [Wikipedia](https://en.wikipedia.org/wiki/Interdisciplinarity) |
| **Computational complexity theory** | The branch of CS studying how much time/memory a problem needs to solve. | [Wikipedia](https://en.wikipedia.org/wiki/Computational_complexity_theory) |
| **Control theory** | Math of making a system reach and hold a desired state (like a thermostat or self-driving steering). | [Wikipedia](https://en.wikipedia.org/wiki/Control_theory) |
| **Information theory** | The math of measuring, storing, and communicating information (entropy, bits). | [Wikipedia](https://en.wikipedia.org/wiki/Information_theory) |
| **Backgammon** | A two-player board game with dice — used as a famous ML test case (TD-Gammon). | [Wikipedia](https://en.wikipedia.org/wiki/Backgammon) |

**💡 Takeaway:** Whenever I meet a new ML problem, my first question should be:
**"What are the T, P, and E here?"**

---

## Page 3 (book p.3) — Table 1.1: four success stories + the T/P/E pattern again

This page is mostly **Table 1.1**, four real examples of ML working. I'll note each with its T/P/E-ish idea.

**Summary of Table 1.1:**

1. **Learning to recognize spoken words** — e.g. the **SPHINX** system learns speaker-specific
   ways to recognize **phonemes** (basic sounds) and words from a speech signal. Uses **neural
   networks** and **hidden Markov models**. Adapts automatically to different speakers, microphones,
   background noise, etc.
2. **Learning to drive an autonomous vehicle** — e.g. **ALVINN** (Pomerleau 1989) drove itself
   unassisted at **70 mph for 90 miles** on a public highway with other cars around.
3. **Learning to classify new astronomical structures** — **NASA** used **decision tree** learning
   to classify celestial objects from a giant sky survey (3 **terabytes** of image data!).
4. **Learning to play world-class backgammon** — **TD-GAMMON** learned by playing **over one million
   games against itself** and reached human-world-champion level.

Then the book repeats the point: to have a **well-defined learning problem** you must nail down
three features → **the class of tasks (T), the performance measure (P), and the source of experience (E).**

It gives two more fully-specified examples:
- **Checkers:** T = playing checkers, P = % games won vs opponents, E = practice games vs itself.
- **Handwriting recognition:** T = recognizing/classifying handwritten words in images,
  P = % of words correctly classified, E = (continues on next page).

**🔑 New words I looked up:**

| Word | What it means (in my words) | Link |
|------|------------------------------|------|
| **Phoneme** | The smallest unit of sound in a language (like the "k" sound in "cat"). | [Wikipedia](https://en.wikipedia.org/wiki/Phoneme) |
| **Neural network** | A computing model loosely inspired by brain neurons; great at learning patterns from data. | [Wikipedia](https://en.wikipedia.org/wiki/Artificial_neural_network) |
| **Hidden Markov model (HMM)** | A statistical model for sequences (like sound over time) where the true "state" is hidden and must be inferred. | [Wikipedia](https://en.wikipedia.org/wiki/Hidden_Markov_model) |
| **Decision tree** | A flowchart-like model that makes a decision by asking a series of yes/no questions. | [Wikipedia](https://en.wikipedia.org/wiki/Decision_tree_learning) |
| **Classify / classification** | Sorting an input into one of several categories (e.g. "is this word 'dog' or 'cat'?"). | [Wikipedia](https://en.wikipedia.org/wiki/Statistical_classification) |
| **Terabyte** | A unit of digital storage ≈ 1,000 gigabytes (a *lot* of data). | [Wikipedia](https://en.wikipedia.org/wiki/Terabyte) |
| **ALVINN / TD-GAMMON / SPHINX** | Names of famous early ML systems (self-driving, backgammon, speech). | [ALVINN](https://en.wikipedia.org/wiki/Autonomous_Land_Vehicle_In_a_Neural_Network) · [TD-Gammon](https://en.wikipedia.org/wiki/TD-Gammon) |

**💡 Takeaway:** These four stories all follow the **same T/P/E skeleton** — that's the point.
Different problems, same way of framing them.

---

## Page 4 (book p.4) — Table 1.2: which fields feed into ML

This page is **Table 1.2** — a summary of the different academic fields and the exact idea each one
"donates" to machine learning. This helped me see *why* ML feels like it touches everything.

**Summary of Table 1.2 (field → what it contributes):**

- **Artificial intelligence (AI):** learning symbolic representations of concepts; viewing learning
  as a **search** problem; using prior knowledge + training data together.
- **Bayesian methods:** using **Bayes' theorem** to calculate the probability of each hypothesis;
  the **naive Bayes classifier**; estimating values of hidden variables.
- **Computational complexity theory:** theoretical limits on *how hard* different learning tasks are
  (how much effort / how many examples / how many mistakes needed to learn).
- **Control theory:** learning to control a process to hit an objective, and predicting its next state.
- **Information theory:** measures of **entropy** and information; **Minimum Description Length**;
  optimal codes.
- **Philosophy:** **Occam's razor** — prefer the *simplest* hypothesis; justifying generalizing
  beyond what we've observed.
- **Psychology & neurobiology:** the **power law of practice** (response time improves with practice
  following a power law); brain studies that inspired neural networks.
- **Statistics:** describing the **errors** (bias & variance) when we estimate a hypothesis's accuracy
  from limited data; **confidence intervals**, statistical tests.

The page also finishes the earlier examples:
- **Handwriting:** E = a database of handwritten words with their correct labels.
- **Robot driving:** T = driving on 4-lane highways using vision sensors, P = average distance
  before an error (judged by a human), E = a recorded sequence of images + steering commands from a
  human driver.

**🔑 New words I looked up (this page had a LOT):**

| Word | What it means (in my words) | Link |
|------|------------------------------|------|
| **Artificial intelligence (AI)** | The broad field of making machines do things that need "intelligence". ML is one part of AI. | [Wikipedia](https://en.wikipedia.org/wiki/Artificial_intelligence) |
| **Bayes' theorem** | A formula for updating the probability of a belief when you get new evidence. | [Wikipedia](https://en.wikipedia.org/wiki/Bayes%27_theorem) |
| **Naive Bayes classifier** | A simple, fast classifier based on Bayes' theorem that (naively) assumes features are independent. | [Wikipedia](https://en.wikipedia.org/wiki/Naive_Bayes_classifier) |
| **Entropy (information)** | A measure of uncertainty/"surprise" in data — high entropy = more unpredictable. | [Wikipedia](https://en.wikipedia.org/wiki/Entropy_(information_theory)) |
| **Minimum Description Length (MDL)** | Idea that the best model is the one that compresses the data the most. | [Wikipedia](https://en.wikipedia.org/wiki/Minimum_description_length) |
| **Occam's razor** | Principle: when two explanations fit, prefer the simpler one. | [Wikipedia](https://en.wikipedia.org/wiki/Occam%27s_razor) |
| **Bias and variance** | Two kinds of error: *bias* = too-simple/wrong assumptions; *variance* = too sensitive to the specific training data. | [Wikipedia](https://en.wikipedia.org/wiki/Bias%E2%80%93variance_tradeoff) |
| **Confidence interval** | A range that likely contains the true value, with some stated probability. | [Wikipedia](https://en.wikipedia.org/wiki/Confidence_interval) |
| **Power law of practice** | Observation that the more you practise, the faster you get, following a power-law curve. | [Wikipedia](https://en.wikipedia.org/wiki/Power_law_of_practice) |
| **Generalize / generalization** | Doing well on *new, unseen* data, not just the examples you trained on. | [Wikipedia](https://en.wikipedia.org/wiki/Generalization_(machine_learning)) |

**💡 Takeaway:** ML is like a **melting pot** — it takes one useful idea from each neighbouring subject.
I don't need to master them all now, but it's nice to know where each idea comes from.

---

## Page 5 (book p.5) — Learning defined *broadly* + start of §1.2 (Designing a Learning System)

**Summary:**
- The author points out his definition of learning is deliberately **broad**. Even a boring
  **database** that lets users update entries technically "learns" (it answers queries better after
  updates). Rather than argue about the everyday English meaning of "learning," the book just adopts
  the **technical T/P/E definition** and moves on.
- The real goals: define a *class of problems*, explore algorithms that solve them, and understand
  the fundamental structure of learning.

### §1.2 Designing a Learning System begins

- Running example for the rest of the chapter: **design a program to learn to play checkers**, aiming
  to enter it in the **world checkers tournament**. Performance measure = **percent of games it wins**
  in that tournament.

### §1.2.1 Choosing the Training Experience

- **First design choice:** what *type* of training experience to learn from. This choice strongly
  affects success or failure. Three important attributes:

  1. **Direct vs. indirect feedback.**
     - *Direct:* the system is given individual board states **and** the correct move for each. (Easier.)
     - *Indirect:* the system only sees **move sequences and final outcomes** (won/lost). It then has
       to figure out which early moves were good — this is the **credit assignment problem**, and it's
       hard because a game can be lost even after good early moves if later moves are bad.
     - 👉 Learning from **direct** feedback is usually easier than from indirect feedback.

  2. **How much the learner controls the sequence of examples.** (Continues onto page 6.)

**🔑 New words I looked up:**

| Word | What it means (in my words) | Link |
|------|------------------------------|------|
| **Direct vs. indirect feedback** | Direct = you're told the right answer for each situation. Indirect = you only find out the final result and must work backwards. | (concept from the text) |
| **Credit assignment problem** | The challenge of figuring out *which* earlier action deserves credit/blame for a later outcome. | [Wikipedia](https://en.wikipedia.org/wiki/Assignment_problem) · (RL context) [Reinforcement learning](https://en.wikipedia.org/wiki/Reinforcement_learning) |
| **Board state** | A snapshot of the game at one moment (where all the pieces are). | (concept from the text) |

**💡 Takeaway:** *How* you feed experience to a learner matters as much as *how much* you feed it.
Direct answers are easier to learn from; indirect outcomes create the tricky **credit assignment** problem.

---

## Page 6 (book p.6) — More on choosing experience + the three remaining design choices

**Summary:**

Continuing the attributes of training experience:

2. **Degree of learner control** (finished from page 5). The learner might:
   - Rely on a **teacher** to pick informative board states and give the correct move; **or**
   - Propose confusing board states itself and *ask* the teacher; **or**
   - Have **full control** — e.g. learning by playing against itself with no teacher, choosing between
     **exploring** brand-new board states or **honing** promising lines of play it already likes.

3. **How well the experience represents the true distribution** the system will be tested on.
   - Learning is most reliable when **training examples follow a similar distribution to future test
     examples.**
   - Danger in the checkers example: if it only ever plays *itself*, it might never see the board
     states a **human champion** would play → its training isn't fully representative.
   - **Crucial assumption of most ML theory:** the distribution of training examples is **identical**
     to the distribution of test examples. In real life this assumption is *often violated*, so keep
     it in mind.

- **Decision made:** the checkers system will **train by playing games against itself** (no external
  trainer needed → can generate unlimited training data). Fully specified task:
  - **T** = playing checkers · **P** = % games won in world tournament · **E** = games played against itself.

- To finish designing the system, three more choices remain:
  1. the exact **type of knowledge** to be learned,
  2. a **representation** for that target knowledge,
  3. a **learning mechanism**.

  *(The uploaded excerpt cuts off here — these three are explained on the following pages, which I'll
  cover when I get the next part of the chapter.)*

**🔑 New words I looked up:**

| Word | What it means (in my words) | Link |
|------|------------------------------|------|
| **Distribution (of examples)** | The pattern of how likely different examples are to appear. | [Wikipedia: Probability distribution](https://en.wikipedia.org/wiki/Probability_distribution) |
| **Exploration vs. exploitation** | The trade-off between trying new things (explore) vs. sticking with what already works well (exploit/hone). | [Wikipedia](https://en.wikipedia.org/wiki/Exploration-exploitation_dilemma) |
| **Training vs. test examples** | Training = data you learn from; test = new data you're judged on. Key idea: don't just memorize training data. | [Wikipedia](https://en.wikipedia.org/wiki/Training,_validation,_and_test_data_sets) |
| **Representation (of knowledge)** | The *form* in which the program stores what it learned (a formula, a table, a tree, weights…). | [Wikipedia: Knowledge representation](https://en.wikipedia.org/wiki/Knowledge_representation_and_reasoning) |

**💡 Takeaway:** A good learner needs training data that **looks like the real situations it will face**.
And designing a learning system = choosing *what* to learn, *how to represent* it, and *how* to learn it.

---

## 📝 My chapter check-list of things to remember

- [x] Learning = **improving at task T, measured by P, through experience E.** (T/P/E)
- [x] ML borrows one big idea each from AI, stats, control theory, info theory, philosophy, psychology…
- [x] Framing a problem = writing down its **T, P, and E**.
- [x] Training experience has 3 key attributes: **direct/indirect feedback**, **learner control**,
      and **how representative** it is of the test distribution.
- [x] **Credit assignment** is the hard part of learning from indirect feedback.
- [x] Big assumption of ML theory: **train distribution = test distribution** (often broken in practice).

## ❓ Questions I still have (to revisit)

1. *How exactly* does a program "search" through hypotheses? (Table 1.2 mentioned "learning as search".)
2. What does it mean mathematically to **represent** the target knowledge for checkers? (Next pages.)
3. How do neural networks and decision trees actually learn under the hood? (Later chapters, I think.)
4. Why is the train = test distribution assumption "crucial" for the theory? What breaks if it's false?

## 🌟 One-line summary of Chapter 1 (so far)

> **Machine learning is the science of building programs that improve at a task with experience — and
> the first, most important skill is learning to frame any problem as a clear Task, Performance
> measure, and Experience (T, P, E).**
