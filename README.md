# Ex03 Time Table
## Date:02.11.2026
## Ref no:26010794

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
```
<html>
<head>
    <title>Weekly Schedule</title>
<body>

    <center>
        <img src="/static/logo.png" height="100" width="540">
    </center>
</body>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f8f5ff;
            text-align: center;
            margin: 20px;
        }

        h1 {
            background-color: #d9c5f5;
            color: #35205c;
            padding: 15px;
            border-radius: 15px;
            width: 60%;
            margin: 25px auto;
        }

        h2 {
            color: #493675;
            margin-top: 40px;
            margin-bottom: 20px;
        }

        /* Weekly Timetable */

        .schedule {
            width: 75%;
            margin: 20px auto;
            border-collapse: collapse;
            background-color: white;
        }

        .schedule th, .schedule td {
            border: 1px solid #9b87c5;
            padding: 12px 8px;
            font-size: 16px;
            text-align: center;
        }

        .schedule th {
            background-color: #d9c5f5;
            color: #35205c;
        }

        .day {
            background-color: #eee7fa;
            font-weight: bold;
        }

        .python {
            background-color: #f7c4e5;
        }

        .calculus {
            background-color: #cce5fc;
        }

        .edm {
            background-color: #dfc9fa;
        }

        .web {
            background-color: #c9e8f5;
        }

        .beee {
            background-color: #d9f2ce;
        }

        .english {
            background-color: #ffd8bf;
        }

        .ca {
            background-color: #ffe9a8;
        }

        .career {
            background-color: #f7c4e5;
        }

        /* Subject Details */

        .subjects {
            width: 85%;
            margin: 20px auto;
            border-collapse: collapse;
            background-color: white;
        }

        .subjects th {
            background-color: #b9dfef;
            color: #263c55;
            padding: 14px;
            font-size: 17px;
        }

        .subjects td {
            background-color: #e5f3fa;
            border: 1px solid #9abfd0;
            padding: 12px;
            font-size: 15px;
        }

        .subjects tr:nth-child(even) td {
            background-color: #d4eaf5;
        }

        .subjects th, .subjects td {
            border: 1px solid #9abfd0;
        }

        .subjects tr:hover td {
            background-color: #c5e1f0;
        }

    </style>
</head>

<body>

    <h1>Weekly Schedule</h1>

    <h2>Class Timetable</h2>

    <table class="schedule">

        <tr>
            <th>Day</th>
            <th>8-10 am</th>
            <th>10 am - 12 pm</th>
            <th>1-3 pm</th>
            <th>3-5 pm</th>
        </tr>

        <tr>
            <td class="day">Monday</td>
            <td class="python">PYTHON</td>
            <td class="calculus">CALCULUS</td>
            <td></td>
            <td class="web">WEB</td>
        </tr>

        <tr>
            <td class="day">Tuesday</td>
            <td class="python">PYTHON</td>
            <td class="edm">EDM</td>
            <td class="calculus">CALCULUS</td>
            <td></td>
        </tr>

        <tr>
            <td class="day">Wednesday</td>
            <td></td>
            <td></td>
            <td class="python">PYTHON</td>
            <td class="beee">BEEE</td>
        </tr>

        <tr>
            <td class="day">Thursday</td>
            <td class="english">ENGLISH</td>
            <td class="ca">CA</td>
            <td class="web">WEB</td>
            <td class="edm">EDM</td>
        </tr>

        <tr>
            <td class="day">Friday</td>
            <td class="english">ENGLISH</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

        <tr>
            <td class="day">Saturday</td>
            <td class="ca">CA</td>
            <td class="career">CAREER</td>
            <td class="web">WEB</td>
            <td></td>
        </tr>

    </table>


    <h2>Subject Details</h2>

    <table class="subjects">

        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1.</td>
            <td>19AI301</td>
            <td>PYTHON PROGRAMMING (PYTN)</td>
        </tr>

        <tr>
            <td>2.</td>
            <td>19AI302</td>
            <td>ENGINEERING DESIGN AND MODELLING (EDM)</td>
        </tr>

        <tr>
            <td>3.</td>
            <td>19EE305</td>
            <td>BASIC ELECTRICAL, ELECTRONICS AND MEASUREMENT ENGINEERING (BEEE)</td>
        </tr>

        <tr>
            <td>4.</td>
            <td>19MA201</td>
            <td>CALCULUS AND MATRIX ALGEBRA (MATHS)</td>
        </tr>

        <tr>
            <td>5.</td>
            <td>19CS305</td>
            <td>COMPUTER ARCHITECTURE (CA)</td>
        </tr>

        <tr>
            <td>6.</td>
            <td>19AI414</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT (WEB)</td>
        </tr>

        <tr>
            <td>7.</td>
            <td>19EN101</td>
            <td>COMMUNICATIVE ENGLISH (CE)</td>
        </tr>

        <tr>
            <td>8.</td>
            <td>19EY708</td>
            <td>CAREER DEVELOPMENT SKILLS (CDS)</td>
        </tr>

    </table>

</body>
</html>
```

## OUTPUT
![alt text](timetable.png)
![alt text](slottttt.png)



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
