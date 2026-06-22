# TimetableManagement
My Submitted Work
Submitted on: 21/06/26 - 09:40 PM

CREATE DATABASE FacultyTimetableDB;

USE FacultyTimetableDB;

CREATE TABLE Departments (

    dept_id INT PRIMARY KEY AUTO_INCREMENT,

    dept_name VARCHAR(50)

);

CREATE TABLE Faculty (

    faculty_id INT PRIMARY KEY AUTO_INCREMENT,

    faculty_name VARCHAR(50),

    dept_id INT,

    designation VARCHAR(50),

    email VARCHAR(100),

    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)

);

CREATE TABLE Subjects (

    subject_id INT PRIMARY KEY AUTO_INCREMENT,

    subject_name VARCHAR(50),

    dept_id INT,

    semester INT,

    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)

);

CREATE TABLE Classes (

    class_id INT PRIMARY KEY AUTO_INCREMENT,

    class_name VARCHAR(50),

    dept_id INT,

    semester INT,

    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)

);

CREATE TABLE Rooms (

    room_id INT PRIMARY KEY AUTO_INCREMENT,

    room_number VARCHAR(20),

    capacity INT

);

CREATE TABLE WorkingDays (

    day_id INT PRIMARY KEY AUTO_INCREMENT,

    day_name VARCHAR(20)

);

CREATE TABLE TimeSlots (

    slot_id INT PRIMARY KEY AUTO_INCREMENT,

    start_time TIME,

    end_time TIME

);

CREATE TABLE FacultyWorkload (

    workload_id INT PRIMARY KEY AUTO_INCREMENT,

    faculty_id INT,

    subject_id INT,

    hours_per_week INT,

    FOREIGN KEY (faculty_id) REFERENCES Faculty(faculty_id),

    FOREIGN KEY (subject_id) REFERENCES Subjects(subject_id)

);

CREATE TABLE Timetable (

    timetable_id INT PRIMARY KEY AUTO_INCREMENT,

    faculty_id INT,

    class_id INT,

    subject_id INT,

    room_id INT,

    day_id INT,

    slot_id INT,

    FOREIGN KEY (faculty_id) REFERENCES Faculty(faculty_id),

    FOREIGN KEY (class_id) REFERENCES Classes(class_id),

    FOREIGN KEY (subject_id) REFERENCES Subjects(subject_id),

    FOREIGN KEY (room_id) REFERENCES Rooms(room_id),

    FOREIGN KEY (day_id) REFERENCES WorkingDays(day_id),

    FOREIGN KEY (slot_id) REFERENCES TimeSlots(slot_id)

);

INSERT INTO Departments (dept_name) VALUES ('Computer Science'), ('Electronics');

INSERT INTO Faculty (faculty_name, dept_id, designation, email) VALUES ('Dr. Ramesh', 1, 'Professor', 'ramesh@college.edu'), ('Ms. Priya', 2, 'Assistant Professor', 'priya@college.edu');

INSERT INTO Subjects (subject_name, dept_id, semester) VALUES ('Database Systems', 1, 5), ('Digital Circuits', 2, 3);

INSERT INTO Classes (class_name, dept_id, semester) VALUES ('CSE-A', 1, 5), ('ECE-B', 2, 3);

INSERT INTO Rooms (room_number, capacity) VALUES ('A101', 40), ('B202', 35);

INSERT INTO WorkingDays (day_name) VALUES ('Monday'), ('Tuesday'), ('Wednesday'), ('Thursday'), ('Friday');

INSERT INTO TimeSlots (start_time, end_time) VALUES ('09:00:00', '10:00:00'), ('10:00:00', '11:00:00'), ('11:00:00', '12:00:00');

INSERT INTO FacultyWorkload (faculty_id, subject_id, hours_per_week) VALUES (1, 1, 6), (2, 2, 5);

INSERT INTO Timetable (faculty_id, class_id, subject_id, room_id, day_id, slot_id) VALUES (1, 1, 1, 1, 1, 1), (2, 2, 2, 2, 2, 2);

SELECT * FROM Departments;

SELECT * FROM Faculty;

SELECT * FROM Subjects;

SELECT * FROM Classes;

SELECT * FROM Rooms;

SELECT * FROM WorkingDays;

SELECT * FROM TimeSlots;

SELECT * FROM FacultyWorkload;

SELECT * FROM Timetable;

UPDATE Faculty SET designation='Associate Professor' WHERE faculty_id=2;

UPDATE Rooms SET capacity=45 WHERE room_id=1;

DELETE FROM FacultyWorkload WHERE workload_id=2;

SELECT f.faculty_name, s.subject_name, c.class_name, r.room_number, w.day_name, t.start_time, t.end_time

FROM Timetable tt

JOIN Faculty f ON tt.faculty_id=f.faculty_id

JOIN Subjects s ON tt.subject_id=s.subject_id

JOIN Classes c ON tt.class_id=c.class_id

JOIN Rooms r ON tt.room_id=r.room_id

JOIN WorkingDays w ON tt.day_id=w.day_id

JOIN TimeSlots t ON tt.slot_id=t.slot_id;

SELECT f.faculty_name, COUNT(tt.timetable_id) AS TotalClasses

FROM Timetable tt

JOIN Faculty f ON tt.faculty_id=f.faculty_id

GROUP BY f.faculty_name

ORDER BY TotalClasses DESC;

SELECT w.day_name, COUNT(tt.timetable_id) AS ClassesPerDay

FROM Timetable tt

JOIN WorkingDays w ON tt.day_id=w.day_id

GROUP BY w.day_name;

SELECT s.subject_name, COUNT(tt.timetable_id) AS SubjectFrequency

FROM Timetable tt

JOIN Subjects s ON tt.subject_id=s.subject_id

GROUP BY s.subject_name

ORDER BY SubjectFrequency DESC;

SELECT f.faculty_name, SUM(fw.hours_per_week) AS TotalWorkload

FROM FacultyWorkload fw

JOIN Faculty f ON fw.faculty_id=f.faculty_id

GROUP BY f.faculty_name;

SELECT c.class_name, w.day_name, t.start_time, t.end_time, f.faculty_name, s.subject_name

FROM Timetable tt

JOIN Classes c ON tt.class_id=c.class_id

JOIN WorkingDays w ON tt.day_id=w.day_id

JOIN TimeSlots t ON tt.slot_id=t.slot_id

JOIN Faculty f ON tt.faculty_id=f.faculty_id

JOIN Subjects s ON tt.subject_id=s.subject_id

ORDER BY c.class_name, w.day_name, t.start_time;

use FacultyTimetableDB;

db.createCollection("departments");

db.createCollection("faculty");

db.createCollection("subjects");

db.createCollection("classes");

db.createCollection("rooms");

db.createCollection("workingdays");

db.createCollection("timeslots");

db.createCollection("facultyworkload");

db.createCollection("timetable");

db.departments.insertMany([

{dept_id:1,dept_name:"Computer Science"},

{dept_id:2,dept_name:"Electronics"}

]);

db.faculty.insertMany([

{faculty_id:1,faculty_name:"Dr. Ramesh",dept_id:1,designation:"Professor",email:"ramesh@college.edu"},

{faculty_id:2,faculty_name:"Ms. Priya",dept_id:2,designation:"Assistant Professor",email:"priya@college.edu"}

]);

db.subjects.insertMany([

{subject_id:1,subject_name:"Database Systems",dept_id:1,semester:5},

{subject_id:2,subject_name:"Digital Circuits",dept_id:2,semester:3}

]);

db.classes.insertMany([

{class_id:1,class_name:"CSE-A",dept_id:1,semester:5},

{class_id:2,class_name:"ECE-B",dept_id:2,semester:3}

]);

db.rooms.insertMany([

{room_id:1,room_number:"A101",capacity:40},

{room_id:2,room_number:"B202",capacity:35}

]);

db.workingdays.insertMany([

{day_id:1,day_name:"Monday"},

{day_id:2,day_name:"Tuesday"},

{day_id:3,day_name:"Wednesday"},

{day_id:4,day_name:"Thursday"},

{day_id:5,day_name:"Friday"}

]);

db.timeslots.insertMany([

{slot_id:1,start_time:"09:00",end_time:"10:00"},

{slot_id:2,start_time:"10:00",end_time:"11:00"},

{slot_id:3,start_time:"11:00",end_time:"12:00"}

]);

db.facultyworkload.insertMany([

{workload_id:1,faculty_id:1,subject_id:1,hours_per_week:6},

{workload_id:2,faculty_id:2,subject_id:2,hours_per_week:5}

]);

db.timetable.insertMany([

{timetable_id:1,faculty_id:1,class_id:1,subject_id:1,room_id:1,day_id:1,slot_id:1},

{timetable_id:2,faculty_id:2,class_id:2,subject_id:2,room_id:2,day_id:2,slot_id:2}

]);

db.departments.find();

db.faculty.find();

db.subjects.find();

db.classes.find();

db.rooms.find();

db.workingdays.find();

db.timeslots.find();

db.facultyworkload.find();

db.timetable.find();

db.faculty.updateOne({faculty_id:2},{$set:{designation:"Associate Professor"}});

db.rooms.updateOne({room_id:1},{$set:{capacity:45}});

db.facultyworkload.deleteOne({workload_id:2});

db.timetable.aggregate([

{$lookup:{from:"faculty",localField:"faculty_id",foreignField:"faculty_id",as:"faculty_details"}},

{$lookup:{from:"subjects",localField:"subject_id",foreignField:"subject_id",as:"subject_details"}},

{$lookup:{from:"classes",localField:"class_id",foreignField:"class_id",as:"class_details"}},

{$lookup:{from:"rooms",localField:"room_id",foreignField:"room_id",as:"room_details"}},

{$lookup:{from:"workingdays",localField:"day_id",foreignField:"day_id",as:"day_details"}},

{$lookup:{from:"timeslots",localField:"slot_id",foreignField:"slot_id",as:"slot_details"}}

]);

db.timetable.aggregate([

{$group:{_id:"$faculty_id",TotalClasses:{$sum:1}}},

{$lookup:{from:"faculty",localField:"_id",foreignField:"faculty_id",as:"faculty_details"}},

{$sort:{TotalClasses:-1}}

]);

db.timetable.aggregate([

{$group:{_id:"$day_id",ClassesPerDay:{$sum:1}}},

{$lookup:{from:"workingdays",localField:"_id",foreignField:"day_id",as:"day_details"}}

]);

db.timetable.aggregate([

{$group:{_id:"$subject_id",SubjectFrequency:{$sum:1}}},

{$lookup:{from:"subjects",localField:"_id",foreignField:"subject_id",as:"subject_details"}},

{$sort:{SubjectFrequency:-1}}

]);

db.facultyworkload.aggregate([

{$group:{_id:"$faculty_id",TotalWorkload:{$sum:"$hours_per_week"}}},

{$lookup:{from:"faculty",localField:"_id",foreignField:"faculty_id",as:"faculty_details"}}

]);

db.timetable.aggregate([

{$lookup:{from:"classes",localField:"class_id",foreignField:"class_id",as:"class_details"}},

{$lookup:{from:"workingdays",localField:"day_id",foreignField:"day_id",as:"day_details"}},

{$lookup:{from:"timeslots",localField:"slot_id",foreignField:"slot_id",as:"slot_details"}},

{$lookup:{from:"faculty",localField:"faculty_id",foreignField:"faculty_id",as:"faculty_details"}},

{$lookup:{from:"subjects",localField:"subject_id",foreignField:"subject_id",as:"subject_details"}},

{$sort:{"class_details.class_name
