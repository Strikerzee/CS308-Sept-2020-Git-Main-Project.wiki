# TIMETABLE ASSIST TOOL

|Version   | Date |Description   |
|---|---|---|
|v1.0   | Nov. 12, 2020 | Initial Version  |

## **1. Introduction**
### _**1.1 Overview of document**_
This document will contain specifics about the design of our project named **timetable-assist-tool**. It is a high-level explanation of how the project will function. This document will also serve to explain the technologies used to develop the application, as well as the user's interaction with various features. This document is meant for the users as well as future maintainers of this application.

### _**1.2 Scope of the project**_
We are working on making a assistance platform for the CRC (Classroom Committee) @ IIT Mandi. A user can manually perform slotting on the courses in a more convenient way than the pre-existing solution.

### _**1.3 Environment**_
The software is based on Flask - Python and React - TypeScript.

### _**1.4 References**_
[1]. [WTForms](https://wtforms.readthedocs.io/en/2.3.x/)<br>

## **2. Detailed Design**

### _**2.1 User Interface**_
The user interface is very intuitive, it has two components; First, A tabular component with header row describing slots from A to H so the user can accordingly enter the courses under the desired slot, Second is a notification text box where user will be notified if there is clash in a given entry, if the course entered does not exist, the course has already been added and other such conflicting scenarios. Once the data from the files containing information about list of courses is loaded the user will be notified and can start entering the courses one by one without worrying about the missing the conflicts. User can update the entry to resolve the conflicts and can continuously monitor the notification box until all the errors are resolved.

**Anvay - Add a snapshot of starting page highlighting the the above mentioned components**
**Anvay - Add a snapshot add some data to show the conflicts**
**Anvay - Add a snapshot add some data to show no conflicts - all's good so far**

### _**2.2 Flow of Control**_

### _**2.3 Flow of Control**_
By default, the Software runs on localhost `127.0.0.1:5000`. The API, `LAPTimeTableAssist.py`, that runs the application is written in Python and uses the Flask framework.
#### Each time we send a request to fetch a particular URL, the API executes the corresponding SQL Queries and renders the mentioned webpage from `templates/` for the user. The user may perform different actions on the webpage that would execute as per the defined functions of the backend, often resulting in adding to or modifying the database `c4dfedBooking`.
- A user starts on the `HOME` page. Here, he has an option to register as a new user or login as an existing user. On registering he is added to the `users` table. Only 1 registration is allowed with an email address in order to avoid duplicate entries by the same user.
- Once logged in, he has access to the list of types of equipment available for booking in the C4DFED Lab. He may choose either of those, go to the booking page and send the booking request. 
- Now, the booking request is added to the `Bookings` table with the status `Awaited` which is only accessible to an `admin account`. Additionally, the admin can see the history of all the users. 

## **3. Getting Started**
1. Install `Mysql`.
2. Install Requirements : `pip3 install -r requirements.txt`.
3. Create database: `mysqladmin -u root create c4dfedBooking`.
4. Import dump : `mysql -u root c4dfedBooking < c4dfedBooking.sql`
5. Run App: `python3 app.py`.
6. Visit `localhost`.

### Note
The API assumes MySQL user root with no password. This can be changed in `app.py` if the MySQL installation on the machine has a password set for root.

## **4. Next Steps**
- Admin would have the right to change the `RequestStatus` to `Accepted` and book that time slot or `Reschedule` it or `Reject` it. [Nivedit]
- A user will be able to see his profile & request status. [Yashika: done]
- A calendar for the admin to display the available slots for particular equipment. [Rishi]
- There will be a cost associated with each equipment for different account types. [Yashika: done]
- Add a remark stating the Payment details on the Booking Page. [Yashika: done]
- User's Profile should have a Bill record stating the `Paid` and `Due Amount`.  [Yashika]