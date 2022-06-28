Welcome to the student's guide to clean code development using GitHub! This page aims to set a clear path so that, once you have completed all the tasks, you will have all the tools you need to develop high-quality code for Swan.

_**Note:** this guide was originally written for students enrolled at UPC's ESEIAAT, coursing either GRETA or GREVA. If you are not enrolled there, this guide may also be useful for you -- just replace the "Estructures Aeroespacials" code for some other code you have developed and you will be set!_

# Task 1 - Setting up the tools

## Description
The goal of this week is to do your first steps. It mostly involves setting up the tools you will be working with, so it is important that you take your time to gossip around. You will learn how to:

1. Set up your GitHub account and GitHub Desktop
2. Create your first repository using code you have previously written.

## To-do
Create a small report showing what you have done.
1. Get familiarized with GitHub. Look around the "Code" and "Pull requests" tabs. Briefly explain **what** GitHub is and what it is **used** for.
2. Explain the **differences** between GitHub and Git.
3. Create a **GitHub account** and **install GitHub Desktop**. 
5. Create a repository of the code you developed in the _Estructures Aeroespacials_ subject. Include a **link to your repository**. Take a look at the [basic Git commands](https://git-scm.com/docs) and see how they are implemented in GitHub Desktop.
6. Include a **screenshot** of GitHub desktop where you have committed (but not yet pushed) a change, and where you have changed two files, but those changes are not yet commited. Explain the **differences** between **committing** and **pushing**.
7. Create a **branch** of your repository. Make some small changes while in this branch and push them. Open a **pull request**.
8. Explain any difficulties that you have encountered in the process

# Task 2 - Object-oriented programming and clean code in MATLAB

## Description
This week you will learn about:
1. Object-oriented programming in MATLAB
2. Clean coding practices in MATLAB

It is important that, when you develop any code, you follow the guidelines that had been put in place by previous developers in order to ensure coherence. Since Swan uses object-oriented programming and clean code, it is important that you take time to familiarize yourself with these concepts.

## To-do
Create a small report showing what you have done.
1. Research what the object-oriented programming is, and compare it with other programming paradigms. Explain the fundamentals of OOP.
2. Explain what **composition** and **inheritance** are. Explain **why** using composition is preferrable over inheritance.
3. Explain what the different **types of data access** are. Explain why favoring **private** properties and methods is considered a **good coding practice**.
4. [This code](https://github.com/SwanLab/Swan/blob/master/FEM/computemasterslave.m) and [this code](https://github.com/SwanLab/Swan/blob/c1bfb2a22b5e17a3bcadd77b45bc0614f4152199/FEM/Preprocess/MasterSlaveRelator.m) perform similar actions, but the second follows an object-oriented approach. Explain the **difference** between the private methods in lines 31-75 and the method in line 81 (_hint: look at lines 29 and 79_).
5. Take a look at [this class](https://github.com/SwanLab/Swan/blob/c1bfb2a22b5e17a3bcadd77b45bc0614f4152199/FEM/Preprocess/MasterSlaveRelator.m), [this class](https://github.com/SwanLab/Swan/blob/master/FEM/Problem/ElasticProblem.m) and [this class](https://github.com/SwanLab/Swan/blob/01036402f3bf9ba6bca3461d343c46f81005ca03/FEM/Mesh/Symmetrizer.m). **List** all the design patterns that you notice, as well as any clean code practices you find.
6. Create a **_Solver_ class** in MATLAB, which will act as the parent class of two types of Solver: **Direct** and **Iterative**. Implement these classes as well. **Replace** the solving process in your code with the new Solver class. 

# Task 3 - Test-driven development

## Description
An important aspect of Swan is that tests are the main driving force of the development. Setting up benchmark cases as tests and then ensuring that this code always passes these tests is Swan's bread and butter. This week you will:
1. Learn about unit testing
2. Set up your own tests

## To-do
1. Explain what **unit testing** is, and why it is useful to devote some time to create such tests.
2. **Create various tests** for your code (remember that units you test can have various scopes!). Explain which tests you have created and **why**, as well as how you have **validated** that the results are accurate.
3. Run a **code coverage analysis** within MATLAB using the tests you have created. Comment on the results you have obtained: are they good enough?

# Task 4 - Code refactoring
## Description
It is time to put into practice what you have been learning this past weeks. This week you will
1. Learn about code refactoring
2. Refactor your own code

## To-do
1. **Refactor** the **tests** you had previously created so that they follow an **object-oriented** approach.
2. **Refactor** your _Estructures Aeroespacials_ code to follow an **object-oriented** approach. Ensure that all tests still pass.
3. After an initial refactoring, work on applying **clean code practices** to ensure readability and maintainability.
4. **Explain** which **strategy** you followed to refactor the code, which **roadblocks** you hit and how you **overcame** them.