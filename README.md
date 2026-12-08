# Ex08 CAMU Schedule using Bootstrap
## Date:08.12.26

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<!DOCTYPE html>
<html>
<head>
<title>CAMU Class Time Table</title>
<style>
body {
    font-family: Arial;
    background-color: #eaf2f8;
    margin: 0;
}

header {
    background-color: #6f42c1;
    color: white;
    text-align: center;
    padding: 25px;
}

.container {
    width: 90%;
    margin: 30px auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    background: white;
}

th {
    background-color: #343a40;
    color: white;
}

th, td {
    border: 1px solid #ccc;
    padding: 15px;
    text-align: center;
}

tr:nth-child(even) {
    background-color: #f2f2f2;
}

h3 {
    color: #6f42c1;
}

.card {
    background: white;
    padding: 20px;
    margin-top: 20px;
    text-align: center;
    border-radius: 10px;
}

button {
    background: #6f42c1;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
}
</style>
</head>

<body>

<header>
<h1>CAMU Student Portal</h1>
<p>II Year - Computer Science | Semester 3</p>
</header>

<div class="container">

<h3>Weekly Class Time Table</h3>

<table>
<tr>
<th>Day</th>
<th>Period 1</th>
<th>Period 2</th>
<th>Period 3</th>
<th>Period 4</th>
<th>Lab</th>
</tr>

<tr>
<td>Monday</td>
<td>Web Technology</td>
<td>DBMS</td>
<td>Maths</td>
<td>English</td>
<td>Web Lab</td>
</tr>

<tr>
<td>Tuesday</td>
<td>DBMS</td>
<td>Maths</td>
<td>Web Technology</td>
<td>Python</td>
<td>DBMS Lab</td>
</tr>

<tr>
<td>Wednesday</td>
<td>Python</td>
<td>Web Technology</td>
<td>DBMS</td>
<td>Maths</td>
<td>Library</td>
</tr>

<tr>
<td>Thursday</td>
<td>Maths</td>
<td>Python</td>
<td>English</td>
<td>DBMS</td>
<td>Python Lab</td>
</tr>

<tr>
<td>Friday</td>
<td>English</td>
<td>DBMS</td>
<td>Python</td>
<td>Web Technology</td>
<td>Seminar</td>
</tr>
</table>

<div class="card">
<h3>Today's Class</h3>
<p>Web Technology - 9:00 AM</p>
<button>Join Class</button>
</div>

<div class="card">
<h3>Attendance</h3>
<h2>85%</h2>
</div>

<div class="card">
<h3>Next Exam</h3>
<p>DBMS - Monday</p>
<button>View Syllabus</button>
</div>

</div>

</body>
</html>
```
## OUTPUT:
<<<<<<< HEAD
![alt text](<Screenshot 2026-12-08 214740.png>) OUTPUT:
=======
<img width="1100" height="320" alt="Screenshot 2026-12-06 135000" src="https://github.com/user-attachments/assets/aeddaf1a-3336-4430-8ac5-dcf97ca303ea" />
>>>>>>> 3f60b4fc4473e5c62f402db2b8cbba26a86a8646



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
