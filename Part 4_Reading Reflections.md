# Period 4: Reading Reflections

## Summary
This section explores two areas:  
1) Testing, Code Reviews, and Analysis: stuff that is done after the code is written.  
   - It covers essential testing concepts including the distinction between verification and validation, bug classification, and various testing methodologies (white box, black box, and gray box testing).  
   - It emphasizes the pivotal role of code reviews—which extend beyond bug detection to encompassing knowledge sharing, understanding of technical decisions, and long-term maintainability—and highlights how code review practices must evolve in an AI-assisted development environment to focus more on decision evaluation and architectural integrity. 
   - It introduces the foundational concepts of cyclomatic and cognitive complexity as tools for understanding code comprehensibility and testability, provides practical guidance on effective code review communication 
2) A review of foundational insights into Software Engineering  
   - Reviews the classic "55 Facts and Fallacies of Software Engineering"  
   - Reviews "Laws of Software Engineering"
   - Collectively, these offer timeless insights into project management, the software development lifecycle, quality assurance, and the importance of people, processes, and pragmatism in software engineering.

### Slide Decks

* <a href="#3.7">3.7 Testing and Analysis</a> 
* <a href="#3.8">3.8 Code Reviews & Complexity</a>  
* <a href="#4.1">4.1 Fallacies of Software Engineering</a>
* <a href="#4.2">4.2 Facts of Software Engineering</a>  
* <a href="#4.3">4.3 Laws of Software Engineering</a> 

### Reading

#### 3.8 Code Reviews & Complexity
* [Review this -- Inspections ](https://imwrightshardcode.com/2005/07/review-this-inspections/)  
* [10 Principles of a Good Code Review - DEV Community  (many are practices)](https://dev.to/codemouse92/10-principles-of-a-good-code-review-2eg)
* [What Are Code Reviews? Process & How It Works | Atlassian ](https://www.atlassian.com/agile/software-development/code-reviews)
* [What to look for in a code review | eng-practices](https://google.github.io/eng-practices/review/reviewer/looking-for.html)  

Optional:
* [My favorite principle for code quality | Path-Sensitive](https://www.pathsensitive.com/2018/02/making-bugs-impossible-illustrating.html) 
* [The 11 Aspects of Good Code | Path-Sensitive ](https://www.pathsensitive.com/2023/07/the-11-aspects-of-good-code.html) 

#### 4.1 - 4.2 Facts & Fallacies of Software Engineering
* [Revisiting The Facts and Fallacies of Software Engineering](https://blog.codinghorror.com/revisiting-the-facts-and-fallacies-of-software-engineering/) 
* [Facts and Fallacies of Software Engineering (O'Reilly Book)](https://learning.oreilly.com/library/view/facts-and-fallacies/0321117425/)
 

#### 4.3 Laws of Software Engineering
* [Laws of Software Engineering](https://lawsofsoftwareengineering.com/)   

<a id="3.7"></a>

## 3.7 Testing & Analysis 
This information comes from the Slide Deck.  

**According to Dijkstra, what can program testing show and what can it not show?**  
Dijkstra said testing can show the presence of bugs but never their absence, so passing tests do not prove a program is bug-free. Debugging is the separate process of finding and eliminating bugs once they are known.

**Verification vs validation: What's the difference?**  
Verification asks *"Are we building the product right?"* meaning the software conforms to its specification. Validation asks *"Are we building the right product?"* meaning the software does what the user really requires, which customers and users judge.

For example, let's say that a player of an electronic board game says, "I know this game has dice, players, and cards, but this is not the game I wanted." Is this a verification or a validation problem?   

It is a *validation* problem: the software may match its specification, but it is the wrong product for the user's real needs. A *verification* problem would be a game that fails to follow its own requirements, such as not giving an advantage when rolling doubles.

**Consider the components of a Bug. What do priority and severity mean, and how are they different?**  
Priority is the importance of fixing the bug, considering its reproducibility, how common it is, its impact, and so on. Severity is the impact on the user or business when the bug is hit, so a rare crash can have high severity but modest priority.

**What do regression tests do, and when are they most important?**  
Regression tests confirm that updates do not break existing functionality. They matter most whenever code changes, since a new change can accidentally break features that previously worked.

**What are a test scenario and a test case, and how do they differ for the requirement "Users can log in"?**  
A test scenario is a higher-level behavior to verify, such as "Given valid credentials, when the user logs in, then the dashboard is shown." A test case is the low-level, exact procedure, with detailed steps, inputs, preconditions, and expected results. In practice scenarios blur into test cases, so the distinction matters less than testing properly.

**What are white box, black box, and gray box testing?**  
*White box* testing is done from an internal perspective with access to the source code, while *black box* testing is done from an external perspective using public interfaces and entry points. In *gray box* testing the tester studies the requirements specification and talks with the developer to learn the code's internal structure.

**What is a gated check-in, and why would a team use one?**  
A gated check-in prevents code from being checked in to the main repository until the tests pass. Teams use it to keep broken code out of the main branch.

**There are _Equivalency Classes_ of test scenarios used categorize tests that are effectively the same. What are the typical classes:**
- **Positive** (input that results in true)  
- **Negative** (input that results in false)  
- **Edge** (empty, large, boundary--on the edges of the expected range)  
- **Exception** (input or environment that triggers an exception or is outside expected bounds).  

Thinking in these categories helps a tester cover different kinds of input.

**What are the three parts of a unit test's structure?**  
1. **Arrange**:  sets up the preconditions  
2. **Act**: invokes the code under test  
3. **Assert**: verifies the expected outcome (which may include catching expected exceptions).  

Note that one example of a poor test is one that only verifies that no exception was thrown. For more examples of good and bad tests, see [Practical Java: Test Guidelines.](https://java.mrstride.com/frameworks/good_tests.html)  

**Why are small, single-purpose unit tests better than tests that check many things at once?**  
When a test checks only one thing, a single failure points to a single, easy-to-identify bug. Tests that cover many things, like integration tests, make it harder to tell where the bug is, and tests that fail to be easy to use risk being turned off or ignored.

**What does test coverage include?**  
Complete and total coverage means that all code is executed, all code paths are executed, and all user scenarios are tested. A testing framework can provide code coverage statistics. In practice, it is highly unusually to have full and complete test coverage.  

**How do static analysis and dynamic analysis work, and what tools are examples of each?**  
Static analysis examines source code without executing it, detecting common errors with tools such as linters and compilers. Dynamic analysis examines the program while it runs, observing runtime behavior, memory usage, performance, and security flaws with tools such as profilers and fuzz testing.

**What is the purpose of Chaos Monkey, and why is it typically run in production?**  
Chaos Monkey, developed by Netflix, randomly shuts down servers or services to test how a system handles failure and recovers automatically. It is run in production so weaknesses show up in the real environment, which promotes resilient, fault-tolerant design but needs a carefully controlled setup.  


<a id="3.8"></a>
## 3.8 Code Reviews & Complexity  

There are two goals with Code Reviews:
1. Improve the Programmer (*Understanding Debt*)  
2. Improve the Code (*Technical Debt*)  

### Principles and Practices  
The table below helps draw out some principles and practices that dress both of the goals. It is intended to stretch your mind a bit--to pull you out of the mindset that all you need to do during a Code Review is to find a bug. In fact, finding a bug is quite low on the priority list of goals.  

| Principle | Example Practices |
|------------|------------|
| **Share knowledge and learn from others** | Ask questions; explain reasoning; discuss alternatives; use reviews as mentoring opportunities; document lessons learned. |
| **Be timely** | Review promptly; keep changes small; respond to follow-up comments quickly; avoid letting reviews sit for long periods. |
| **Be a team player** | Be respectful, humble, supportive, and collaborative; balance praise with critique; assume good intentions; avoid "gotcha" reviews. |
| **Focus on the code, not the person** | Use objective language; discuss the code rather than the developer; avoid blame; frame comments as observations or questions. |
| **Look for long-term maintainability** | Evaluate technical debt; assess scalability and extensibility; consider future maintenance costs; review architectural impacts. |
| **Ensure adequate testing** | Request test coverage; verify tests for new functionality; review test quality; ensure bugs are accompanied by regression tests. |
| **Use frameworks and libraries appropriately** | Identify misuse of APIs; ensure adherence to framework conventions; verify secure and maintainable usage patterns. |
| **Follow standards and conventions** | Enforce coding standards; check naming conventions; verify documentation updates; require comments that explain *why* rather than *what*. |
| **Keep reviews focused and effective** | Limit review size; prioritize logic and design before style; automate formatting and linting checks; use clear review guidelines. |
| **Maintain code quality and simplicity** | Identify poor design; reduce unnecessary complexity; eliminate duplication; improve readability; challenge over-engineering. |
| **Ensure correctness, reliability and security** | Find bugs; verify behavior; check edge cases; validate error handling; follow Security Principles; review production impact; test changes when appropriate. |

### In the world of AI

None of the above goes away with AI. However, with the advent of AI, the focus can shift. The traditional view of code review **was**:

> Humans write code. Reviewers find the mistakes, weaknesses & omissions.

With AI-generated code, a growing portion of the code was not written line-by-line by the developer. The reviewer's job **now becomes**:

> AI writes code. Humans determine whether the solution should exist, whether it is *appropriate*, and whether it is maintainable.

That shifts emphasis from implementation details toward understanding and ownership.

Some tasks are now *less* central, though *not unimportant*:  catching simple syntax errors, detecting obvious bugs, enforcing formatting conventions, checking naming consistency, verifying style-guide compliance, detecting missing null checks and boilerplate guard clauses. This is because AI tools, linters, static analyzers, and automated tests are increasingly effective at those tasks.

The following becomes even **more** important:  
1. **Ensure understanding and ownership**: A developer should never approve code that they cannot explain. In the past it was generally safe to assume that the developer wrote the code and therefore understands it. No longer!! AI can generate correct-looking solutions that developers accept without comprehension. That creates **understanding debt**.  
2. **Protect architectural integrity**: AI often produces locally reasonable code while missing broader architectural concerns.  
3. **Preserve simplicity**: AI tends to over-engineer.  
4. **Protect maintainability**: AI's code can be technically correct while increasing future maintenance costs. Reviewers should evaluate: readability, clarity, discoverability, consistency with existing patterns, ease of debugging. 
5. **Ensure security**: AI occasionally introduces insecure approaches that appear legitimate.
6. **Ensure effective tests**: The focus shifts from, "*Are there tests?*" to *"Do these tests effectively demonstrate that the AI-generated solution is actually correct?"*  AI can generate large volumes of tests that merely exercise code without validating behavior.

> **Recall**: _Understanding Debt_ is the accumulated gap between what developers need to understand about a system to make sound decisions and what they actually understand. This results in slower development, increased risk, and poorer decisions.

For an AI-assisted world, the center of gravity moves:
|from|to|
|----|--|
|finding coding mistakes|evaluating decisions, understanding, and long-term consequences|  

AI is becoming increasingly good at writing code. It is still much less reliable at deciding which code should exist in the first place and how that code fits into a larger system. Those are the areas where code reviews provide the most value today.  

### Code Review Comments

Strong code review comments usually:
1. Focus on the code, not the person
   - "This method is difficult to understand"
   - Not: "You wrote confusing code"

2. Ask questions when appropriate
   - "What was the reasoning behind this approach?"
   - Not: "This is obviously wrong"

3. Offer actionable suggestions
   - Suggest refactoring, renaming, documentation, or testing
   - Avoid vague criticism

4. Support knowledge sharing
   - Explain concerns and tradeoffs
   - Encourage discussion instead of issuing commands

5. Maintain a respectful, collaborative tone
   - Assume good intentions
   - Avoid sarcasm, blame, and personal attacks

6. Balance praise with critique
   - Recognize good decisions when they occur
   - Reviews should improve code and strengthen team relationships

### Sample Comments
In this section, we focus on the **voice** of the comments. Here we provide some sample code review comments, evaluate the voice and how appropriate it is (or is not), and then provide a possible rewrite. 

**"This code looks like it was written by an utter beginner. It's riddled with spaghetti code and deserves a total rewrite."**  
* **Bad**: Attacks the developer rather than discussing the code. Uses insulting language and provides no actionable guidance.  
* **Possible rewrite:** "This method is difficult to follow because the logic is spread across several nested conditionals. Could we discuss ways to simplify the control flow or break the logic into smaller methods?"  


**"Could you explain why you chose a linked list here instead of an ArrayList? I'm curious about the tradeoffs."**
* **Good**: Respectful, asks a question, encourages knowledge sharing.  
* *No rewrite needed.*  

**"This variable name is terrible."**   
* **Bad**: Vague and unhelpful. Focuses on criticism without guidance.  
* **Possible rewrite:** "The variable name x doesn't clearly communicate its purpose. Would a name like studentCount make the intent easier to understand?"   


**"You clearly didn't test this code."**  
* **Bad**: Assumes developer behavior and assigns blame. 
* **Possible rewrite:** "I noticed a case where the method throws an exception when the input is null. Was this scenario included in testing?"  


**"Nice work. The method names make the code easy to follow."**    
* **Good**: Specific praise that reinforces good practices. 
* *No rewrite needed.*  


**"Why would anyone write a loop like this?"** 
* **Bad**: Sarcastic and disrespectful. 
* **Possible rewrite:** "I found the loop a little difficult to follow. Could it be simplified using a helper method or a collection operation?"  

**"I think this code may have duplicated logic. Could we extract a helper method to reduce repetition?"**  
* **Good**: Focuses on the code and proposes a constructive improvement. 
* *No rewrite needed.*  

**"This is wrong."**   
* **Bad**: Provides no explanation or guidance.  
* **Possible rewrite:** "The calculation appears to produce incorrect results when the input is negative. Could we review that case together?"  

**"This pull request is way too big."**  
* **Partially Good**: Raises a valid concern, but lacks guidance.  
* **Possible rewrite:** "This review is challenging because it contains many unrelated changes. For future work, could we consider splitting large changes into smaller pull requests?" 


### Cyclomatic \& Cognitive Complexity 
**Cyclomatic complexity**  
Developed by Thomas McCabe in 1976 in his paper, ["A complexity measure"](https://ieeexplore.ieee.org/document/7725232), Cyclomatic Complexity is a software metric that measures the number of linearly independent paths through a method or function, giving an indication of its complexity. The metric is objective, avoiding subjective viewpoints, which makes the metric quite valuable. Some literature says that higher complexity indicates that the method is harder to understand and maintain, but there is another metric we can use for that--Cognitive Complexity. While hard-to-read code will likely have a high cyclomatic complexity, easy-to-read code may also have high cyclomatic complexity. A better use of the Cyclomatic Complexity metric is as **an indicator of how many tests the code needs**. 

**Cognitive Complexity** 
Cognitive complexity is a metric that quantifies the mental effort developers need to understand and maintain code. Unlike traditional metrics like cyclomatic complexity, which count execution paths, cognitive complexity emphasizes human comprehension, accounting for factors such as control flow, nesting depth, and code readability. It captures both structural intricacies and the psychological load imposed on developers when reasoning about code.  

#### Calculating Cyclomatic Complexity
The formal definition comes from graph theory: `M = E - N + 2P`, where `E` is the number of edges in the control-flow graph, `N` the number of nodes, and `P` the number of connected components (almost always 1 for a single function). In practice, no tool builds an explicit graph anymore - they walk the abstract syntax tree and increment a counter for every decision point: `if`, `else` `if`, `for`, `while`, `case`, `switch`, ternary expressions, and boolean operators (`&&`, `||`) inside a condition. A function with zero branches starts at 1; each additional decision point adds one.

> The simple "decisions + 1" rule is often used: **V(G)=Number of decision points+1**. This simpler definition is often taught in introductory software engineering courses.The rule assumes a straightforward control structure, which will be true in most cases.  

<figure style="margin: 2rem 0; padding: 1rem; background-color: #fff; border-radius: .5rem; display:flex; justify-content:center; flex-direction:column; align-items:center;"><svg viewBox="0 0 700 240" xmlns="http://www.w3.org/2000/svg" font-family="system-ui, sans-serif" role="img" aria-label="Diagram showing a function's control flow graph with branch points, each adding one to the cyclomatic complexity count starting from a base of 1" style="display: block; width: 100%; max-width: 700px; height: auto; overflow: visible;"><circle cx="60" cy="40" r="16" style="fill:oklch(88.2% .059 254.128); stroke:oklch(62.3% .214 259.815);" stroke-width="1.5"></circle><text x="60" y="45" text-anchor="middle" font-size="11" font-weight="700" style="fill:oklch(42.4% .199 265.638);">1</text><text x="60" y="70" text-anchor="middle" font-size="10" style="fill:oklch(44.6% .03 256.802);">start</text><line x1="76" y1="40" x2="150" y2="40" style="stroke:oklch(70.7% .022 261.325);" stroke-width="2" marker-end="url(#arrowc)"></line><rect x="150" y="20" width="90" height="40" rx="8" style="fill:oklch(96.2% .059 95.617); stroke:oklch(76.9% .188 70.08);" stroke-width="1.5"></rect><text x="195" y="44" text-anchor="middle" font-size="11" font-weight="600" style="fill:oklch(55.5% .163 48.998);">if (a)</text><line x1="240" y1="40" x2="310" y2="40" style="stroke:oklch(70.7% .022 261.325);" stroke-width="2" marker-end="url(#arrowc)"></line><text x="275" y="30" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(66.6% .179 58.318);">+1</text><rect x="310" y="20" width="90" height="40" rx="8" style="fill:oklch(96.2% .059 95.617); stroke:oklch(76.9% .188 70.08);" stroke-width="1.5"></rect><text x="355" y="44" text-anchor="middle" font-size="11" font-weight="600" style="fill:oklch(55.5% .163 48.998);">for (i)</text><line x1="400" y1="40" x2="470" y2="40" style="stroke:oklch(70.7% .022 261.325);" stroke-width="2" marker-end="url(#arrowc)"></line><text x="435" y="30" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(66.6% .179 58.318);">+1</text><rect x="470" y="20" width="110" height="40" rx="8" style="fill:oklch(96.2% .059 95.617); stroke:oklch(76.9% .188 70.08);" stroke-width="1.5"></rect><text x="525" y="44" text-anchor="middle" font-size="11" font-weight="600" style="fill:oklch(55.5% .163 48.998);">case x, y</text><line x1="580" y1="40" x2="640" y2="40" style="stroke:oklch(70.7% .022 261.325);" stroke-width="2" marker-end="url(#arrowc)"></line><text x="610" y="30" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(66.6% .179 58.318);">+2</text><circle cx="660" cy="40" r="20" style="fill:oklch(93.6% .032 17.717); stroke:oklch(63.7% .237 25.331);" stroke-width="2"></circle><text x="660" y="45" text-anchor="middle" font-size="13" font-weight="700" style="fill:oklch(50.5% .213 27.518);">6</text><text x="350" y="130" text-anchor="middle" font-size="14" style="fill:oklch(44.6% .03 256.802);">Base of 1, plus one for each decision point along the way</text><rect x="150" y="160" width="130" height="50" rx="8" style="fill:oklch(97.9% .021 166.113); stroke:oklch(76.5% .177 163.223);" stroke-width="1"></rect><text x="215" y="182" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(50.8% .118 165.612);">1-10</text><text x="215" y="198" text-anchor="middle" font-size="9" style="fill:oklch(44.6% .03 256.802);">simple</text><rect x="290" y="160" width="130" height="50" rx="8" style="fill:oklch(98.7% .022 95.277); stroke:oklch(82.8% .189 84.429);" stroke-width="1"></rect><text x="355" y="182" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(55.5% .163 48.998);">11-20</text><text x="355" y="198" text-anchor="middle" font-size="9" style="fill:oklch(44.6% .03 256.802);">moderate</text><rect x="430" y="160" width="130" height="50" rx="8" style="fill:oklch(98% .016 73.684); stroke:oklch(75% .183 55.934);" stroke-width="1"></rect><text x="495" y="182" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(55.3% .195 38.402);">21-50</text><text x="495" y="198" text-anchor="middle" font-size="9" style="fill:oklch(44.6% .03 256.802);">complex</text><rect x="570" y="160" width="110" height="50" rx="8" style="fill:oklch(97.1% .013 17.38); stroke:oklch(70.4% .191 22.216);" stroke-width="1"></rect><text x="625" y="182" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(50.5% .213 27.518);">50+</text><text x="625" y="198" text-anchor="middle" font-size="9" style="fill:oklch(44.6% .03 256.802);">untestable</text><defs><marker id="arrowc" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" style="fill:oklch(70.7% .022 261.325);"></path></marker></defs></svg><figcaption style="text-align:center; font-size: .875rem; line-height: 1.42857143; color:oklch(55.1% .027 264.364); margin-top: .5rem;">Each decision point adds to the count; the widely used bands run from "simple" to "effectively untestable" as the score climbs.</figcaption></figure>

Example:
```java
public int f(int x, int y) {
	if (x > 0 && y > 0) {   // decision(s)
    	return x + y;
	} else {
    	return 0;
	}
}
```
V(G) = 2 or 3, depending on the convention used.  

**Convention 1:** Count only control-flow statements
```
Base complexity = 1
`if` = +1
Cyclomatic Complexity = 2
```

**Convention 2:** Count boolean operators (&&, ||) as additional decisions  
```
Base complexity = 1
`if` = +1  
`&&` = +1 (because it introduces another independent condition)  
Cyclomatic Complexity = 3   
```
#### Cognitive Complexity
Cognitive Complexity is a software metric that estimates how difficult code is for a person to read, understand, and reason about. Unlike Cyclomatic Complexity, which measures the number of possible execution paths through a program, Cognitive Complexity focuses on the mental effort required to follow the logic. Code becomes more cognitively complex when it contains deeply nested conditionals, loops within loops, complicated branching structures, or other constructs that force readers to keep track of multiple levels of logic at the same time.  

Cognitive Complexity is calculated using a set of rules that assign points to control-flow structures such as if statements, loops, and exception handling blocks, with additional penalties for nesting. As a result, two methods can have the same Cyclomatic Complexity but different Cognitive Complexity scores if one is significantly harder to understand. Developers use Cognitive Complexity as an indicator of maintainability because code with lower cognitive complexity is generally easier to review, debug, test, and modify. While no metric can perfectly measure readability, Cognitive Complexity provides a useful way to identify methods that may benefit from simplification or refactoring.  

<a id="4.1"></a>
## 4.1 Facts & Fallacies 
The following is a summary of 10 Fallacies found in [Facts and Fallacies of Software Engineering](https://learning.oreilly.com/library/view/facts-and-fallacies/0321117425/ch07.html) 

### List of Fallacies
**About Management**  

1. You can’t manage what you can’t measure.  
2. You can manage quality into a software product.  
3. Programming can and should be egoless.  
4. Tools and techniques: one size fits all.  
5. Software needs more methodologies.  
6. To estimate cost and schedule, first estimate lines of code.

Here is a one-sentence summary of the first 6 Fallacies:

> Many popular software management ideas sound sensible but become misleading when treated as universal truths; effective software management requires judgment, technical understanding, adaptation to context, and respect for the human side of software development. 

These ideas connect strongly to Brooks' *No Silver Bullet*: both authors argue that software development is fundamentally a people-and-complexity problem, not one that can be solved by a single metric, methodology, or management technique. 

**About the Life Cycle**  

7. Random test input is a good way to optimize testing.  
8. “Given enough eyeballs, all bugs are shallow.”  
9. The way to predict future maintenance costs and to make product replacement decisions is to look at past cost data.

A concise takeaway of Fallacies 6-9 is:

> Software life-cycle activities such as testing, reviews, and maintenance are more complicated than popular slogans suggest. Effective software engineering depends on informed judgment and evidence-based practices rather than appealing but unsupported rules of thumb.

This chapter connects well with Brooks' *No Silver Bullet*: both emphasize that software engineering is inherently complex, and simple, universal solutions rarely work.

**About Education**

10. You teach people how to program by showing them how to *write* programs.

> Great programmers are not just good code writers; they are also expert code **readers**. Learning to **understand** existing software may be as important as learning to create new software. 


### About Management

The chapter presents a series of common management beliefs that Glass argues are either false, oversimplified, or misapplied.

#### Fallacy 1: "You can't manage what you can't measure."

Glass agrees that metrics are useful, but argues the saying is false. Managers routinely manage activities such as software design, innovation, and research where meaningful measurements are difficult or impossible. Metrics should inform management, not define it.

**Key lesson:** Measurements help, but management requires judgment, experience, and qualitative assessment.

#### Fallacy 2: "You can manage quality into a software product."

Glass argues that quality is primarily a **technical responsibility**, not a managerial one. Managers can create a culture that values quality, hire capable people, and remove obstacles, but actual product quality comes from technical practices and technical competence. 

**Key lesson:** Managers enable quality; engineers build it. 

#### Fallacy 3: "Programming can and should be egoless."

Glass critiques the famous idea of "egoless programming." While excessive ego can make developers resistant to feedback, completely removing ego is unrealistic and undesirable. Pride in one's work often motivates high performance.

**Key lesson:** Teams need constructive collaboration, not the elimination of individual ownership and pride. 

#### Fallacy 4: "One size fits all."

Glass strongly rejects the idea that a single tool, methodology, process, or development approach works for every project. Project size, domain, criticality, and novelty all matter. Different kinds of projects need different approaches.

**Key lesson:** Context matters more than universal solutions.

#### Fallacy 5: "Software needs more methodologies."

Glass observes that the software field continuously invents new methodologies, even though practitioners often modify existing ones or ignore them altogether. He questions whether the industry needs more methodologies or a better understanding of when and how to use the ones already available. 

**Key lesson:** Adapting proven methods to fit a project's needs may be more valuable than creating new ones.

#### Fallacy 6: "To estimate cost and schedule, first estimate lines of code."

Glass argues that estimating lines of code (LOC) is often just as difficult as estimating cost and schedule directly. LOC varies dramatically across languages, programmers, and application domains, making it an unreliable foundation for project estimation.

**Key lesson:** Software estimation remains difficult, and LOC is often a weak predictor of effort.

### About the Life Cycle

This chapter presents several software engineering practices that are commonly believed to be effective, but which Glass argues are oversimplified, unsupported, or outright wrong.

#### Fallacy 7: Random Test Input Is a Good Way to Optimize Testing

Randomly generating test cases can simulate real-world usage and provide reliability statistics. However, it often misses important exception cases, ignores known high-risk areas, and makes systematic regression testing difficult. 

**Key lesson:** Effective testing should be guided by requirements, structure, and risks, not just randomness.

#### Fallacy 8: “Given Enough Eyeballs, All Bugs Are Shallow”

This famous open-source slogan claims that enough reviewers will eventually find all defects. Glass argues that there is little empirical evidence supporting this claim and that inspection research shows diminishing returns as more reviewers are added.

**Key lesson:** More reviewers can help, but there is no guarantee that simply increasing the number of people looking at code will find all important defects.

#### Fallacy 9: Past Maintenance Costs Predict Future Maintenance Costs

Glass argues that software maintenance does not follow a simple, predictable path. Maintenance is dominated by enhancements rather than bug fixes, and changing user needs, aging architectures, and shifting business priorities make future costs difficult to forecast from historical data. 

He also points out that replacing old software is often far harder than organizations expect because requirements are poorly documented and embedded in years of accumulated behavior. 

**Key lesson:** Historical maintenance data alone is a poor basis for predicting future maintenance effort or deciding when to replace a system. 

### About Education 

This chapter contains a single educational fallacy that Glass believes has significantly shaped the way programming is taught.

#### Fallacy 10: You Teach People How to Program by Showing Them How to Write Programs

Glass argues that software education has the process backward. In most programming courses, students learn a language and immediately begin writing programs. By contrast, when people learn natural languages, they spend considerable time **reading** before they are expected to write. 

He suggests that programmers should similarly spend time studying existing programs before being asked to create their own. Reading code helps students learn:

* Program structure  
* Design techniques  
* Coding style  
* Common mistakes  
* How experienced developers solve problems 

Why Isn't Code Reading Taught? Glass identifies several reasons:

* It is difficult to agree on examples of truly "great" code.  
* There are very few textbooks focused on teaching code reading.   
* Computing curricula have historically emphasized program *construction* rather than program *comprehension*.   
* Reading code is often associated with maintenance work, which has traditionally been undervalued. 

Glass cites several respected software thinkers who argue that code reading is an essential skill:

* Harlan Mills advocated "teaching maintenance first" because mature disciplines teach reading before writing.   
* Researchers have argued for decades that program comprehension deserves a much larger role in software education.   
* Bill Gates is quoted as saying that one of the best ways to become a programmer is to study great programs written by others.

<a id="4.2"></a>
## Facts of Software Engineering

The book by Robert L. Glass organizes 55 facts into four major categories: **Management**, **Life Cycle**, **Quality**, and **Research**. The list below is based on the book's table of contents and chapter organization.  [[oreilly.com]](https://www.oreilly.com/library/view/facts-and-fallacies/0321117425/bk01-toc.html)

### 1. About Management
#### People

1. The most important factor in software work is the quality of the programmers.

2. The best programmers are up to 28 times better than the worst programmers.

3. Adding people to a late project makes it later.

4. The working environment has a profound impact on productivity and quality.
#### Tools and Techniques

5. Hype (about tools and techniques) is the plague on the house of software.

6. New tools and techniques cause an initial loss of productivity and quality.

7. Software developers talk a lot about tools, but seldom use them.
#### Estimation

8. One of the two most common causes of runaway projects is poor estimation.

9. Software estimation usually occurs at the wrong time.

10. Software estimation is usually done by the wrong people.

11. Software estimates are rarely corrected as the project proceeds.

12. It is not surprising that software estimates are bad, but we live and die by them anyway.

13. There is a disconnect between software management and their programmers.

14. The answer to a feasibility study is almost always "yes."
#### Reuse

15. Reuse-in-the-small is a well-solved problem.

16. Reuse-in-the-large remains a mostly unsolved problem.

17. Reuse-in-the-large works best for families of related systems.

18. Reusable components are three times as hard to build, and should be tried out in three settings.

19. Modification of reused code is particularly error-prone.

20. Design pattern reuse is one solution to the problems of code reuse.
#### Complexity

21. For every 25% increase in problem complexity, there is a 100% increase in solution complexity.

22. Eighty percent of software work is intellectual. A fair amount is creative. Little of it is clerical.

### 2. About the Life Cycle
#### Requirements

23. One of the two most common causes of runaway projects is unstable requirements.

24. Requirements errors are the most expensive to fix during production.

25. Missing requirements are the hardest requirements errors to correct.
#### Design

26. Explicit requirements "explode" as implicit (design) requirements evolve.

27. There is seldom one best design solution to a software problem.

28. Design is a complex, iterative process. Initial solutions are usually wrong and certainly not optimal.
#### Coding

29. Designer primitives rarely match programmer primitives.

30. COBOL is a very bad language, but all the others (for business applications) are worse.
#### Error Removal and Testing

31. Error removal is the most time-consuming phase of the life cycle.

32. Software is usually tested at best at the 55% to 60% level.

33. One hundred percent testing is impossible.

34. Test tools are essential, but many are rarely used.

35. Test automation is helpful, but not a complete solution.

36. Reviews, walkthroughs, and inspections complement testing.
#### Reviews and Inspections

37. Rigorous inspections can remove up to 90% of defects.

38. Rigorous inspections should not replace testing.
#### Maintenance

39. Maintenance typically consumes most software effort.

40. Preventive maintenance is usually neglected.

41. Perfective maintenance dominates corrective maintenance.

42. Enhancements represent roughly 60% of maintenance.

43. Maintenance is a solution, not a problem.

44. Maintenance activities often improve software value.

45. Better methods lead to more maintenance, not less.

### 3. About Quality
#### General Quality

46. Quality is customer value, not merely conformance to specifications.

47. Quality is not the same thing as user satisfaction, requirements compliance, schedule success, or reliability.
#### Reliability

48. There are errors that most programmers tend to make.

49. Errors tend to cluster.
#### Efficiency

50. Efficiency is important, but often overemphasized.
#### Defects and Process

51. Defect prevention is more effective than defect removal.

52. Measuring quality is difficult, but necessary.

### 4. About Research

53. Most software engineering research has little immediate impact on practice.

54. Practitioners and researchers often live in different worlds.

55. Software engineering needs stronger ties between research and practice.

### Quick Summary


| Category | Facts |
| --- | --- |
| About Management | 22 |
| About the Life Cycle | 23 |
| About Quality | 7 |
| About Research | 3 |
| **Total** | **55** |
**Note for students:** Many of these facts directly inspired well-known software engineering principles such as Brooks's Law, evidence-based estimation, code inspections, requirements engineering practices, software maintenance theory, and the emphasis on people and communication as primary determinants of project success. The book's central argument is that software engineering repeatedly forgets lessons that have already been learned.


<a id="4.3"></a>
## 4.3 Laws of Software Engineering
All of these come from [Laws of Software Engineering](https://lawsofsoftwareengineering.com/)  

### 1. Architecture Laws

1. **Conway's Law** - Organizations design systems that mirror their communication structure.

2. **Hyrum's Law** - With enough API users, every observable behavior will eventually be depended upon by someone.

3. **Gall's Law** - A complex system that works usually evolves from a simple system that worked.

4. **Law of Leaky Abstractions** - All non-trivial abstractions leak details of the underlying implementation.

5. **Tesler's Law (Conservation of Complexity)** - Complexity cannot be eliminated, only shifted.

6. **CAP Theorem** - Distributed systems can guarantee only two of consistency, availability, and partition tolerance at the same time.

7. **Second-System Effect** - Successful first systems are often followed by over-engineered replacements.

8. **Fallacies of Distributed Computing** - Designers often make incorrect assumptions about networks and distributed environments.

9. **Law of Unintended Consequences** - Changes to complex systems often have unexpected side effects.

10. **Zawinski's Law** - Programs tend to grow in features until they become unnecessarily complex.

### 2. Team and Organization Laws

11. **Brooks's Law** - Adding people to a late project makes it later.

12. **Dunbar's Number** - People can maintain only a limited number of stable relationships.

13. **Ringelmann Effect** - Individual productivity decreases as team size increases.

14. **Price's Law** - The square root of the participants often performs roughly half the work.

15. **Putt's Law** - Technical experts and managers often possess different strengths and perspectives.

16. **Peter Principle** - People are promoted until they reach a position where they are no longer competent.

17. **Bus Factor** - The number of people whose loss would seriously threaten a project.

18. **Dilbert Principle** - Organizations may move ineffective employees into management positions.

### 3. Planning and Project Management Laws

19. **YAGNI (You Aren't Gonna Need It)** - Do not build functionality until it is actually needed.

20. **Premature Optimization (Knuth's Optimization Principle)** - Premature optimization is the root of many software problems.

21. **Parkinson's Law** - Work expands to fill the time available.

22. **Ninety-Ninety Rule** - The final stages of development often take much longer than expected.

23. **Hofstadter's Law** - Projects always take longer than anticipated, even when this law is considered.

24. **Goodhart's Law** - When a metric becomes a target, it stops being a useful metric.

25. **Gilb's Law** - Measuring something imperfectly is usually better than not measuring it at all.

### 4. Quality and Maintenance Laws

26. **Boy Scout Rule** - Leave the code better than you found it.

27. **Murphy's Law / Sod's Law** - Anything that can go wrong eventually will.

28. **Postel's Law** - Be conservative in what you send and liberal in what you accept.

29. **Broken Windows Theory** - Unfixed defects encourage more defects.

30. **Technical Debt** - Poor design and shortcuts create future development costs.

31. **Linus's Law** - Given enough reviewers, bugs become easier to find.

32. **Kernighan's Law** - Debugging is harder than writing code.

33. **Testing Pyramid** - Favor many unit tests, fewer integration tests, and even fewer UI tests.

34. **Pesticide Paradox** - Repeating the same tests reduces their effectiveness.

35. **Lehman's Laws of Software Evolution** - Software systems must continually evolve or become less useful.

36. **Sturgeon's Law** - Ninety percent of everything is low quality.

### 5. Scalability and Performance Laws

37. **Amdahl's Law** - Parallelization is limited by the portion of work that cannot be parallelized.

38. **Gustafson's Law** - Larger problems can produce greater gains from parallel processing.

39. **Metcalfe's Law** - The value of a network grows roughly with the square of its users.

### 6. Design Principles and Laws

40. **DRY (Don't Repeat Yourself)** - Every piece of knowledge should have a single authoritative representation.

41. **KISS (Keep It Simple, Stupid)** - Favor simple solutions over complex ones.

42. **SOLID Principles** - Five principles for creating maintainable and extensible software.

43. **Law of Demeter** - Objects should communicate only with close collaborators.

44. **Principle of Least Astonishment** - Software should behave as users and developers reasonably expect.

### 7. Decision-Making and Thinking Models

45. **Dunning-Kruger Effect** - Limited knowledge can lead to excessive confidence.

46. **Hanlon's Razor** - Do not assume malice when carelessness is a sufficient explanation.

47. **Occam's Razor** - Prefer the simplest explanation consistent with the evidence.

48. **Sunk Cost Fallacy** - Past investment should not justify continuing a poor decision.

49. **The Map Is Not the Territory** - Models and representations are not reality itself.

50. **Confirmation Bias** - People tend to seek evidence that confirms existing beliefs.

51. **The Hype Cycle & Amara's Law** - New technologies are often overestimated in the short term and underestimated in the long term.

52. **Lindy Effect** - Technologies that have lasted a long time are likely to continue lasting.

53. **First Principles Thinking** - Solve problems by reasoning from fundamental truths.

54. **Inversion** - Think about how to cause failure, then avoid those conditions.

55. **Pareto Principle (80/20 Rule)** - A small number of causes often produce most outcomes.

56. **Cunningham's Law** - Posting a wrong answer often gets a correct answer faster than asking a question.

### Quick Summary by Category

| Category | Count |
| --- | --- |
| Architecture | 10 |
| Teams & Organizations | 8 |
| Planning & Project Management | 7 |
| Quality & Maintenance | 11 |
| Scalability & Performance | 3 |
| Design Principles | 5 |
| Decision-Making & Thinking | 12 |
| **Total** | **56** |

## Stride's Quotes
These may or may not exist elsewhere. I'm not saying that I was the originator, but I don't ever recall hearing anyone else saying these things before I said them.   

1. As soon as you stop trying to get better, that's when you get worse.  (Similar to [Pat Riley's](https://en.wikipedia.org/wiki/Pat_Riley) "Anytime you stop striving to get better, you're bound to get worse.")  
2. It's about the relationships: building, stressing, repairing.    
3. If you want to know your values, look at the decisions you've made.  
4. Articulation *is* thinking.  
5. Complexity is impressive, simplicity is genius. (Similiar to Leonardo da Vinci's "Simplicity is the ultimate sophistication")     
6. To inspire creativity, experience boredom.  
7. Corey's Paradox - The more efficiently you produce, the busier you become.
8. Be on a team where the manager values you.
9. The perceived importance of a job grows to match how valued it feels by the workers who perform it.  
10. The true importance of a job is learned by the pain felt when it goes undone.  

### Stride's Favorites
* "Life isn't about waiting for the storm to pass. It's about learning how to dance in the rain."  - Vivian Greene  
* "Life is like a grindstone; whether it grinds you down or polishes you up depends on what you're made of."  - Jacob M. Braude  
* "Hardships often prepare ordinary people for an extraordinary destiny."  - C.S. Lewis  
* "Tend to the people, and they will tend to the business."  - John Maxwell  
* "The key is not to prioritize what's on your schedule, but to schedule your priorities."  - Stephen R. Covey
* "Never get so busy making a living that you forget to make a life."  - Dolly Parton
