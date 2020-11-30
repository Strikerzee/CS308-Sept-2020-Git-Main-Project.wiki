# Timetable Assist Tool

|Version   | Date |Description   |
|---|---|---|
|v1.0   | Nov. 12, 2020 | Initial Version  |
|v2.0   | Nov. 30, 2020 | Final Version  |

## **1. Introduction**
### _**1.1 Overview of document**_
This document will contain specifics about the design of our project named **timetable-assist-tool**. It is a high-level explanation of how the project will function. This document will also serve to explain the technologies used to develop the application, as well as the user's interaction with various features. This document is meant for the users as well as future maintainers of this application.

### _**1.2 Scope of the project**_
We are working on making a assistance platform for the CRC (Classroom Committee) @ IIT Mandi. A user can manually perform slotting on the courses in a more convenient way than the pre-existing solution.

### _**1.3 Environment**_
The software is based on Flask - Python and React - TypeScript.

## **2. Detailed Design**

### _**2.1 User Interface**_
The user interface is very intuitive, it has two components; first, a tabular component with header row describing slots from A to H so the user can accordingly enter the courses under the desired slot, second is a notification text box where user will be notified if there is clash in a given entry, if the course entered does not exist, the course has already been added and other such conflicting scenarios. Once the data from the files containing information about list of courses is loaded the user will be notified and can start entering the courses one by one without worrying about the missing the conflicts. User can update the entry to resolve the conflicts and can continuously monitor the notification box until all the errors are resolved.

**Snapshot of starting page highlighting the the above mentioned components** <br>

![](https://github.com/Strikerzee/CS308-Sept-2020-Git-Main-Project/blob/master/TimeTableUI/TimetableHome.png)

**Snapshot add some data to show no conflicts - All good here!**<br>

![](https://github.com/Strikerzee/CS308-Sept-2020-Git-Main-Project/blob/master/TimeTableUI/Allgood.png)

**Snapshot add some data to show the conflicts** <br>

![](https://github.com/Strikerzee/CS308-Sept-2020-Git-Main-Project/blob/master/TimeTableUI/ErrorsTT.png)


### _**2.2 Flow of Control**_

By default, the backend runs on localhost `127.0.0.1:5000`and the frontend runs on localhost `127.0.0.1:8080`. The API, `LAPTimeTableAssist.py`, that runs the application is written in Python and uses the Flask framework.
- The application uses a Google sheet which can be downloaded when the user has finished creating the time table. This sheet contains 4 worksheets. 
1. How to Use these sheets: Information regarding usage of sheets (same as displayed below).

![](https://github.com/Strikerzee/CS308-Sept-2020-Git-Main-Project/blob/master/Sheetpics/Sheet1.png)

2. Slot allocation: Shows the final allocation that are updated at the front end

![](https://github.com/Strikerzee/CS308-Sept-2020-Git-Main-Project/blob/master/Sheetpics/Sheet2.png)

3. List of courses: Enter the instructor for each course

![](https://github.com/Strikerzee/CS308-Sept-2020-Git-Main-Project/blob/master/Sheetpics/Sheet3.png)

4. Course grouping: Input the courses that can NOT be in the same slot

![](https://github.com/Strikerzee/CS308-Sept-2020-Git-Main-Project/blob/master/Sheetpics/Sheet4.png)


- The user starts on the `/` page. Here, he sees the home page of the application, consisting of an empty time table with slots from `A-H`. He can start filling in courses in these slots as per his choice. 
- If there is a clash or error in the courses entered, the user is notified by the application. The notification does not disappear until the user fixes the problem. 
- The page has two buttons, `Update` and `Fetch`. The `Update` button is used to reflect the changes made by the user in the Google sheet. The `Fetch` button is used load data from the sheet into the application. In this way, the user has two choices to input data, either manually populate, or fetch from Google sheet. 

<b>Note:</b> Each time we send a request to fetch from the endpoint '/', the API computes the matrix which represents the clashing courses and we can then fetch the computed matrix.

### _**2.3 Data Structures**_

<b>Map/Dict</b> - Used for saving and viewing constraints for courses. <br>
<b>key:</b> course name, <b>value:</b> list of courses that clash with the key


## **3. Getting Started**
Following are the steps to run the application locally on your machine. 

1. Install 'nodejs': `sudo apt install nodejs`.
2. Install 'npm': `sudo apt install npm`.
3. Install node modules by running `npm install` in the TimetableApp directory
4. Install python packages from requirements document: `pip install -r requirements.txt`.
5. Run the flask server using `flask run` in the project's root 
6. Run the app using the npm script `npm start`

Visit localhost:8080 on your browser to access the application.<br>
Once the application is hosted on a server, none of the above steps and requirements is necessary. It can then be easily accessed through a URL on the IIT Mandi network. 

### Note
The API assumes that "Course slotting" is the name of the sheet, and the same account and spreadsheet will be used throughout the timetable making.

## **4. Future of this project**
1. The project is ready to be deployed on the server and used by the CRC.
2. Currently it is completely functional, considering all the edits and reads will be done on one single sheet. To support multiple sheets, the credentials concerning every single sheet require to be generated on https://developers.google.com/sheets/api, downloaded and fed as input to the program. Although Team 7 assures that best-efforts were made in figuring out how to automate the credential generation, not many relevant results were found in order to achieve the same in a feasible manner, possibly because automating security credentials generation are considered spam by Google Inc.