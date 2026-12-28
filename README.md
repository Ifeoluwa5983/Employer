# Employer

A small Java classroom exercise (package `classwork`) that models an employee with a name and salary.

## What it does

- `Employer` stores a first name, last name and salary, with getters and setters for each.
- `getMonthlySalary()` returns 10 percent of the stored salary (and overwrites the stored salary with that value).
- `getYearlySalary()` returns the stored salary multiplied by 12.
- `EmployerTest` has a `main` method that creates an `Employer` and prints the name and salary values.

## Running it

Prerequisites: a JDK.

Both files are in package `classwork`, so put them in a matching folder before compiling:

```bash
mkdir -p classwork
cp Employer.java EmployerTest.java classwork/
javac classwork/*.java
java classwork.EmployerTest
```
