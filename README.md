# Ex08 CAMU Schedule using Bootstrap
## Date:07/12/2026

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
<html>
    <head>
        <title>Web Application</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <table class="table">
            <br></br>
            <tr class="bg-danger">
                <th>Time</th>
                <th>8:00-9:30</th>
                <th>9:45-11:14</th>
                <th>11:30-12:15</th>
                <th>1:15-2:45</th>
                <th>3:00-4:29</th>
                </tr>
            <tr class="bg-warning">
                <td>Monday</td>
                <td>CA</td>
                <td>CALCULAS</td>
                <td>MENTOR MEET</td>
                <td>-</td>
                <td>EDM</td>
            </tr>
            <tr class="bg-warning">
                <td>Tuesday</td>
                <td>ENGLISH</td>
                <td>ENGLISH</td>
                <td>MENTOR MEET</td>
                <td>CALCULAS</td>
                <td>EDM</td>
            </tr>
            <tr class="bg-warning">
                <td>Wednesday</td>
                <td>-</td>
                <td>-</td>
                <td>MENTOR MEET</td>
                <td>-</td>
                <td>PYTHON PROGRAM</td>
            </tr>
            <tr class="bg-warning">
                <td>Thursday</td>
                <td>CDS</td>
                <td>-</td>
                <td>MENTOR MEET</td>
                <td>-</td>
                <td>BEEE</td>
            </tr>
            <tr class="bg-warning">
                <td>Friday</td>
                <td>CA</td>
                <td>-</td>
                <td>MENTOR MEET</td>
                <td>WEB</td>
                <td>PYTHON PROGRAM</td>
            </tr>
            <tr class="bg-warning">
                <td>SATURDAY</td>
                <td>-</td>
                <td>WEB</td>
                <td>MENTOR MEET</td>
                <td>WEB</td>
                <td>PYTHON PROGRAM</td>
            </tr>
        </table>
        <br>
        <table class="table">
            <tr class="bg-danger">
                <th>S.NO</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr class="bg-primary">
                <td>1</td>
                <td>19CA505</td>
                <td>Computer Architecture</td>
            </tr>
            <tr class="bg-primary">
                <td>2</td>
                <td>19MA201</td>
                <td>calculas and matrics algebra</td>
            </tr>
            <tr class="bg-primary">
                <td>3</td>
                <td>19AI414</td>
                <td>Fundamental and Web Application development</td>
            </tr>
            <tr class="bg-primary">
                <td>4</td>
                <td>19PY909</td>
                <td>Python programming</td>
            </tr>
            <tr class="bg-primary">
                <td>5</td>
                <td>3R1-3</td>
                <td>Communicative English</td>
            </tr>
            <tr class="bg-primary">
                <td>6</td>
                <td>19AI302</td>
                <td>Engineering design and modelling</td>
            </tr>
            <tr class="bg-primary">
                <td>7</td>
                <td>19EE305</td>
                <td>BEEE</td>
            </tr>
        </table>
    </body>

</html>
```


## OUTPUT:
![alt text](image.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
