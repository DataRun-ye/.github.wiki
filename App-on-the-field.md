# Testing the App on a Large-Scale Campaign

NMCP is currently testing the app in a large-scale larvicide spray campaign across 8,000 villages. The campaign covers 6 governorates and 38 districts, with 40 teams and 14 supervisors involved. Official and community groups will also participate alongside them.

The teams are targeting anopheles mosquito breeding sites in each village. Every team is assigned a group of villages from the 8,000, and they will report on the breeding sites they target. Supervisors will give summaries of their team's progress, as well as community and official participation.

We’re still in the early stages of building the front end to manage the submitted data, analyze it, and display it. For now, I’ve set up a temporary Power BI dashboard that connects to the DataRun API to help the operations team track progress.

The app is installed with 40 teams and 14 supervisors submitting data daily.

Working on the app a week before the campaign started was tough and intense, but I learned a lot from the experience. Despite the pressure, it was a great experience, and I’ll write more about it in other posts that will reference this one.

## Campaign Forms Created in DataRun

### Team Form:

A daily report on the team's work, usually targeting multiple breeding sites in one village.

![image](https://github.com/user-attachments/assets/3aad0143-26f4-4859-a5eb-77deb7701d97)


### Supervisor Form:

![image](https://github.com/user-attachments/assets/ada7cafb-b419-4053-9848-5bbba0705851)

## DataRun Structure for This Campaign

This is a good time to describe how the current DataRun setup manages the campaign’s data.

### DataRun Main Entities (PostgreSQL DB)

- **Project**: Each department’s efforts can be a project. For example, ITNs mass distribution and this larvicide campaign are both projects with activities carried out periodically.
- **Activity**: Holds one or more project activities. Each activity has assigned teams, targets from `OrgUnits`, and `DataForms` for progress tracking.
- **OrgUnit**: Represents locations in a parent-child structure (Governorate, District, Village, etc.), currently with over 10,000 records.
- **Team**: Follows a tree structure like `OrgUnit`, with supervisor teams managing others below them.
- **Assignment**: Links `Team`, `OrgUnit`, and `Activity`, showing planned targets and schedules.
- **User**: Stores user accounts. Teams are assigned in the field, and supervisors link users to their teams. Once linked, users can access team activity, assigned `OrgUnits`, and submission forms.

### DataRun Data Collection Entities (MongoDB)

- **DataForm**: Defines form templates, similar to DHIS2 event structures or ODK XLS definitions.
- **DataFormSubmission**: Represents submitted form instances with data.

## Larvicide Campaign Setup in DataRun

- `OrgUnits` were uploaded.
- Two activities were created: one for field teams and one for supervision.
- 54 teams were created (40 field teams, 14 supervisors).
- Supervisors were assigned to districts, and teams to villages through assignments.
- Two form templates were created, mirroring the paper forms:
...
---

More details and challenges faced will be included in future posts...