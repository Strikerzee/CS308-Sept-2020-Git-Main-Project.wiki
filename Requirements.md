## 1 Introduction
### 1.1 Need and Purpose
With an increasing number of constraints in slot and classroom allotment to courses, the difficulty increases, making it time-consuming and error-prone to do it manually. Hence there is a need for a convenient, correct, and efficient solution that can be extended in the future. The Time Table Assist tool fills this need, satisfying different constraints in course scheduling. Since this is a web-based application, the CRC team does not have to manually install it on different machines and work with multiple dependencies.
 
### 1.2 Intended Audience
This document is intended for the CRC team of IIT Mandi.

## 2 Description
The time-table assist tool provides an interface to user in which they can enter the courses in the slot of their choice one at a time. It also monitors the updates done by the user and check if it follows all the stated constraints. If not, it propmts user that the update can not be done in that way.

### 2.1 Features and Functions
The software implements the three major constraints that occur during creating a timetable: <br>
(i) Basket constraint: Two or more discipline core courses of a particular batch or elective courses from the same basket should not be assigned the same slot <br>
(ii) Classroom constraint: The same room can only be assigned to at most one course in a particular slot. <br>
(iii) Instructor constraint: Courses offered by a particular instructor should be in separate slots. <br>
