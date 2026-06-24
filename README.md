# Nested Loops: Shapes, Patterns, and the Variable j ➿

### Welcome!
This GitHub repository is where you can work and submit your `NestedLoops.java` activity!

```text
Note: Please read all the information below before starting the activity!
```

For detailed instructions, you can check the presentation here: [Nested Loops Presentation](https://docs.google.com/presentation/d/1SOgUYktHIRVGvav8gCNlBZ0nrqlRWMt4lrcuFxkHr5k/edit?usp=sharing).

---

## Activity Instructions

In this activity, you will use nested loops (a loop inside of another loop) to draw four distinct number patterns. By carefully choosing your starting variables, loop conditions, and whether you print `i` or `j`, you can manipulate the grid!

Open the `NestedLoops.java` starter file and complete the four patterns:
1. **Pattern 1:** An ascending triangle printing the inner variable (`j`).
2. **Pattern 2:** A descending triangle printing the outer variable (`i`).
3. **Pattern 3:** An upside-down descending triangle printing the inner variable (`j`).
4. **Pattern 4:** An upside-down descending triangle printing the outer variable (`i`).

> [!WARNING]
> ### 👾 Break-Proofing Your Code (Adversarial Thinking):
> * **The `print()` vs `println()` Trap:** Inside your inner loop, you must use `System.out.print()` so the numbers stay on the same line (row). After the inner loop finishes, you must use `System.out.println()` empty to drop down to the next line. If you mix these up, your triangle will just be one giant vertical line!
> * **Infinite Loops:** Be extremely careful with your `<` and `>` operators, especially when counting backwards (`i--`). If your loop starts at 5 and your condition says `i > 0; i++`, it will count up forever and crash your program!
> * **Printing `i` vs `j`:** Remember that the outer loop variable (`i`) stays the same for an entire row. The inner loop variable (`j`) changes every single time a number is printed. Use this logic to decide which one to print for each shape.

### Expected Output
```text
1 
1 2 
1 2 3 
1 2 3 4 
1 2 3 4 5 
---------------------------------------
1 1 1 1 1 
2 2 2 2 
3 3 3 
4 4 
5 
---------------------------------------
1 2 3 4 5 
1 2 3 4 
1 2 3 
1 2 
1 
---------------------------------------
5 5 5 5 5 
4 4 4 4 
3 3 3 
2 2 
1 
```

> [!IMPORTANT]
> ### How to submit your activity:

<details>
<summary> If you're using your own VS Code (Recommended):</summary>

```text
1. In your GitHub assignment, open the file with the name of the program that you want to submit.
2. Click the pencil icon ("edit this file") in the right upper corner.
3. Paste the code from your VS Code into GitHub
4. Click "Commit changes" (Green button in right upper corner).
5. Accept/confirm any prompts, and that's it! You've submitted your activity.
```
</details>

<details>
<summary> If you're using GitHub Codespaces:</summary>

```text
1. Whenever you're ready to submit the activity, click on the "Source Control" tab (usually on the left of your screen).
2. Write your Student ID in the Message textbox (above the green "Commit" button). 
3. Click on commit (if prompted to stage changes, click "Yes").
4. Click on the button "Sync changes", accept everything and that's it!
If you didn't get any errors, you've submitted your activity successfully. Otherwise, send me a message with your error.
```
</details>
