# Shiksha Frontend Architecture

## Terminologies

![image](https://user-images.githubusercontent.com/56133783/162894191-1226a73e-b501-451d-aac3-fff035251234.png)


### Atoms 

<img width="200" alt="atoms" src="https://user-images.githubusercontent.com/56133783/162895257-44efb1b6-bfd3-435b-a4b7-bb113018f8f4.png">

Atoms are the smallest possible components, such as buttons, titles, inputs or event color pallets, animations, and fonts. They can be applied on any context, globally or within other modules, besides having many states, such as this example of button: disabled, hover, different sizes, etc. Atom act as dumb component in which we can't perform any data mutations.


### Molecules

<img width="654" alt="molecules" src="https://user-images.githubusercontent.com/56133783/162896221-eb3fde80-5d31-436b-8c8e-91a29e5f0609.png">

They are the composition of one or more components of atoms. Here we begin to compose complex components and reuse some of those components. Molecules can have their own properties and create functionalities by using atoms, which don’t have any function or action by themselves and here we can mutate data provided to it.

### Pages

<img width="650" alt="pages" src="https://user-images.githubusercontent.com/56133783/162896780-1e6841ea-de7c-435b-b13e-6328b37b320c.png">

Pages are the navigate parts of the module. The page generally indicates the complete information of one of the piece of module. Example: View Worksheet, Question Bank will be the two separate pages in the worksheet module. At this stage, we can test the efficiency of the design system to analyse if all the atoms and molecules are independent enough or if we need to split them in smaller parts.


### Module

<p align="center">
   <img width="500" alt="pages" src="https://user-images.githubusercontent.com/56133783/162897362-0205d01d-58e7-4b6a-8351-bf94fedd1b22.png">
   <img width="500" alt="pages" src="https://user-images.githubusercontent.com/56133783/162897369-510b976d-434e-4811-a824-be2762ad39c8.png">
</p>
Module is a standalone unit with related functionality implemented for a feature.
Module has a manifest file with the configuration for the module. Module is the combination of pages and in some cases module can also be a single page only.

Example:

We have a My Classes page in teacher app and Attendance page where teacher marks attendance for the class. Instead of devloping all the functionality in single app, we create a ```ClassModule``` and ```Attendance``` module apps.
```ClassModule``` implements feature for ```MyClasses``` page.
```Attendace``` module implements feature for ```Attendace``` page. 
The ```Attendance``` page is quite  generic which can be used to mark attendace of anny entiity like teacher, student etc.
```teacher-app``` is host application which can reuse components from  ```ClassModule``` and ```Attendance```

```ClassModule``` and ```Attedance``` can be hosted as standalone application.

Module can also use exposed component from other module.

### Application
Application is composed of many feature modules.

Application has Shell and Routes.

Routes are navigated to remote module's exposed Page component

## Shiksha Common Library ```@shiska/common-lib```

This is a UI components and Utility packages that can be reused across modules and applications


