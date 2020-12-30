# Introduction
In order to log in to the system as an administrator, go to the address “/ admin”

The main menu of the admin panel consists of three items

* Skills - skill management
* Security - system security settings
* Job Positions - Job List

# Skills

The “Skills” menu item is designed to manage the skills for which the system participants will be assessed.

Skills are classified into two types:

* Soft skills
* Technical skills (hard skills)

## Soft skill

Soft skills - flexible skills or soft skills - a complex of non-specialized, important for a career over professional skills that are responsible for successful participation in the work process, high productivity and are cross-cutting, that is, they are not related to a specific subject area. Flexible skills, in contrast to professional skills in the traditional sense, do not depend on the specifics of a specific job, are closely related to personal qualities and attitudes (responsibility, discipline, self-management), as well as social skills (communication, in particular, listening; teamwork, emotional intelligence) and managerial skills (time management, leadership, problem solving, critical thinking).

In the system, a skill can be assigned to each role. After installing **fixtures**, the system has the following set of skills assigned to roles

| Text           | Role     |
| :------------- | :---------- |
| Is he a good product owner? | ROLE_PRODUCT_OWNER |
| Is the product owner good at feedback?   | |
| Is he a good customer?   | ROLE_CUSTOMER |
| Is the customer good at describing tasks?   | |
| Is he a good team leader?   | ROLE_TM |
| Is the team good at leading the team?   | |
| Is he a good developer?   | ROLE_DEVELOPER |
| Is the developer responsible?   | |

You can create your own role and assignee any skill you want. Any time you can create your own skill.

A user with the “Administrator” role can manage flexible skills. To create a flexible skill, go to the "Soft skills" section and click on the "Create Skill" button. On the page that opens, you must enter the question that will be asked when assessing flexible skills, and then select a role. All users with this role will be asked this question during the assessment.

The created question can be edited or deleted using the icons located in the table with a general list of all questions.

## Technical skills (hard skills)

Technical skills (hard skills) - hard or tough skills - technical abilities or skill sets that are easy to quantify and which can be clearly demonstrated

In the system, a skill can be assigned to each role. After installing **fixtures**, the system has the following set of skills assigned to roles

| Text           | Role     |
| :------------- | :---------- |
| Did the team leader code review? | ROLE_TM |
| Did team lead run CI?   | |
| Is developer good at code writing?   | ROLE_DEVELOPER |
| Is developer good at code style?   | |

A user with the “Administrator” role can manage technical skills. Building hard skills is exactly the same as building flexible ones.

# Security

Security is configured in the following sections

* Permission manager
* Role manager
* User manager

## Permission manager

After installing **fixtures**, the following set of permissions appears on the system

| Machine name   | Title       |
| :------------- | :---------- |
| can_create_soft_skill | Create soft skill |
| can_update_soft_skill | Update soft skill |
| can_delete_soft_skill | Delete soft skill |
| can_create_technical_skill | Create hard skill |
| can_delete_technical_skill | Delete hard skill |
| can_update_role | Update role |
| can_be_admin | Can be admin |
| can_create_team | Create team |
| can_add_member_to_team | Add member's team |
| can_delete_member_from_team | Remove member's team |
| can_create_project | Create project |
| can_see_manage_task | Can see manage task |
| can_create_task | Create task |
| can_see_manage_team | Can see manage team page |
| can_see_manage_project | Can see manage project manage page |
| can_see_all_tasks | Can see all tasks |
| can_be_product_owner | Can be product owner |
| can_update_task | Can update task |
| can_delete_task | Can delete task |
| can_see_my_created_tasks | Can see my created tasks |
| can_mark_teamlead | Can mark teamlead |
| can_mark_developer | Can mark developer |
| can_mark_customer | Can mark customer |
| can_see_all_my_project_tasks | See all the tasks that were assigned to the team members of all the projects that I created |
| can_see_all_my_project_tasks_except_me | See all the tasks of all members of the teams I created, except for those that were assigned to me |
| can_be_customer | Can be customer |
| can_mark_developer | Can mark developer |
| can_mark_product_owner | Can mark product owner |
| can_see_tasks_assigned_to_me | See all the tasks that were assigned to me |
| can_see_my_team_tasks | See all my tasks from all teams where I am a member |
| can_be_teamlead | Can be a team leader |
| can_see_all_members_tasks_from_teams_where_i_participated | See all tasks of all participants where I am a participant |
| can_be_developer | Can be developer |
| can_see_activity_in_dashboard | Can see activity in feed in dashboard |
| can_create_own_goal | Can create own goal |
| can_update_own_goal | Can update own goal |
| can_delete_own_goal | Can delete own goal |
| can_see_other_goals_in_profiles | Can see others goals in profiles |
| can_view_my_profile | Can view my profile |
| can_edit_my_profile | Can edit my profile |
| can_create_job_position | Can create job positions |
| can_update_job_position | Can update job positions |
| can_delete_job_position | Can delete job positions |
| can_see_detail_task | Can see detail tasks |
| can_generate_mark_report | Can generate mark report |

In order to create a permission, you need to click on the "Create permission" button located at the top of the list of permissions

If it becomes necessary to remove a permission, then to accomplish this you need to click on the trash can icon located next to the name in the table with a general list of all permissions

## Role manager

Role manager is a part of the security module where system roles are created and configured. After successfully deploying the project and installing pre-prepared data (**fixtures**), the following roles appear in the system

| Role | Description |
| --- | --- |
| ROLE_ADMIN | Admin |
| ROLE_PRODUCT_OWNER | Product owner |
| ROLE_CUSTOMER | Project manager |
| ROLE_TM | Teamlead |
| ROLE_DEVELOPER | Developer |
| ROLE_USER | System role |

These are just boxed versions of roles that do not have to be present in the system (except for the administrator and the regular user). The system allows you to create your own roles and assign them permissions created by the administrator

In order to create a role, you need to click on the "Create role" button located at the top of the page with a list of roles

**An important factor when creating a role is the fact that any role name must start with the "ROLE_" prefix.**

One or more permissions can be assigned to any role. You can do this on the role management page. In order to open the role management manager, you need to click on the tool icon located opposite the role name in the general list

After installing the **fixtures**, each role described above has the following set of permissions

| ROLE_ADMIN |
| --- |
| can_create_soft_skill |
| can_update_soft_skill |
| can_delete_soft_skill |
| can_create_technical_skill |
| can_delete_technical_skill |
| can_update_role |
| can_be_admin |
| can_see_activity_in_dashboard |
| can_see_other_goals_in_profiles |
| can_delete_own_goal |
| can_update_own_goal |
| can_create_own_goal |
| can_edit_my_profile |
| can_view_my_profile |
| can_delete_job_position |
| can_update_job_position |
| can_create_job_position |

| ROLE_PRODUCT_OWNER |
| --- |
| can_create_team |
| can_add_member_to_team |
| can_delete_member_from_team |
| can_create_project |
| can_see_manage_task |
| can_create_task |
| can_see_manage_team |
| can_see_manage_project |
| can_see_all_tasks |
| can_be_product_owner |
| can_update_task |
| can_delete_task |
| can_see_my_created_tasks |
| can_mark_teamlead |
| can_mark_developer |
| can_mark_customer |
| can_see_detail_task |
| can_generate_mark_report |
| can_view_my_profile |
| can_edit_my_profile |
| can_create_own_goal |
| can_update_own_goal |
| can_delete_own_goal |
| can_see_other_goals_in_profiles |
| can_see_activity_in_dashboard |

| ROLE_CUSTOMER |
| --- |
| can_see_all_my_project_tasks |
| can_see_all_my_project_tasks_except_me |
| can_be_customer |
| can_mark_teamlead |
| can_mark_developer |
| can_mark_product_owner |
| can_see_detail_task |
| can_view_my_profile |
| can_edit_my_profile |
| can_create_own_goal |
| can_update_own_goal |
| can_delete_own_goal |
| can_see_other_goals_in_profiles |
| can_see_activity_in_dashboard |

| ROLE_TM |
| --- |
| can_see_tasks_assigned_to_me |
| can_see_my_team_tasks |
| can_be_teamlead |
| can_see_all_members_tasks_from_teams_where_i_participated |
| can_mark_developer |
| can_mark_customer |
| can_mark_product_owner |
| can_see_detail_task |
| can_generate_mark_report |
| can_view_my_profile |
| can_edit_my_profile |
| can_create_own_goal |
| can_update_own_goal |
| can_delete_own_goal |
| can_see_other_goals_in_profiles |
| can_see_activity_in_dashboard |

| ROLE_DEVELOPER |
| --- |
| can_see_tasks_assigned_to_me |
| can_be_developer |
| can_mark_teamlead |
| can_mark_customer |
| can_mark_product_owner |
| can_see_detail_task |
| can_view_my_profile |
| can_edit_my_profile |
| can_create_own_goal |
| can_update_own_goal |
| can_delete_own_goal |
| can_see_other_goals_in_profiles |
| can_see_activity_in_dashboard |

In order to assign a particular permission to a certain role, you need to click on the "Attach permission" button located at the top of the list of all assigned permissions for the selected role. Having chosen the desired resolution, you must click on the "Save" button. In order to unpin the permission from the role, you need to click on the trash can icon located opposite the permission name in the general list.

## User manager

After rolling of **fixtures**, users with already assigned roles are created in the system

| Username | Role | Password |
| --- | --- | --- |
| admin@example.com | Admin | qwerty |
| po@example.com | Product owner | qwerty |
| customer@example.com | Project manager | qwerty |
| tm@example.com | Teamlead | qwerty |
| dev@example.com | Developer | qwerty |

All newly registered users are assigned the “ROLE_USER” role and assigned the “Inactive” status. While the user is in this status, he cannot enter the system. The system administrator is responsible for user activation.

In order to activate a user, you need to go to the control page for a specific user by clicking on the tools icon located next to the username, then click on the "Activate" button located under the information about the user

To block a user, you must click on the "Deactivate" button

In order to assign a role to a user, you must click on the "Attach role" button. Having selected the desired role, you need to click on the "Save" button.

A user can have multiple roles. In order to detach the role from the user, you need to click on the cross icon located in the upper right corner of the role