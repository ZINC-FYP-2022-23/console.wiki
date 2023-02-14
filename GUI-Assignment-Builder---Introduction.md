# Introduction

GUI Assignment Builder (aka. _GUI Builder_ for short) provides an intuitive UI for teaching assistants (TAs) to construct a grading pipeline. It's an alternative to writing an [assignment configuration under a YAML format](https://docs.zinc.ust.dev/user/writing-config-yaml.html).

# Entry Points

The GUI Builder UI consists of one page only, which is `/assignments/[assignmentId]/configs/[assignmentConfigId]/gui`.

There are 2 entry points to the GUI Builder:
 - Assignment Configs page (`/assignments/[assignmentId]/configs`)
    - Press the "Add Config" button
 - Course Overview page (`/courses/[courseId]`)
    - In a row of the assignments table, press the three-dots button at the right and press "Reconfigure"

It will show a popup to let the user choose between two editor modes:
 - **YAML Editor Mode** - The old YAML editor UI
 - **GUI Mode (New)** - The new GUI Builder UI

![image](https://user-images.githubusercontent.com/57580593/218705015-3bdf6e48-4ae2-4a05-a52d-5e29315399e0.png)

