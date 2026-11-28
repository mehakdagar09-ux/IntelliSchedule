# IntelliSchedule – Smart Task Scheduling and Resource Allocation

## Project overview
IntelliSchedule is a beginner-friendly browser dashboard for adding tasks and scheduling them using Greedy and Dynamic Programming approaches.

## Features
- Add and delete tasks
- Set start time, finish time, priority, and required room
- Run Greedy scheduling (earliest finish time)
- Run weighted interval scheduling using Dynamic Programming (maximum total priority)
- Compare selected task counts and total priority scores
- Load sample tasks for demonstration

## Technologies
HTML, CSS, JavaScript. No database or package installation is required.

## How to run
1. Open this folder in Visual Studio Code.
2. Open `index.html`.
3. Right-click inside the editor and choose **Open with Live Server** (if Live Server is installed), or open `index.html` directly in a web browser.

## Important assumption
Each task uses one resource (Room A or Room B). Tasks assigned to the same resource cannot overlap. The Greedy algorithm prioritizes earliest finish time; Dynamic Programming maximizes the sum of task priorities for non-overlapping tasks.

## Complexity
- Greedy: O(n log n) per resource, including sorting.
- Dynamic Programming: O(n²) per resource in this implementation, including predecessor lookup.
