[use case diagram by shofiul](https://github.com/Shofiul735/nsuCluber-/blob/shofiul/file%20and%20pic%20for%20wiki/use%20case.pptx)

==================================1============================


**Title:** Make post about event

**Actor:** Admin


**Scenario:**
    
1. Admin gives event title, event body and event picture as input
    
2. Check inputs are valid or not
    
3. If inputs are valid store it in database
    
4. if inputs are not valid ,don’t store input in database

**Exception:**

    1. Event_post page not found

    2. Database not connected

    3. Database connected but the post didn’t added in system due to programming errors 

**Precondition:**

    1. The person has to be in admin list

    2. The person has to log in as an admin


**Postcondition:**

	1. Event post added successfully

        2. Event post unsuccessful


==================================2============================

**Title:** Recruit new member

**Actor:** Admin


**Scenario:**

1. Admin’s recruitment post show up in the system successfully

2. New member fillup recruitment from through the system

3. System check information of the new member

4. If information is valid system will add them to the database table  , otherwise not


**Exception:**
 
1. Admin’s recruitment post do not show up
 
2. User fill-up the recruitment form properly but information do not added in database by system  


**Pre-condition:**

1. Admin makes a recruitment post

2. New Member fillup recruitment form through the system properly

**Post-condition:**

1. Admin add the new member to the database by clicking Accept button

2. Admin remove the new member information from database by clicking Reject button 

==========================3==============================



**Title:** Adding Recruitment post

**Actor:** Admin

**Scenario:**

1. Admin gives recruitment title, recruitment body(details) and picture, some question which will ask in recruitment form as inputs

2. Check inputs are valid or not

3. If inputs are valid store it in database

4. if inputs are not valid, don’t store input in the database

**Exception:**

1. Recruit_page not found

2. Database not connected

3. Database connected but post didn’t added in system due to programming errors

**Precodition:**
 
1. Person has to be in admin list

2. Person has to login as an admin

**Post-condiation:**

1. Recruit post added successfully

2. Event post unsuccessful