# CMP 128 – Computer Science I (Java)

## Weeks 8–9, Lab 1: Kinetic Energy, Celsius Conversion, and Future Value

**Blackboard item:** Lab Assignment 5, Week 8 & 9 Activities.

Read **Assignment 6.docx** in Blackboard Ultra before starting. It contains the full prompts, rules, and any sample input or output. If this guide and the handout differ, follow the Blackboard handout.

### Learning Objective

Write and call methods that accept parameters and return calculated results.

### Java Starter Files

Keep the supplied Java source files in the repository root. The filenames below match the starter files; follow any class and file names explicitly required by the Blackboard assignment.

#### Problem 1: `KineticEnergy.java`

Implement a method named `kineticEnergy` that takes mass in kilograms and velocity in meters per second, and returns kinetic energy using `½ × mass × velocity²`. In the main program, ask for mass and velocity, call the method, and display the result.

#### Problem 2: `CelsiusTable.java`

Implement a method named `celsius` that takes a Fahrenheit temperature and returns its Celsius equivalent using `(5/9) × (F − 32)`. Call it in a loop to display a table for every whole Fahrenheit temperature from **0 through 20**, inclusive, and its Celsius equivalent.

#### Problem 3: `FutureValue.java`

Implement a method named `futureValue` that takes the present value, monthly interest rate, and number of months, and returns the future value using `present value × (1 + monthly rate)^months`. Ask for the three inputs, call the method, and display the future value.

### Review Your Work

Check zero velocity, a temperature with a known conversion, and a future-value case you can verify independently.

Complete [AI-Use-Report.md](AI-Use-Report.md) and follow the [AI Use Policy](AI-Use-Policy.md). Use Copilot for hints and debugging guidance, not to write the solution.

### Getting Started

1. Open this starter repository and select **Use this template → Create a new repository**.
2. Choose your personal GitHub account, name the repository `LastName-FirstName-CMP128-Week08-09-Lab01`, and set it to **Public**.
3. Clone your **own** repository, not the instructor’s starter repository. Open the folder in Visual Studio Code or the Java IDE specified in class.
4. Complete the assignment and test all Java programs.

### GitHub Submission

Verify that `origin` points to your own repository. Commit and push your completed `.java` files. Run these commands one at a time from your repository:

```bash
git status
git add .
git commit -m "Complete Weeks 8–9, Lab 1"
git push origin main
```

Open your repository on GitHub and confirm that your latest Java files appear. Keep the Word document, screenshots, and personal information in Blackboard, not in the public repository.

### Blackboard Ultra Submission

Submit one Word document named `LastName_FirstName_CMP128_Week08-09_Lab01.docx` containing:

- Student’s name
- Course and section number
- Week and lab number (Blackboard Lab Assignment 5)
- Special instructions or comments about running the programs
- Problems encountered, including what runs and where a program still has problems
- Complete Java source code
- Input screenshots, if applicable
- Output screenshots
- Completed GitHub Copilot Use Report
- Link to your public GitHub repository

Submit the Word document through Blackboard Ultra by the deadline. **A GitHub upload alone does not count as submitting the lab.**
