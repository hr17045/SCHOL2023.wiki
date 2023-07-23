**Monday 27th Feb**:
* I linked my Github with Github Desktop where my edits from VS Code can be fetched and pushed for viewing on this Github Page. You can view my test [here](https://github.com/hr17045/SCHOL2023/blob/main/calvert.py) _(File name changed so link is invlaid)_

## Week 1
**Friday 7th April**: 
* I developed a base for my login page. Using sources from Youtube and Stack Overflow, I got the functionality of the login page working (buttons, text boxes, dropdowns). With the help from Liam, I connected a database and will next be working on encrypting the passwords entered into the database to add security in my application.

![Login](https://user-images.githubusercontent.com/103399683/235020059-fc7b20a6-b5b4-451b-806c-46b5b4eec682.png)
![Login dropdown](https://user-images.githubusercontent.com/103399683/235020124-9af09503-7f16-485f-81d3-d003e45a5491.png)
![Signup](https://user-images.githubusercontent.com/103399683/235377336-30ec6acb-35e4-401a-bed2-bffd6f1f8cfe.jpg)



***

## Week 4 
**Friday 28th April**:

_Enjoyed the holiday a bit too much..._
* Today...

***

## Week 5
**Monday 1st May**:
* I began work on my main calendar page (after user successfully logs in). 
* With the help of Liam, I wrote the code to successfully encrypt and hash passwords entered in to my signup page. Code was adjusted so that the hashed password also is accepted when the original password is entered through the Log In page.
![encrypt](https://user-images.githubusercontent.com/103399683/235377748-10b37467-e815-42d1-88c9-f6a98dcf92dd.png)
_Above is an example when testing the encryption. This was a successful test._

**Thursday 4th May**:
* Added a button which redirects to login page if you already have an account and vice versa. 

Signup:
![Screenshot 2023-05-04 100621](https://user-images.githubusercontent.com/103399683/236060684-4f4a2c57-7dd0-468b-81ed-148b0303149e.png)

Login:
![Screenshot 2023-05-04 100927](https://user-images.githubusercontent.com/103399683/236060901-e0ace147-8891-462d-be22-0372aa4be317.png)

***

## Week 6
**Monday 8th May**:
* Using the FullCalendar JS library, I have begun creating my main calendar page that will be accessed the most. I have managed to make it work now with many attempts trying. I asked resources including classmates, ChatGPT, and youtube to find how to do it correctly. Here is the first iteration of my calendar page:
![Screenshot 2023-05-08 122426](https://user-images.githubusercontent.com/103399683/236710489-da99cb92-b152-4b73-a4ac-e6e876232c21.png)

* I pushed this code to a new branch named 'calendar'. I will now be creating branches for each page of my website to manage where I code and test my code before uploading it to my main code.

* I created a pull request and merged a branch named 'signup' to my main code. I edited my signup page so that it would ensure a correct email address was entered and that both 'password' and 'confirm password' entries match. If they do not follow these parameters, there is a JS popup displaying the error message.
![Screenshot 2023-05-08 145311](https://user-images.githubusercontent.com/103399683/236723611-f9800a75-373e-4ad7-bf7f-f9c67ded8734.png)

**Thursday 11th May**:
* I have begun trying to create a feature on the calendar where the user may click on a day of the week on the calendar and a form pops up so that they can enter the event details for that day. At the moment, user can click the buttons and add an event, however the events are saving all to one day and an extension of that task extends to their desired day. I am working to fix this:
![Screenshot 2023-05-11 114212](https://github.com/hr17045/SCHOL2023/assets/103399683/333c3551-d00c-4069-a051-16c56634761e)
_These events on '10th May' are actually all on different dates but the name of the event stays on 10th May and the bar that represents how long the event lasts for extends to where it is supposed to be._

**Friday 12th May**:
* Completed a header toolbar:

![Screenshot 2023-05-12 123842](https://github.com/hr17045/SCHOL2023/assets/103399683/2bc20946-ac85-444d-a2cd-6b225ef4c3d6)

_Includes previous and next buttons and display changers for the day, week or month._

***

## Week 7
**Monday 15th May**:
* I am using tutorials from FullCalendar to assist me in building my calendar page for the website - [FullCalendar](https://fullcalendar.io/docs/getting-started)

**Sunday 21st May**:
* Fixed Database Error - When I added new database for when users add a task, the original database for user email, passwords etc. would no longer work and my signup and login page were not functional.
I now have both databases working properly, and when user presses the add task button, a form asking for title, end date and start date of the new task is presented.
![Screenshot 2023-05-21 122138](https://github.com/hr17045/SCHOL2023/assets/103399683/f9df347d-9646-4b5f-b2b8-1c796d497234)

![Screenshot 2023-05-21 122240](https://github.com/hr17045/SCHOL2023/assets/103399683/79db43a3-0386-459b-9bac-d089d25e1fbe)

![Screenshot 2023-05-21 122306](https://github.com/hr17045/SCHOL2023/assets/103399683/9d550718-fcbe-470c-8d8d-398dd2fa8232)

## Week 8
**Monday 15th May**:
![Screenshot 2023-05-22 121013](https://github.com/hr17045/SCHOL2023/assets/103399683/e783bf7f-3973-400b-9fbb-277eddc9cda1)

## Week 12
**Monday 12th June**: 
**Calendar Page Design**
* Today I begin styling my calendar page to suit the user's experience when navigating and using my calendar.
* I have made my Add Task button display the form in the middle of the screen as a popup, which also does not allow scrolling in the background until the form is completed or exited. Form format was changed similarly to my login and signup page for user familiarity which is a heuristic for user experience.
![Screenshot 2023-06-12 094258](https://github.com/hr17045/SCHOL2023/assets/103399683/1bc90aa6-c0fa-42d4-b2de-6139b0d37358)

***

**Friday 21st July**:
* I added a filter to my calendar where user can select which departments they wish to view. In my database I added a column for database that Mr Ganess suggested to achieve this goal. I added a section in my add task form so that user must select which department they wish to assign their task to.
![Screenshot 2023-07-21 112156](https://github.com/hr17045/SCHOL2023/assets/103399683/1059faa2-e71a-4081-b35c-25e91977dd94)


![Screenshot 2023-07-21 112242](https://github.com/hr17045/SCHOL2023/assets/103399683/76a11c0b-d7ec-44dd-acbd-7a6f08dcbf7d)

![Screenshot 2023-07-21 112259](https://github.com/hr17045/SCHOL2023/assets/103399683/c11494a5-1b3c-42f9-9034-4427174a3faa)

***

**Monday 24th July**:
* I have added various features for the user experience of my calendar. User has the ability to choose which department of tasks they wish to view. Below is an example of user viewing 'All departments' and 'Commerce':
![Screenshot 2023-07-24 103536](https://github.com/hr17045/SCHOL2023/assets/103399683/566d5837-76c2-4a1b-a06c-daaff1f3e3fe)
![Screenshot 2023-07-24 103558](https://github.com/hr17045/SCHOL2023/assets/103399683/87979336-98a9-4e53-8d99-d559956f5670)

* I added another feature where user can drag and drop their events to a different place on the calendar and this automatically updates the databse and saves their task to that place. Below is a picture of moving a task to another place:
![Screenshot 2023-07-24 103615](https://github.com/hr17045/SCHOL2023/assets/103399683/71cc7eae-8c59-4b85-b1cc-4978b31e3a9b)

* Finally, I added different colours for each department for the tasks. This means it is more recognisable for user to tell which task is assigned to each department:
![Screenshot 2023-07-24 103629](https://github.com/hr17045/SCHOL2023/assets/103399683/b8accc54-089c-4433-bfb1-635e5c73fe96)

**Feedback from client**:
* Add a school term holidays or the calendar (education.govt.nz/school/school-terms-and-holiday-dates/#ical)
* Weekend highlighted
