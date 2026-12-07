# Ex02 Time Table
# Date: 02/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<html>
<head>

</head>
<body>
    <style>
        th{
            background-color:lightblue;
        }
        td{
            background-color:yellow;
        }

        img{
            margin-left:30%;
        }
        caption{
            align-items: center;
            font-size: larger;
        }
        #sta {
            width:60%;
            height:40%;
        }
        #abc
        {
           width:50%;
           height:30%;
        }
        body{
 background-image:linear-gradient(pink,purple);
        }
    </style>
    <img src="c:\Users\acer\Desktop\New folder\sec-logo-01as-2048x412.png" width="1000" height="200">
    <br>
    <br>

     
<center>
<table border="2" id="sta">
    <caption>SLOT TIME TABLE</caption>
   
        <tr>
            <th>Day/Time</th>
            <th>8-9:30</th>
            <th>9:45-11:15</th>
            <th>11:15-12:00</th>
            <th>12:00-1:00</th>
            <th>1:00-3:00</th>
            <th>3:00-5:00</th>
            </tr>
        <tr>
            <th>Monday</th>
            <td>ADV C</td>
            <td>CN</td>
            <td>MENTOR MEET</td>
            <td style="text-align: center;"><h3> L</h3></td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <th>Tuesday</th>
            <td>FWAD</td>
            <td>PYTHON</td>
            <td>MENTOR MEET</td>
            <td style="text-align: center;"><h3> U</h3></td>
            <td>AVC C</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <th>Wednesday</th>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>MENTOR MEET</td>
            <td style="text-align: center;"><h3> N</h3></td>
            <td>MENTOR MEET</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <th>Thursday</th>
            <td>ADV C</td>
            <td>Python</td>
            <td>MENTOR MEET</td>
            <td style="text-align: center;"><h3> C</h3></td>
            <td>CN</td>
            <td>FREE SLOT</td>
            
        </tr>
        <tr>
            <th>Friday</th>
            <td>FWAD</td>
            <td>PYTHON</td>
            <td>MENTOR MEET</td>
            <td style="text-align: center;"><h3>H</h3></td>
            <td>ADV C</td>
            <td>CN</td>
        </tr>

        <tr>
            <th>Saturday</th>
            <td>FWAD</td>
            <td>ADV C</td>
            <td>MENTOR MEET</td>
            <td style="text-align: center;"><h3></h3></td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
        </tr>
</table>
<br>
<br>
<br>
<table border="3" id="abc">
    <tr>
        <th>S.No</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>
    <tr>
        <td>1.</td>
    <td>19AI414</td>  
<td >Fundamental of Web Application Development(FWAD)</td>  </tr>
<tr>
    <td>2.</td>
    <td>19AI304</td>
    <td>Python</td>
</tr>
<tr>
    <td>3.</td>
    <td>19AI305</td>
    <td>Advance C programming (ADV C)</td>
</tr>
<tr>
    <td>4.</td>
    <td>19CS406</td>
    <td>Computer Networks(CN)</td>
</tr>
</table>
</center>


</body>
</html>
```
# OUTPUT
<img width="1292" height="872" alt="image" src="https://github.com/user-attachments/assets/3d2bdf57-f0fa-4f1d-9f6a-01f178be201b" />



# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
