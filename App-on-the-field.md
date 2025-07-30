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

## Team and Supervisor DataRun Form Templates

- [team-form-template.json](https://github.com/Hamza-ye/larvicide-2024/blob/main/team-form-template.json)
- [supervisor-form-template.json](https://github.com/Hamza-ye/larvicide-2024/blob/main/supervisor-form-template.json)

## Campaign Forms (DataRun Android App Screenshots)

**Touching on a few highlights:**

- Forms can be localized in a user language based on his configuration, which he can change.
- Repeated sections (form rows) can be added or removed depending on how many entries the team needs to submit.
- When saving or exiting the form, a dialog pops up asking whether to mark the form as final or keep it as a draft. Forms marked as final will show up with the sync button, ready to be synced to the server when online.

### Team Form 

| ![TeamForm1](https://github.com/user-attachments/assets/98cf1d3a-f49e-4c4b-ab70-a7acbbeb50ed) | ![TeamForm2](https://github.com/user-attachments/assets/ffb381e7-aac2-43fd-891e-80558341cd6e) | ![TeamForm3](https://github.com/user-attachments/assets/59236571-7881-47fc-a14b-9bb0bff78723) |
|:-------------------------:|:-------------------------:|:-------------------------:|
| ![TeamForm4](https://github.com/user-attachments/assets/787a9339-83ac-46ad-a887-d340fc21fa84) | ![Screenshot_20240923-011313](https://github.com/user-attachments/assets/0e178b42-1ebe-4438-8cdf-b294ad23b513) |

### Supervisor Forms

- Supervisors have two forms: one for browsing and managing their team's submissions (approve, delete, review, correct, etc. based on authorizations), and another for submitting their own data.

| ![Image1](https://github.com/user-attachments/assets/a81a4366-3d3a-45fc-96b5-fd52d9defd5b) | ![Image2](https://github.com/user-attachments/assets/5d397cc3-38bd-4fae-9baa-ff38b6aad003) |![Image3](https://github.com/user-attachments/assets/8cf83c49-a3ca-4a21-b7dc-fc8475abf52f) |
|:-------------------------:|:-------------------------:|:-------------------------:|
| ![Image4](https://github.com/user-attachments/assets/dabc125c-71aa-4e2e-adf0-aa479aefb639) | ![Image3](https://github.com/user-attachments/assets/bf248efa-e87c-4fe0-a654-f44a5b51bb9e) |

## Dashboard Setup


### Dashboard Setup and Back-end API enhancement needed:

NMCP not only needs to visualize data in dashboards but also requires the data in different formats and structures. They have various audiences, and each group needs the data presented in specific ways. I created a Power BI dashboard and set up a Pentaho transformation pipelines that fetches data from the API, applies different transformations, and dispatches the data in suitable formats.

| ![Image1](https://github.com/user-attachments/assets/a72c811e-d195-4d02-bd5b-bee6c01d0e8c) | ![Image2](https://github.com/user-attachments/assets/bc491d80-58b1-41dc-a8f0-e35b107b729a) |
|:-------------------------:|:-------------------------:|

#### Difficulties Faced:
Querying the API wasn’t flexible enough to meet all the requirements. For example, when I needed data for a specific administrative level (e.g., districts, level=2), I had to fetch all the data and filter it manually by level. Initially, I thought about adding a simple filter argument for `level` in the controller. But then, I realized I also needed to filter by parent-level entities, related entity properties, or other dynamic properties.

I needed a more flexible solution, but because the campaign is short (6 days), I didn’t have much time to overcomplicate it. I need something simple but adaptable, allowing for future expansion when more complex scenarios come up.

### Making the API More Flexible

The current version of DataRun uses both MongoDB and PostgreSQL. Core entities like OrgUnits, Users, and Warehouses are stored in PostgreSQL, while fieldwork entities and data collection forms are in MongoDB to allow more flexibility.

To design an API that handles flexible filtering, selection, paging, and hierarchy-based queries across both databases, I decided to look at existing solutions like DHIS2 and KoboToolbox for inspiration. 

### Flexible Query Structure Inspiration

KoboToolbox offers flexible API querying and filtering mechanisms, which are similar to my needs but more focused on data collection. Unlike GraphQL or OData approaches, Kobo uses a RESTful API and MongoDB-like query structures. Here are some examples of how it works:

- **Querying Submissions:**
```http
GET /api/v2/assets/<asset_id>/submissions/?query={"field_name": {"$eq": "value"}}
```

- **Selecting Specific Fields:**
```http
GET /api/v2/assets/<asset_id>/submissions/?fields=["field1", "field2"]
```

- **Complex Filtering:**
```http
GET /api/v2/assets/<asset_id>/submissions/?query={"age": {"$gte": 18}}
```

Adapting a similar approach for handling dynamic data in Data collection, which is stored in MongoDB. This approach works well for data submissions since forms don’t follow a fixed structure. For system entities (which follow a common structure), providing more complex queries for scenarios we already know we need.

_time is limited, I need to focus on implementing only the parts we need to get things up and running._

---

### Next Steps:
sharing more details In future wikis...