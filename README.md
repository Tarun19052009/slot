# Ex03 Time Table
## Date: 8.12.2026
## Ref No: 26017412
.
## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
'''

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Semester Timetable</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #ffffff;
            margin: 0;
            padding: 20px;
            color: black;
        }

        header {
            text-align: center;
            margin-bottom: 25px;
        }

        header img {
            width: 220px;
            max-width: 80%;
            height: auto;
        }

        h1 {
            text-align: center;
            color: black;
            margin: 20px 0 25px;
        }

        h2 {
            text-align: center;
            color: black;
        }

        .table-container {
            width: 100%;
            overflow-x: auto;
            margin: auto;
        }

        table {
            width: 100%;
            min-width: 1050px;
            max-width: 1400px;
            margin: 10px auto;
            border-collapse: collapse;
            background-color: #add8e6;
            table-layout: fixed;
        }

        th, td {
            border: 1px solid #777;
            padding: 18px 12px;
            text-align: center;
            vertical-align: middle;
            color: black;
            font-size: 16px;
            height: 65px;
            overflow-wrap: break-word;
        }

        /* Yellow column headings */
        th {
            background-color: #ffff00;
            font-weight: bold;
            height: 55px;
        }

        /* Yellow day column */
        .day {
            background-color: #ffff00;
            font-weight: bold;
        }

        /* Light blue timetable cells */
        .free-slot,
        .digital,
        .python,
        .web,
        .statistics,
        .computer,
        .japanese,
        .career {
            background-color: #add8e6;
        }

        @media screen and (max-width: 768px) {
            body {
                padding: 10px;
            }

            h1 {
                font-size: 25px;
            }

            th, td {
                padding: 12px 8px;
                font-size: 14px;
            }
        }
    </style>
</head>

<body>

    <center>
        <h2> <img src="logo.png" alt="Saveetha Engineering College"> </h2>
    </center>

    <h1>Semester Timetable</h1>

    <center>
        <h2>RITHVIK KUTTIN (26001465)</h2>
    </center>

    <div class="table-container">
        <table>
            <tr>
                <th>Day / Time</th>
                <th>8:00 – 9:30 AM</th>
                <th>9:45 – 11:15 AM</th>
                <th>11:30 AM – 12:15 PM</th>
                <th>1:15 – 2:45 PM</th>
                <th>3:00 – 4:30 PM</th>
            </tr>

            <tr>
                <td class="day">Monday</td>
                <td class="digital">Digital Electronics</td>
                <td class="python">Python</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="web">Web Application</td>
            </tr>

            <tr>
                <td class="day">Tuesday</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="python">Python</td>
            </tr>

            <tr>
                <td class="day">Wednesday</td>
                <td class="statistics">Statistics</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="computer">Computer Architecture</td>
            </tr>

            <tr>
                <td class="day">Thursday</td>
                <td class="python">Python</td>
                <td class="japanese">Japanese</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="web">Web Application</td>
                <td class="free-slot">FREE SLOT</td>
            </tr>

            <tr>
                <td class="day">Friday</td>
                <td class="career">Career Development</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="free-slot">FREE SLOT</td>
                <td class="computer">Computer Architecture</td>
            </tr>

            <tr>
                <td class="day">Saturday</td>
                <td class="statistics">Statistics</td>
                <td class="digital">Digital Electronics</td>
                <td class="free-slot">
                    FREE SLOT<br>
                    (11:30 AM – 1:00 PM)
                </td>
                <td class="web">Web Application</td>
                <td class="japanese">Japanese</td>
            </tr>
        </table>
    </div>

</body>
</html>


'''

## OUTPUT
<img width="1806" height="746" alt="timetable" src="https://github.com/user-attachments/assets/8bac2461-7c8f-48ec-ac1a-21726ad321c4" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

