# Notification
### Dependent Modules
Below are the modules on which the notification module is dependent
1. Attendance
2. Student

### Prerequisites
1. Token for the teacher in the database to fetch the notifications
2. Firebase Registration

### Flow
1. The user when logs in to the notification module, comes at the homepage of the notification module where he can see the day-wise history of the firebase notifications he has received. 
    **To receive history of the In-app notifications, user needs to provide the below things**
![image](https://user-images.githubusercontent.com/92802576/185602238-8914cba4-12d8-4187-b00f-328e8a298763.png)

- 1. userId
- 2. provider
- 3. startDate
- 4. endDate

2. When the user selects outbox from the dropdown provided in the top right corner, he can access the scheduled and sent notifications.
    **To fetch scheduled and sent notifications, user needs to provide the below details**

![image](https://user-images.githubusercontent.com/92802576/185602774-2e98a8bd-35b3-4b74-8580-ed877ef543b6.png)


![image](https://user-images.githubusercontent.com/92802576/185602876-712648aa-1ddc-49f0-98a8-23a41aa42bb2.png)


- 1. Token for the current user
- 2. Limit and Filters if required

3. User can create notification from the homepage screen, where the create notification button is provide at the bottom

- User needs to have a class list coupled with groupId (from class API)
- User needs to select the module on which the events and the templates will be dependent (config dependent)
- Channel selection has to be done (from configs)
- Events selection dependent on the selected module (from configs)
- Template selection (to get the template user needs to provide tag, which we get from the events)
- SenderId is getting provided from fetching the token which is getting used here

![image](https://user-images.githubusercontent.com/92802576/185604339-0c1e196e-d32a-4fb6-939b-d54cedb68789.png)

User can see the recipients by clicking on the view recipient button

If the user clicks on the Review and Send Now, the notification gets sent to the recipients w.r.t. list in the View Recipient section
But if the user selects Send Later, we need to provide date, time and month additionally to schedule the notification

![image](https://user-images.githubusercontent.com/92802576/185605106-5b0c121c-f278-45a4-83a5-31b4f8eefcd6.png)






