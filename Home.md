## Terminologies

Shiksha frontend is made up from the following four terminologies:

![image](https://user-images.githubusercontent.com/56133783/177257403-ca64cfd4-df87-4381-b8c4-4f6fcd071e9d.png)


### Components🖊️

Everything inside the page will be a component, and there will be a rule that if any component is reused more than two times then it will be pushed to the `shiksha-ui` package. 

![Screenshot from 2022-07-05 11-05-38](https://user-images.githubusercontent.com/56133783/177256778-fe611be2-915f-406c-99fb-bf484b72a234.png)
![Screenshot from 2022-07-05 11-05-28](https://user-images.githubusercontent.com/56133783/177256785-f6f3c887-06da-46ec-8704-b0712193663e.png)
			

### Pages📜

Pages are the navigational parts of the module. The page generally indicates the complete information of one of the pieces/feature of the module. Example: View Worksheet, Question Bank will be the two separate pages in the worksheet module. At this stage, we can test the efficiency of the design system to analyze if all the components are independent.

<img width="650" alt="pages" src="https://user-images.githubusercontent.com/56133783/162896780-1e6841ea-de7c-435b-b13e-6328b37b320c.png">

### Module📘

Module is a combination of one or more pages indicating the particular functionality which can be used in the following ways:
- As a standalone Unit.
- Can be integrated in the Shiksha Application.
- Can be integrated in third party applications using Iframe or Web View.

Each module has its own configurations and colour palette.

<p>
   <img width="400" alt="pages" src="https://user-images.githubusercontent.com/56133783/162897362-0205d01d-58e7-4b6a-8351-bf94fedd1b22.png">
   <img width="400" alt="pages" src="https://user-images.githubusercontent.com/56133783/162897369-510b976d-434e-4811-a824-be2762ad39c8.png">
</p>

Example:

We have a My Classes page in the teacher app and an Attendance page where the teacher marks attendance for the class. Instead of developing all the functionality in a single app, we create a ```ClassModule``` and ```Attendance``` module apps.
```ClassModule``` implements a feature for the ```MyClasses``` page.
```Attendance``` module implements a feature for the ```Attendance``` page. 
The ```Attendance``` page is quite  generic which can be used to mark attendance of any entity like teacher, student etc.
```teacher-app``` is host application which can reuse components from  ```ClassModule``` and ```Attendance```

```ClassModule``` and ```Attendance``` can be hosted as standalone applications.

Modules can also use exposed components from other modules.

### Application📚
Application is composed of many feature modules such as teacher app consists of Attendance Module, Worksheet Module, Notification Module etc.

Example: https://sandbox.shikshaplatform.io/