Can AI Be Trusted to Review C Code?

1. Introduction
As part of my Software Engineering journey at Tuwaiq Academy in collaboration with Holberton School, I worked on implementing a custom version of the C printf function.

In this project, I used Holberton AI as a code reviewer to evaluate the implementation.

The objective was not to fix or rewrite the code, but to evaluate the accuracy, usefulness, and limitations of AI-generated feedback in systems programming.

2. Focus Area
Format String Parsing & Specifier Resolution

I selected this area because format parsing is a core part of the printf implementation.

It determines how the program processes normal characters, recognizes conversion specifiers, selects the appropriate functions, and handles incomplete or unsupported formats.

Understanding this process is important for evaluating logical correctness and preventing parsing errors.

3. AI Prompt
The following prompt was used for the AI code review:

Act as an experienced C systems programming code reviewer.
4. Summary of AI Feedback
The AI described the implementation as readable and well organized. It identified several areas for investigation:

Unsupported format specifiers.
Incomplete format strings.
Variadic argument safety.
Pointer validity and memory safety.
Dispatch table efficiency.
Integer conversion and boundary conditions.

Although the feedback was useful, some observations were incorrectly classified as issues or lacked sufficient technical evidence.

5. Critical Evaluation
Unsupported Specifiers — Misleading

The AI classified printing unsupported specifiers literally as a confirmed issue.

I disagree with this classification. Printing %q literally is an intentional behavior in the implementation. Without a requirement that prohibits it, this behavior cannot be considered a confirmed bug.

Incomplete Format Strings — Correct but Misclassified

The AI correctly identified that a trailing % returns -1.

However, the parser checks for the null terminator after advancing past %. This prevents further parsing beyond the end of a valid string and follows the documented behavior.

It is correct error handling, not a defect.

Flags, Width, and Precision — Superficial

The AI mentioned the absence of advanced formatting features. However, missing features should not be classified as defects when they are outside the required project scope.

Dispatch Table Efficiency — Insufficient Evidence

The AI identified repeated initialization of the dispatch table as a performance concern.

However, the table contains only five supported specifiers. Without benchmarking, the actual performance impact remains uncertain.

Argument Consumption — Incomplete Analysis

The AI did not sufficiently investigate argument consumption during parsing.

For example, %% should not consume an argument. An unsupported specifier should also leave the argument list unchanged in this implementation.

These cases are important because incorrect argument consumption can affect subsequent conversions.

Memory and Variadic Argument Safety — Useful but Incomplete

The AI correctly explained the risks of invalid pointers and incorrect variadic argument types.

However, it did not sufficiently investigate the portability of passing and reusing va_list across functions.

Integer Conversion — Technically Misleading

The AI suggested that handling INT_MIN depends on two's-complement arithmetic.

I disagree with this explanation. The implementation converts the intermediate value to an unsigned integer before adding one, avoiding signed integer overflow without requiring that assumption.

Output Error Handling — Overlooked

The AI did not fully investigate ignored _putchar return values.

For example, the unsupported-specifier handler returns 2 without checking whether both output operations succeeded. This can lead to an incorrect return value when writing fails.

This is a more meaningful technical concern than some of the generic observations provided by the AI.

The original code was not modified. These conclusions are based on static analysis, and runtime behavior and hidden test results remain unverified.

6. Reflection on AI as a Reviewer
AI is useful for identifying potential risks, explaining programming concepts, and providing initial feedback quickly.

However, this experience highlighted several limitations:

AI may classify correct behavior as a defect.
It may overlook project-specific constraints.
It may provide misleading technical explanations.
It may make performance claims without supporting measurements.
It may miss important low-level issues.

In systems programming, these limitations are especially important because incorrect assumptions about memory, pointers, and undefined behavior can have serious consequences.

7. Conclusion
AI can support code review, but its feedback should never be accepted without verification.

I would use AI as an additional reviewer, not as the final authority.

Its findings should be evaluated against the source code, project requirements, C language rules, and appropriate testing tools.

The most important lesson from this project is that effective code review requires technical understanding and independent judgment, whether the feedback comes from a human or an AI tool.
