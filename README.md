# PROG1102_ASSIGNMEN-1_AMADU_BAH_905006856
COMMUNITY POWER OUTAGE REPORTING SYSTEM FOR SIERRA LEONE
## PSEUDOCODE

START
Set count to 0
       REPEAT
DISPLAY "1. Report 2. View 3. Update 4. Exit"
INPUT choice
IF choice is 1 THEN
CALL ReportOutage
ELSE IF choice is 2 THEN
CALL ViewReports
ELSE IF choice is 3 THEN
CALL Update Status
ELSE IF choice is not 4 THEN
DISPLAY "Invalid choice"
END IF
UNTIL choice is 4
STOP

MODULE ReportOutage
REPEAT
INPUT area, date, hours
UNTIL area and date are not empty AND hours is 0 or more
Add 1 to count
SAVE area, date, hours at position count
Set status of count to "Pending"
DISPLAY "Your report number is ", count
END MODULE

MODULE ViewReports
IF count is 0 THEN
DISPLAY "No reports yet"
ELSE
Set i to 1
WHILE i is less than or equal to count
DISPLAY i, area, date, hours, status
Add 1 to i
END WHILE
END IF
END MODULE

MODULE Update Status
INPUT number
IF number is from 1 to count THEN
Set status of number to "Fixed"
DISPLAY "Report updated"
ELSE
DISPLAY "Report not found"
END IF
END MODULE

## FLOWCHART

<img width="834" height="1080" alt="WhatsApp Image 2026-12-15 at 16 47 27" src="https://github.com/user-attachments/assets/e708e975-bf45-4be0-95d3-48e8624ac480" />

## PROG1102 ASSIGNMENT
[PROG101_ASSIGNMENT 1102.docx](https://github.com/user-attachments/files/36556085/PROG101_ASSIGNMENT.1102.docx)

