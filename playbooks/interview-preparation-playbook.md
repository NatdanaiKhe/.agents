# Technical Interview Playbook

> Synthesized from the 7 guides in [`marttp/20250622-crack-the-code-session-career-clinic/interview-preparation`](https://github.com/marttp/20250622-crack-the-code-session-career-clinic/tree/main/interview-preparation).

---

## 1. Foundations: Recruiter Expectations & Top-Candidate Habits

### What Recruiters Evaluate

| Dimension | What They Look For |
| :--- | :--- |
| **Problem-Solving Process** | Systematic breakdown of complex problems, logical reasoning, ability to optimize, and thorough testing/validation. |
| **Code Quality** | Clean, readable, modular, reusable code; clear variable naming, helpful comments, and consistent formatting. |
| **Technical Knowledge** | Strong grasp of at least one language, core data structures & algorithms, time/space complexity awareness, debugging, system design basics, and testing/edge-case mindset. |
| **Communication & Soft Skills** | Thinking aloud clearly, asking clarifying questions, collaborative (pair-programming) attitude, receptiveness to feedback, time management under pressure, curiosity, and cultural fit. |

### What the Best Candidates Do
- **Think out loud:** Verbalize reasoning step by step so the interviewer can follow and course-correct early.
- **Clarify before coding:** Ask about constraints, input types, and edge cases; use concrete examples to verify understanding.
- **Collaborate:** Treat the interview as a pair-programming session; be honest when stuck and accept hints gracefully.
- **Start simple, iterate:** Prioritize correctness first (brute force if needed), then optimize and discuss trade-offs.
- **Show preparation & enthusiasm:** Know the company/role, bring thoughtful questions, and have real-world project stories ready.

### Red Flags & Common Mistakes to Avoid

| Technical Mistakes | Communication Mistakes |
| :--- | :--- |
| Jumping straight into code before understanding the problem | Coding in silence without explaining your thought process |
| Ignoring boundary conditions, null/empty inputs, or error handling | Making assumptions without asking clarifying questions |
| Writing messy, poorly organized code | Being defensive or resistant to feedback/hints |
| Spending too much time on micro-optimizations or one dead-end approach | Overcomplicating simple problems |
| Giving up easily when stuck | Showing visible frustration or lack of enthusiasm |

---

## 2. The Universal 5-Step Problem-Solving Loop

Use this loop across live coding, online assessments, and written exams:

1. **Understand the Problem**
   - Read the prompt carefully; note constraints and expected output.
   - Ask clarifying questions and walk through concrete examples (including edge cases).
2. **Plan the Solution**
   - Outline your approach before writing code; discuss trade-offs if multiple approaches exist.
   - Start with a working brute-force baseline if the optimal solution isn't immediately obvious.
3. **Implement Step by Step**
   - Write clean, modular code with descriptive variable names and consistent style.
   - Use brief comments to outline complex sections.
4. **Test and Debug**
   - Trace through your code manually with normal and boundary examples (empty inputs, single elements, duplicates, nulls, off-by-one indices).
5. **Optimize & Reflect**
   - Analyze time and space complexity.
   - Discuss alternative approaches and potential further optimizations; ask for feedback if time permits.

### Recovery Strategies

**When You're Stuck:**
- Step back and re-read the problem statement.
- Test your intuition on simpler or edge-case examples.
- Think out loud about what you're considering, and ask for a hint if needed.
- Start with a partial or brute-force solution to build momentum.

**When You Make a Mistake:**
- Stay calm and acknowledge the error openly as soon as you spot it.
- Fix it systematically step by step, explain how to prevent similar issues, and move forward without dwelling on it.

---

## 3. Format-Specific Playbooks

### 3.1 Online Assessments (OAs)

#### Platform Breakdown

| Platform | Format & Environment | Focus & Key Tips |
| :--- | :--- | :--- |
| **LeetCode** | Self-paced Easy / Medium / Hard problems; browser editor with built-in test runner. | **Don't rush** Easy/Mediums (often trickier than they look). Follow a curated list (**Grind 75** for time-constrained prep, or **LeetCode Patterns** like Two Pointers, Sliding Window, BFS, DP) rather than random problems. Hard problems lean toward competitive programming—most relevant if targeting Big Tech (FAANG/MAANG). Start small and focus on steady progress. |
| **HackerRank** | Timed challenges (1–3 hours); web IDE with limited debugging tools. | Practice the interface beforehand; read statements carefully; test with provided examples first; budget time across multiple problems. |
| **Codility** | Performance-focused, auto-graded tests with real-time scoring. | Graded on both **correctness and efficiency**—pay close attention to edge cases and time/space complexity constraints. |
| **CodeSignal** | Game-like coding progression with immediate feedback and hints. | Start with easier tasks to build confidence, use hints strategically, and prioritize clean, readable solutions. |

#### OA Execution Checklist
- **Before:** Practice on the target platform, verify browser/internet (plus backup), set up a quiet space, and review core DS&A.
- **During:** Read requirements and input constraints carefully before coding; plan first; test with provided examples; don't get trapped on one hard problem—submit a working partial solution rather than nothing.

---

### 3.2 Fundamental Discussions (Verbal Q&A)

- **Format:** 15–30 minute conversational Q&A with follow-up questions.
- **Strategy:** Don't memorize scripts—understand *why* things work. Start high-level before diving into details, use real-world analogies and concrete examples, sketch diagrams if helpful, and be honest about what you don't know.

#### Core Topics to Master
- **Data Structures:** Arrays vs. Linked Lists (trade-offs, use cases); Hash Tables (hashing, collisions, chaining vs. open addressing); Trees (Binary Trees, BST properties, traversals); Graphs (representations, BFS vs. DFS).
- **Algorithms:** Sorting (algorithms, complexities, when to use each); Searching (linear vs. binary search); Recursion (base cases, stack overflow, iterative alternatives); Dynamic Programming (memoization vs. bottom-up).
- **System Design Basics:** Horizontal vs. vertical scaling; SQL vs. NoSQL, indexing, normalization; Caching & invalidation; Load balancing & failover.
- **Web Development:**
  - *How the Web Works & HTTP:* What happens after typing a URL and pressing Enter; HTTP request/response cycle, methods, status codes, HTTPS.
  - *Web Performance:* Core Web Vitals (LCP, FID, CLS), Lighthouse / Chrome DevTools, caching (browser, CDN, service workers), lazy loading.
  - *Security:* HTTPS, CSRF, XSS, CORS, secure cookies, AuthN/AuthZ (JWT, OAuth2, OpenID Connect).
  - *Frontend Architecture:* SPA vs. MPA; CSR / SSR / SSG / ISR; PWAs.
  - *JavaScript Core:* Closures, hoisting, scope, `this`, Event Loop, Promises, `async`/`await`.

#### Answer Blueprints (Sample Questions)

1. **"Explain how a hash table works"**
   - *Purpose:* $O(1)$ average key-value lookup → *Implementation:* array + hash function → *Collisions:* chaining or open addressing → *Trade-offs:* space vs. time, hash quality → *Use cases:* caches, DB indexing, sets.
2. **"When would you use a linked list over an array?"**
   - *Dynamic size* → *Frequent insertions/deletions at head/middle* → *Fragmented memory* → *Trade-offs:* no random access, pointer overhead → *Examples:* undo stack, music playlist, browser history.
3. **"Difference between BFS and DFS?"**
   - *Order:* level-by-level vs. depth-first → *Structure:* Queue vs. Stack/Recursion → *Space:* $O(\text{width})$ vs. $O(\text{height})$ → *Use cases:* shortest path vs. topological sort → *Pseudocode*.
4. **"Explain how the JavaScript Event Loop works"**
   - *Purpose:* non-blocking async on a single thread → *Components:* call stack, Web APIs, microtask queue, callback/task queue → *Execution flow* → *Bonus:* Why `Promise.resolve().then(fn)` runs before `setTimeout(fn, 0)` (microtasks drain before the next macrotask).
5. **"Compare CSR, SSR, SSG, and ISR"**
   - *CSR:* minimal HTML + JS renders in browser (fast post-load, slower initial paint/SEO).
   - *SSR:* server renders HTML per request (great SEO/initial load, higher server cost/latency).
   - *SSG:* pre-built at build time (fastest via CDN, can go stale).
   - *ISR:* SSG with background regeneration on an interval (balances freshness & speed).
   - *Trade-offs & Frameworks:* Compare load speed, SEO, cost, freshness; mention Next.js / Nuxt.js.

---

### 3.3 Live Coding Sessions

| Variant | What to Expect | How to Win |
| :--- | :--- | :--- |
| **Algorithm-Focused** | Shared editor **without** IntelliSense/autocomplete (syntax highlighting only). | Think aloud; start with brute force then optimize; write outline comments; trace examples manually. |
| **Project-Based (45–90 min)** | Build a small feature, API endpoint, or UI component. | Plan architecture before coding; write modular, testable code; handle errors; explain design decisions. |
| **Own IDE** | Use your familiar local environment via screen share. | Clean up your workspace beforehand; know your shortcuts; practice screen sharing; have clean starter templates ready. |
| **Problem from Document** | Spec provided in a shared Google Doc / Word file. | Read requirements carefully, ask clarifying questions, translate written specs cleanly into organized code. |

**Time Management in Live Coding:** Plan before coding → get core functionality working first → iterate and optimize → reserve time at the end to test and walk through edge cases.

---

### 3.4 Written Exams (Paper Coding / สอบข้อเขียน)

- **Format & Challenges:** 30–60 minutes handwriting code on paper—no syntax check, no autocomplete, no copy/paste/undo, limited space.
- **3-Phase Approach:**
  1. **Planning:** Read the entire problem, note constraints, plan the approach and edge cases, and estimate paper layout before writing.
  2. **Writing:** Write legibly with consistent indentation and generous spacing (leave room for edits); prioritize **correct logic over minor syntax**. Organize cleanly: function signature → input validation → main logic → return → brief comments.
  3. **Testing:** Manually trace examples, check off-by-one errors and null/empty inputs, verify variable name consistency, and check loop/branch conditions.
- **Common Paper Topics:**
  - *Algorithms:* Bubble/Selection/Merge sort; Binary/Linear search; Palindrome, Anagram, Find duplicates, Rotate array, Two Sum.
  - *Data Structures:* Linked list (insert, delete, reverse); Stack/Queue operations; Tree traversals (inorder, preorder, postorder); basic Hash Table concepts.
  - *Patterns:* Two Pointers, Sliding Window, Recursion (factorial, Fibonacci, trees), simple Dynamic Programming.
- **Exam-Day Tips:** Use margin/scratch space for tracing, cross out mistakes cleanly, ask for extra paper if needed, and practice handwriting code under a timer beforehand.

---

## 4. AI Coding Tools Policy & Best Practices

Tools like GitHub Copilot, Cursor, and Claude Code are part of modern engineering workflows, **but they do not replace fundamentals**:
- **You must understand every line:** Models can produce plausible-looking code that is subtly wrong.
- **You own the architecture:** System scope, trade-offs, and codebase context come from you.

**Interview Rules:**
- **Always clarify upfront** whether AI tools are permitted—never assume.
- **Online Assessments:** Many platforms (e.g., HackerRank, Codility) actively detect AI-generated or copy-pasted code. When in doubt, assume AI is banned.
- **Live Coding:** Most algorithm interviews ban AI (practice without autocomplete). If allowed, use it for speed, but be ready to explain every line—interviewers will ask.

---

## 5. End-to-End Preparation & Post-Interview Checklist

### Before the Interview
- [ ] **Company & Role:** Research mission, products, culture, and job requirements.
- [ ] **Environment & Tech:** Quiet room, reliable internet (plus backup), tested camera/mic/screen-share, clean IDE/browser.
- [ ] **Practice:** Mock interviews, platform-specific practice, handwriting code if expecting a paper exam.
- [ ] **Behavioral Prep:** Practice *"Tell me about yourself"* and *"Why this company?"*; prepare project stories using **STAR** (Situation, Task, Action, Result); prepare thoughtful questions for the interviewer about the team, projects, and growth.

### After the Interview
- [ ] **Thank-you note:** Send a thank-you email within 24 hours.
- [ ] **Reflect & Close Gaps:** Note what went well and what didn't; study any knowledge gaps uncovered.
- [ ] **Stay Sharp:** Keep practicing regularly, incorporate feedback, and stay patient while hiring decisions are made.
