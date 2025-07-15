# Welcome to the pipeline_web wiki!

##  Pipeline_web workflow
### 1. Session Management
User logs in (handled by Flask-Login).
Session List is displayed (from data-store and session directory).
User can:
Create a new session (opens modal, saves session, updates list).
Delete a session (confirmation dialog, removes session, updates list).
Select a session (activates session, loads associated runfiles).

### 2. Runfile Management
Runfile Table displays runfile content for the selected session.
User can:
View runfile content (loads file, parses to DataFrame, displays as table).
Edit a row (select row, click edit, opens parameter modal).
Clone a row (duplicates selected row with new index).
Delete row(s) (confirmation dialog, removed from table and file).
Add a new row (via clone or manual entry).
Save runfile (writes DataFrame back to file).

### 3. Parameter Editing
Edit Modal shows parameter fields for the selected row:
Dynamic UI based on instrument (rsr or seq), using configs.
Special handling for pix_list and pix_action:
If pix_list starts with -, pix_action is "Exclude".
If not, pix_action is "Add".
If empty, pix_action is "N/A".
Users can select pixels and action; on save, the correct format is written.
Multi-edit: Users can update a parameter for multiple selected rows at once.

### 4. Job Submission & Monitoring
User can submit jobs for a runfile:
Confirmation modal before submission.
Email validation for notifications.
Job is submitted (threaded backend call).
Status is monitored (user can check job status, see results).
Results can be viewed via a generated URL.

### 5. Notes and Help (under development)
Users can add/edit notes for each runfile (saved as .notes file).
Parameter help is available (toggle help section for parameter descriptions).

### 6. Version Control
Git pull/status buttons allow users to update/check the project repository.
Feedback is shown for success or failure of git operations.

### 7. Data Flow
All table edits are reflected in the DataFrame and saved to disk.
Callbacks keep UI and data in sync.
Special logic ensures correct formatting for fields like pix_list.

### Typical User Workflow
Login → Select/Create Session → View/Edit Runfile Table
Edit Row → Change Parameters (including pixel selection) → Save
Clone/Delete Rows as needed
Submit Job → Monitor Status → View Results
Add Notes or Check Parameter Help
Update Project via Git if needed

