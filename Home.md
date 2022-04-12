# Shiksha Frontend Architecture

## Terminologies

![image](https://user-images.githubusercontent.com/56133783/162894191-1226a73e-b501-451d-aac3-fff035251234.png)


## Atoms 

<img width="152" alt="atoms" src="https://user-images.githubusercontent.com/4838076/33235102-b310bc56-d218-11e7-83e1-f5f819bab789.png">

Atoms are the smallest possible components, such as buttons, titles, inputs or event color pallets, animations, and fonts. They can be applied on any context, globally or within other components and templates, besides having many states, such as this example of button: disabled, hover, different sizes, etc.


## Molecules

<img width="654" alt="molecules" src="https://user-images.githubusercontent.com/4838076/33235103-b352cc2c-d218-11e7-84e1-17d1bc8e4517.png">

They are the composition of one or more components of atoms. Here we begin to compose complex components and reuse some of those components. Molecules can have their own properties and create functionalities by using atoms, which don’t have any function or action by themselves.

## Pages

<img width="585" alt="pages" src="https://user-images.githubusercontent.com/4838076/33663026-74d35e02-da75-11e7-8e1b-4cb9941dd61c.png">

Pages are the navigate parts of the application and it’s where the components are distributed in one specific template. The components get real content and they’re connected with the whole application. At this stage, we can test the efficiency of the design system to analyse if all the components are independent enough or if we need to split them in smaller parts.


## Module
Module is a standalone unit with related functionality implemented for a feature.
Module has a manifest file with the configuration for the module.

Example:

We have a My Classes page in teacher app and Attendance page where teacher marks attendance for the class. Instead of devloping all the functionality in single app, we create a ```ClassModule``` and ```Attendance``` module apps.
```ClassModule``` implements feature for ```MyClasses``` page.
```Attendace``` module implements feature for ```Attendace``` page. 
The ```Attendance``` page is quite  generic which can be used to mark attendace of anny entiity like teacher, student etc.
```teacher-app``` is host application which can reuse components from  ```ClassModule``` and ```Attendance```

```ClassModule``` and ```Attedance``` can be hosted as standalone application.

Module can also use exposed component from other module.

## Application
Application is composed of many feature modules.

Application has Shell and Routes.

Routes are navigated to remote module's exposed Page component

## Shiksha Common Library ```@shiska/common-lib```

This is a UI components and Utility packages that can be reused across modules and applications


