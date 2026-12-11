# Ex08 CAMU Schedule using Bootstrap
## Date:30.11.2026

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
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

  <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
    </div>
  </nav>

  <div class="container mt-4">
    <h2 class="text-center fw-bold text-primary">Class Timetable</h2>
    <p class="text-center text-muted">Student Daily Class Schedule - CAMU</p>

    <div class="table-responsive">
      <table class="table table-bordered table-striped table-hover text-center bg-white">
        <thead class="table-primary">
          <tr>
            <th>Day</th>
            <th>9:00 - 10:00</th>
            <th>10:00 - 11:00</th>
            <th>11:15 - 12:15</th>
            <th>1:00 - 2:00</th>
            <th>2:00 - 3:00</th>
          </tr>
        </thead>
        <tbody>
          <tr><td class="fw-bold">Monday</td><td>Python</td><td>DBMS</td><td>Web Technology</td><td>Lab</td><td>Maths</td></tr>
          <tr><td class="fw-bold">Tuesday</td><td>DBMS</td><td>Python</td><td>Maths</td><td>Web Technology</td><td>Lab</td></tr>
          <tr><td class="fw-bold">Wednesday</td><td>Web Technology</td><td>Maths</td><td>Python</td><td>DBMS</td><td>Lab</td></tr>
          <tr><td class="fw-bold">Thursday</td><td>Maths</td><td>Web Technology</td><td>DBMS</td><td>Python</td><td>Seminar</td></tr>
          <tr><td class="fw-bold">Friday</td><td>Python Lab</td><td>DBMS Lab</td><td>Web Lab</td><td>Project</td><td>Sports</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <footer class="bg-primary text-white text-center py-3 mt-4">
    <p class="mb-0">© 2026 CAMU Schedule | Created by Jeevika Jaswanthi</p>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>



## OUTPUT:
<img width="1916" height="1023" alt="Screenshot 2026-12-06 132350" src="https://github.com/user-attachments/assets/2ab3a68d-a54e-4dfe-a9e9-bf727b0014b8" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
