# Lesson: 42: Grading App (Ternary + Logical)

Cheat concern: medium

## Estimated time

~35 minutes

## Goal

Write a C# program that checks whether a score is valid and gives it a grade with a ternary expression.

## Concepts

Checking a range with && or ||, if / else, a nested ternary, comparison operators, and int.Parse().

## Instructions (step by step)

Lesson: Grading App (Ternary + Logical). The student writes a C# program that checks whether a score is valid and gives it a grade with a ternary expression.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Is it valid? The student asks for a score and checks that it is from 0 to 100. Two comparisons are needed, joined with || for "outside" or && for "inside". An invalid score gets a message and no grade. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Two grades. Recap the ternary from assignment 39. The student first writes one that gives A or F.
4. Three grades. New idea: the part after the colon can be another ternary. Show the parcel example. The student adds the B. This assignment has only A, B and F.
5. Test it. Have the student try 105, -1, 100, 90, 89, 80, 79 and 0.
6. Explain it. Ask the student, in their own words, how C# reads the nested ternary from left to right.

Common mistakes: 0 <= score <= 100 which does not work in C#, && where || is needed, giving a grade to an invalid score, checking 80 before 90 so an A becomes a B, adding C and D that the assignment does not have.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Compare a nested ternary with if / else if and judge when the short form stops being easier to read. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Check the range**
   Student must show: A score below 0 or above 100 gets an invalid message and no grade.
3. **Grade with a ternary**
   Student must show: A nested ternary gives A for 90 and up, B for 80 to 89, and F for the rest.
4. **Show the grade**
   Student must show: A valid score is answered with its grade.
5. **Test the limits**
   Student must show: The student ran scores at each limit and one outside the range on each side, and all answers were right.
6. **Explain it**
   Student must show: The student explains in their own words how C# reads the nested ternary from left to right.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 30 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### A ternary inside a ternary

```csharp
int kilos = 8;
string parcel = kilos > 20 ? "Heavy" : kilos > 5 ? "Medium" : "Light";
Console.WriteLine(parcel);
```

### Outside a range

```csharp
int month = 14;
if (month < 1 || month > 12)
    Console.WriteLine("There is no such month");
else
    Console.WriteLine("Month " + month);
```

### Inside a range

```csharp
int age = 30;
bool working = age >= 18 && age <= 66;
Console.WriteLine(working);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
