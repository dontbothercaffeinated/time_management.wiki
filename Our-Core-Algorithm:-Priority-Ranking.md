# Basic Overview

The core functionality of the algorithm depends on a concept from Statistics called 

## Z-Scores: Comparing Two Data Points, based in different units, Together.

Z-scores are an ideal method for comparing two data points measured in different units because they normalize the values relative to their respective distributions. By expressing each data point in terms of how many standard deviations it is from its mean, z-scores eliminate the influence of differing units and scales. This allows for a direct and meaningful comparison, highlighting which value is more extreme within its own context.

## Why our algorithm matters

When ranking assignments, our algorithm considers two different metrics: minutes until the due date and total minutes worked. Although both are measured in minutes, they represent fundamentally different dimensions of the data—time remaining reflects urgency, while time worked reflects effort. To combine these metrics meaningfully, we use z-scores, which measure the relative extremeness of each value within its respective category. By converting both metrics to z-scores, we standardize them, removing scale and unit dependencies. This allows us to mathematically combine the z-scores for minutes until due and minutes worked, producing a ranking that meaningfully reflects both urgency and effort relative to all other assignments.

If we were to rank assignments by directly combining the raw minutes stored in the database, we would encounter several problems. Since the two metrics exist on different scales, the resulting values would heavily skew towards whichever metric has a naturally higher magnitude or variance. For example, if the minutes until due date are typically in the thousands and minutes worked are in the hundreds, the due date metric would dominate, rendering the contribution of effort negligible. This imbalance would lead to rankings that fail to capture the true priority of assignments.

By using z-scores, our strategy ensures a fair and unbiased comparison of the two metrics, regardless of their original scale. The z-scores reflect how extreme each value is relative to the other assignments, allowing us to combine them into a single priority score that balances urgency and effort effectively. This approach provides a superior ranking system that is robust, meaningful, and ensures each metric contributes appropriately to the final ranking.

## How we use the algorithm

Our algorithm ranks assignments from greatest to least priority by combining z-scores for two critical metrics: minutes until the due date and total minutes worked. Assignments with a lower z-score for minutes until due (indicating high urgency) and a higher z-score for total minutes worked (indicating low effort so far) are prioritized. By summing these standardized scores, we derive a composite ranking score for each assignment. The result is an ordered list where the most critical assignments—those requiring the most immediate attention—are ranked at the top. This ranking encourages users to focus on tasks that are both urgent and under-worked.

For example, consider an educational context where assignments are for different courses, such as "Mathematics," "English," and "Science." Suppose the Mathematics assignment is due in 2 days with only 30 minutes logged, the English assignment is due in 5 days with 120 minutes logged, and the Science assignment is due in 1 day with 60 minutes logged. Without standardization, these metrics are difficult to compare. However, using z-scores for time left and time worked, the algorithm normalizes these values relative to other assignments in the database. This ensures that the rankings logically reflect the most important assignment to work on at any given moment, balancing urgency and effort.

The result of this process is a system that ensures users log time on tasks that require the most attention, unless they deliberately choose otherwise. By focusing on the highest-priority tasks, users effectively manage their workload, addressing the most critical needs at the right time. This intelligent ranking provides structure and eliminates guesswork, helping users achieve better outcomes with minimal effort.

## How we add precision to our base algorithm to empower users with specific use cases

Our base algorithm depends on a due date and total time logged on a task. For now, we find these variables constant with all use cases. If we're wrong in our assumption, please, contact us.

Every use-case can benefit from additional variables in the ranking algorithm. For example, the higher education use case can benefit from a variable expressing course syllabus grade values for each assignment. In a corporate setting, revenue can be attached to each project (assignment.) When incorporated into the algorithm, these additional case-specific variables provide added precision in the priority ranking algorithm.

Our roadmap has us constantly working on our core algorithm for our higher education use case. We plan on releasing a broader application in the future, allowing for the implementation of custom variables. This application will also move past the higher education branding allowing users to apply the solution to their use case without confusion.

In the meantime, you can contact us if (a) you would like help adapting our basic use case to your complex needs (b) would like to talk about our algorithm to make your own implementation.

# Detailed Breakdown

The accumulated priority value (rolled over priority) doesn't require continual calculations in order to be maintained. There are two variables being used to calculate assignment priority. One of them has a value that is constantly changing, requiring no user input. Unless there is a change to a due-date or a new assignment is added, providing a new due date, we can assume that due dates are approaching at the same rate. 

Accumulated priority values are calculated every time there is a user action that impacts the calculation. This is important because these points of action are when the numbers take a different course, and the only way to preserve the level of priority and time in which the priorities were present is to lock in the progress when something changes.

Any action that alters the underlying dataset of assignments and their attributes will change the z-scores. 

Two different changes matter. Both of these values are present for each assignment. Each one gets its own z-score. In order to get its z-score, it considers the data set of the values for this variable for all assignments:
- time_until_due_date: calculated as seconds until the due date is reached.
- total_time_worked: calculated as seconds that have been worked.

User actions that force a value to be added to the previous accumulated priority value for each assignment in the assignment database include:
- Adding a new assignment (time_until_due_date: adds a new date which changes the data set which changes z-scores)
- Updating an existing assignment (time_until_due_date: changes the position of the current assignment in the curve and changes the z-scores for all other assignments)
- Deleting an assignment (time_until_due_date: changes the z-scores by modifying the data set)
- Logging new time worked on an assignment (total_time_worked: changes the z-scores by modifying data set and changing position in the curve) 
- Deleting a course (time_until_due_date & total_time_worked: deletes all assignments related to the course. Same changes observed as "Deleting an assignment" but based on multiple deletions)

The priority ranking is the same when it was last set and right before the next qualifying action is taken, regardless of how much time is elapsed. Thus, we store the priority rankings for each assignment each time a qualifying action is taken. That ranking is used next time a qualifying action is taken in order to get the accumulated priority for each assignment by using the past stored priority ranking with the time elapsed since the last qualifying action to get the amount of accumulated priority to add to the variable in the assignment in the assignment database. After the accumulated priority is added, a new priority ranking is stored for next time. Priority rankings represent a specific point in time, the last time a qualifying action was taken, and accumulated priority values represent the sum of many past calculations.

This algorithm is designed to calculate and rank the priority of assignments based on two key data points: due dates and logged time worked, both expressed in seconds. The algorithm uses z-scores to normalize the data and determine priority, where more negative values indicate higher priority. The steps and rationale for calculating the final priority score are outlined as follows:

## 1. Understanding the Variables

- **Due Date (Total seconds until due date):** This represents how much time is left before the assignment is due. The earlier the due date, the more negative its z-score, indicating higher urgency.
- **Logged Time Worked (Total seconds worked):** This reflects the time already spent working on an assignment. If the logged time is short relative to the expected time, its z-score will be more negative, signaling the need for more attention to the task.

Both the due date and logged time worked are converted to z-scores using the standard formula for z-score calculation:

![image](https://github.com/user-attachments/assets/166daee0-910d-4a4c-a9f5-fd2a7e052ac8)

where 𝑋 is the value (e.g., seconds until due date or seconds worked), 𝜇 is the mean, and 𝜎 is the standard deviation of the data set. Z-scores normalize these values across all assignments, enabling comparison.

## 2. Handling the Directionality of Z-Scores

Since the algorithm ranks assignments based on priority, more negative z-scores indicate higher priority. This is true for both due date and logged time worked.

- **Due Date:** A more negative z-score means the assignment is closer to its due date, implying higher urgency.
- **Logged Time Worked:** A more negative z-score means that the assignment has relatively less time worked on it, indicating that more effort is required.

When additional variables are introduced (e.g., assignment complexity, resource availability), users must confirm whether the original z-scores need to be inversed. If not inversed, the more negative the z-score, the higher the priority.

## 3. Priority Score Calculation

The priority score for an assignment is calculated by aggregating the z-scores of each variable (e.g., due date, time worked) in a cumulative manner. The steps are as follows:

1. Start with the first z-score (due date or logged time worked).
2. Add the next z-score in sequence, updating the priority score each time.
3. Repeat until all relevant z-scores have been added. The final sum represents the total priority score for the assignment.

The cumulative priority score is thus the summation of the z-scores for each assignment variable, indicating the relative urgency and effort required. A more negative priority score means the assignment requires higher priority.

## 4. Snapshot and Time Allocation

To manage the distribution of work over time, snapshots of the priority scores are taken at regular intervals, such as every minute. This allows the system to adjust the allocation of work time based on current priority.

The frequency of these snapshots depends on the average rate of change in the assignment priority scores. For example, if a student typically works on a task for 25 minutes, a minute-by-minute snapshot frequency might be excessive. However, this default frequency ensures responsiveness for scenarios with faster-changing priorities.

- **Time Proportionality:** At each snapshot, the total available time (e.g., one minute) is divided proportionally among assignments based on their relative priority scores. Assignments with more negative priority scores will receive a larger share of time in the next snapshot.

## 5. Future Implementations

Future updates may introduce more frequent updates to the snapshots (e.g., less than a minute) for use cases where tasks or assignments change in priority more dynamically. These updates will require careful consideration of the granularity needed to accurately reflect the changing priorities while balancing system efficiency.

## 6. Use Cases and Flexibility

This algorithm can be adapted to a variety of educational settings, especially where students are managing multiple assignments with varying levels of urgency and effort. By using z-scores, the algorithm accounts for the overall distribution of due dates and time worked, allowing for an optimized and adaptive prioritization of assignments.

This approach provides an advanced method for prioritizing assignments based on objective metrics (due dates and time worked), ensuring that resources (e.g., student work time) are allocated efficiently. Through cumulative z-scores and time snapshots, the algorithm can dynamically adjust as new data is added, helping to maintain a balanced workload that reflects both urgency and effort needed.