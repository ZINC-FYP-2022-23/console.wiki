# GUI Editor User Manual

_GUI Editor_ is a user-friendly graphical user interface (GUI) that lets you easily create or edit assignment configurations on ZINC. It features a node-based editor that allows you to construct the grading pipeline with ease. The GUI Editor is now capable of creating C++ and Python assignments for COMP2011, COMP2012, and COMP2211. 

![image](https://user-images.githubusercontent.com/57580593/226251082-c1411fc2-fe64-44c5-b15f-b328942a0f34.png)

This guide will explain the steps to create an assignment in the GUI Editor.

## Entering GUI Editor

1. Go to the left sidebar and press "Assignments"
2. Select the assignment to configure by pressing the "Configs" button
3. Press "Add Config" button at the top right corner to create a new assignment.
   * If you're editing an existing configuration, you can press the "Configuration #..." row instead.
   ![image](https://user-images.githubusercontent.com/57580593/226252354-f2860e82-cbf8-47e6-8431-050d7c35f154.png)
4. A "Pick Editor Mode" pop-up will show up. Select the **"GUI Mode"** at the right.
5. You will enter the first step of the GUI Editor, which is "General Settings".
   ![image](https://user-images.githubusercontent.com/57580593/226252628-10e80203-ae24-4873-a701-578b26ae1d5b.png)

## Steps in GUI Editor

At the very top of the page, you will see that there are 5 steps that you need to complete.

![image](https://user-images.githubusercontent.com/57580593/226252776-eef5f388-a69f-4380-be8f-a9bd5c1bd894.png)

1. **General Settings** – Overall settings of the entire grading pipeline, submission policies,
and assignment schedule.
2. **Pipeline Stages** - Construct the grading pipeline.
3. **Upload Files** - Upload helpers files, such as driver programs used for grading.
4. **Test Submission** - Test dummy student submissions to test that the grading pipeline is working.
5. **Assign Students** - Release the assignment by assigning students to it.

We will explain each step in the below sections.

## General Settings

![image](https://user-images.githubusercontent.com/57580593/226253675-70fb6ed6-6e8e-4fff-8688-48a6e2cb1f7c.png)

There are 3 sections in this step:
 - **Pipeline Settings** - General configurations across the grading pipeline
   - **Language** - Specify the language, compiler, and the language version of the assignment
   - **Helper Files** - Specify whether the grading pipeline stages can access your helper files (to be uploaded in the "Upload Files" step)
   - **Stage Settings** - Grading pipeline behavior and allocation of computing resources.
 - **Policy** - Grading policy
 - **Scheduling** - Schedule of the assignment

Once you've finished configuring the general settings, press the green "Next" button at the top right corner to proceed to the next step.

## Pipeline Stages

![image](https://user-images.githubusercontent.com/57580593/226254422-21bad48c-f1de-4b74-be61-00d95db13af6.png)

In this stage, you can construct the grading pipeline by specifying the execution order of the pipeline stages in the node-based editor.

### Grading Pipeline

ZINC grades an assignment using a **grading pipeline**.

```
Student submission ──────┐
                         └────►┌───────────────────────┐
                               │                       │
Configuration ────────────────►│    Grading Pipeline   │ ────► Report
                               │                       │
                           ┌──►└───────────────────────┘
Helper files ──────────────┘
```

The grading pipeline is composed of a series of **pipeline stages**, which are executed sequentially. These stages roughly fall into four categories:
 - **Pre-Compile** - Usually performs sanity checks before compiling the student submission. For example:
 - **Compile** - Compiles the student submission
 - **Grading** - Perform grading on the (compiled) submission.
 - **Misc Stages** - Usually for post-grading stages or stages that can be executed anywhere in the pipeline. For example:
    - Score - Accumulates all scores from previous stages

Here's what a typical C++ assignment's grading pipeline would look like:

![image](https://user-images.githubusercontent.com/57580593/226258825-4f005f1b-d6c0-4172-beb0-588ff54d247e.png)
 
1. File Structure Validation - Ensures the student submission has a correct file structure
2. Diff With Skeleton - Checks if the student accidentally submitted the skeleton code package
3. Compile - Compiles the student's files and your helper files (e.g. a `main.cpp` program to perform grading) to an executable (e.g. `a.out`)
4. Standard I/O Test - Runs the executable with different command-line arguments and/or standard input and test whether it outputs correctly
5. Score - Accumulates the score from "Standard I/O Test" and optionally normalizes it to 100.

### Constructing the Pipeline

To construct your grading pipeline:

1. Drag a stage block from the "Add New Stage" panel and drop it into the canvas.
   ![Kazam__00000](https://user-images.githubusercontent.com/57580593/226268948-7218fb32-ac5e-4086-8e92-e6199b79bfa2.gif)
2. To connect two blocks, drag from the right handle of a block to the left handle of another block
   ![Kazam__00000](https://user-images.githubusercontent.com/57580593/226269125-c005acf7-5b57-4fee-af81-8010b6e5bce6.gif)

To configure a stage, click on a stage block in the canvas. The corresponding stage settings panel will show up below the canvas.

To tidy up the layout of the graph, you can press the blue button at the top right corner of the canvas:

![Kazam__00000](https://user-images.githubusercontent.com/57580593/226269929-06e7b007-3f8c-404e-aed0-39da9aed2083.gif)

## Upload Files

![image](https://user-images.githubusercontent.com/57580593/226270271-78342ce2-c69b-4768-af09-562cea4bc9d5.png)

This step lets you upload helper files of this assignment:
 - **Additional files used for grading** - Driver programs to grade the student submission
    - e.g. A `main.cpp` file that accepts command-line arguments to specify which test case to run
 - **Files gave to the students** - Skeleton code of the assignment
    - You should upload the skeleton code if your grading pipeline has a "Diff With Skeleton" stage
 - **Files that the students need to submit** - Files that students should submit

## Test Submission

![image](https://user-images.githubusercontent.com/57580593/226271810-75986991-4ed6-4961-80fb-9e5694803f24.png)

This step lets you upload dummy student submissions. ZINC will grade the dummy submissions as if a student submitted them. To ensure that the grading pipeline works correctly, you can upload this assignment's solution and see whether this submission gets a full mark in the grade report.

Depending on the assignment's complexity and ZINC's usage, it may take from 15 seconds to a few minutes for the grading report to generate.

## Assign Students

![image](https://user-images.githubusercontent.com/57580593/226274685-a7f2b9fb-7fa6-4892-9ed0-b529f3e66138.png)

This is the final step of the GUI Editor, where you will assign students from different sections to this configuration. After assigning, the student will see the assignment after the announcement date (previously set in General Settings).

After you're done, press the "Done" button at the top right corner.

![image](https://user-images.githubusercontent.com/57580593/226274934-eddc6fd2-637f-496b-bd11-1f95f22d51e2.png)

You may toggle the "Trigger regrading" switch if you have edited an existing assignment configuration and you'd like to regrade the student submissions.