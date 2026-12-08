# Ex08 CAMU Schedule using Bootstrap
## Date:08-12-2026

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
asd.html
<html>
    <head>
       <title>my slot</title>
       <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
       <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
       <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script> 
    </head>
    <body>
        <caption><b>SLOT TIME TABLE-GOVARTHAN P(26014378)</b></caption>    
        <table class="table table-bordered">
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>8:00-9:30</th>
                <th>9:45-11:15</th>
                <th>11:30-12:15</th>
                <th>1:15-2:30</th>
                <th>3:00-4:30</th>
            </tr>
            <tr class="bg-danger">
                <th class="bg-primary">Monday</th>
                <th class="bg-warning">Free</th>
                <th>FWAD</th>
                <th>Mentor Meet</th>
                <th class="bg-warning">Free</th>
                <th>DE</th>
            </tr>
            <tr class="bg-danger">
                <th class="bg-primary">Tuesday</th>
                <th class="bg-warning">Free</th>
                <th>CA</th>
                <th>Mentor Meet</th>
                <th>FWAD</th>
                <th>Python</th>
            </tr>
            <tr class="bg-danger">
                <th class="bg-primary">Wednesday</th>
                <th>FWAD</th>
                <th class="bg-warning">Free</th>
                <th>Mentor Meet</th>
                <th class="bg-warning">Free</th>
                <th>EDM</th>
            </tr>
            <tr class="bg-danger">
                <th class="bg-primary">Thursday</th>
                <th>CA</th>
                <th>Python</th>
                <th>Mentor Meet</th>
                <th>EDM</th>
                <th>DE</th>
            </tr>
            <tr class="bg-danger">
                <th class="bg-primary">Friday</th>
                <th>Stat</th>
                <th class="bg-warning">Free</th>
                <th>Mentor Meet</th>
                <th class="bg-warning">Free</th>
                <th>BEEE</th>
            </tr>
            <tr class="bg-danger">
                <th class="bg-primary">Saturday</th>
                <th>Python</th>
                <th>Stat</th>                    
                <th class="bg-warning">Free</th>
                <th class="bg-warning">Free</th>
                <th class="bg-warning">Free</th>
            </tr>
        </table>
        <br><br>
        <table align="center" border="2" cellspacing="10" cellpadding="5">
            <tr>
                <th>S.No:</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr>
                <th>1</th>
                <th>19AI414</th>
                <th>Fundamentals of Web Application Development(FWAD)</th>
            </tr>
            <tr>
                <th>2</th>
                <th>19EE404</th>
                <th>Digital Electronics(DE)</th>
            </tr>
            <tr>
                <th>3</th>
                <th>19CS305</th>
                <th>Computer Architecture(CA)</th>
            </tr>
            <tr>
                <th>4</th>
                <th>19AI301</th>
                <th>Python Programming(Python)</th>
            </tr>
            <tr>
                <th>5</th>
                <th>19AI302</th>
                <th>Engineering Design Modelling(EDM)</th>
            </tr>
            <tr>
                <th>6</th>
                <th>19MA211</th>
                <th>Statistics and Numerical Methods(Stat)</th>
            </tr>
            <tr>
                <th>7</th>
                <th>19EE305</th>
                <th>Basic Electrical,Electronics and Measurement Engineering(BEEE)</th>
            </tr>
        </table>
    </body>
</html>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
