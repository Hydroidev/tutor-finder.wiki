# Overview: Welcome to the TutorFinder wiki!
## What is TutorFinder?
TutorFinder is a web application (aka website) that displays weekly times for when academic tutors are available for various courses at an educational institution.  Visitors to the website simply input a course they need help with and the time slots of the relevant tutors are highlighted in a timetable for easy viewing.  Other information such as tutor names and links to academic resources are also displayed.  The interface is simple and lightweight, designed to be a very easy way for students to find the tutors they need.

## What might I want this for? / Motivations
At my institution, the tutoring center used a series of spreadsheets to list each tutor's schedule.  The software used for managing our tutors was clumsy for scheduling purposes, and with little staffing available, the spreadsheets were designed as a way of speeding up this process.  However, the spreadsheets were designed more for the staff than the students and ended up clumsy in their own way.  Tutor Finder was designed to keep the spreadsheet system working for staff while offering a much more friendly solution for students.

If your tutoring center staff are struggling to manage times for multiple tutors (or are otherwise unhappy with the system they currently use) then TutorFinder may be a solution to consider.

## How can my institution use it?
This GitHub repository contains all the code necessary for the website itself.  If you want to use it for your own website there are couple things you will need.  Tutor Finder relies on Google Sheets (currently) to get all information about available tutors; you will need to make and format your own.  You should make a copy of the repository (make a Fork on GitHub or download the code) and adjust it to reference the spreadsheets you make.  In addition, you will need to host the website yourself;  this isn't as hard as it sounds, especially if you have an IT department.  See the "Getting Started" page in the sidebar for more detailed instructions.

As an aside, this repository uses the MIT license, which means there is very little to worry about in terms of using this code for yourself.

## How Can I Contribute?
If you make some changes to the structure/code of the website that you believe can benefit most users of Tutor Finder, submit a pull request to this repository from your own fork with those changes and they will be reviewed.  Be careful not to include branding or spreadsheet changes in your pull request!  More information about contributing can be found in the README.