# PHP-and-HTML-basic-program
<?php
// 1. Welcome to HTML
?>

<!DOCTYPE html>
<html>
<head>
    <title>HTML and PHP Programs</title>
</head>
<body>

<h1>1. Welcome to HTML</h1>

<?php
echo "Welcome to HTML";
?>

<hr>

<h1>2. Headings, Paragraphs and Line Breaks</h1>

<h1>Main Heading</h1>
<h2>Sub Heading</h2>
<h3>HTML Programming</h3>

<p>
HTML is used to create webpages.<br>
PHP is used to create dynamic webpages.<br>
HTML and PHP can be used together.
</p>

<?php
echo "This is a PHP statement.";
?>

<hr>

<h1>3. Ordered and Unordered List</h1>

<h2>Ordered List</h2>

<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>PHP</li>
</ol>

<h2>Unordered List</h2>

<ul>
    <li>Computer Science</li>
    <li>Information Technology</li>
    <li>Computer Applications</li>
</ul>

<hr>

<h1>4. Student Details</h1>

<table border="1" cellpadding="10">
    <tr>
        <th>Roll No</th>
        <th>Name</th>
        <th>Course</th>
        <th>Marks</th>
    </tr>

    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>B.Sc CS</td>
        <td>85</td>
    </tr>

    <tr>
        <td>102</td>
        <td>Priya</td>
        <td>BCA</td>
        <td>90</td>
    </tr>

    <tr>
        <td>103</td>
        <td>Rahul</td>
        <td>B.Sc IT</td>
        <td>80</td>
    </tr>
</table>

<hr>

<h1>5. Text Formatting</h1>

<b>Bold Text</b>
<br><br>

<i>Italic Text</i>
<br><br>

<u>Underlined Text</u>
<br><br>

Water = H<sub>2</sub>O
<br><br>

Mathematical Expression = X<sup>2</sup> + Y<sup>2</sup>

<hr>

<h1>6. Image and Hyperlink</h1>

<img src="college.jpg" width="300" height="200" alt="College Image">

<br><br>

<a href="https://www.google.com" target="_blank">
    Visit Google
</a>

<hr>

<h1>7. Registration Form</h1>

<form method="post">

    Name:
    <input type="text" name="name">
    <br><br>

    Email:
    <input type="email" name="email">
    <br><br>

    Password:
    <input type="password" name="password">
    <br><br>

    Gender:
    <input type="radio" name="gender" value="Male"> Male
    <input type="radio" name="gender" value="Female"> Female
    <br><br>

    Date of Birth:
    <input type="date" name="dob">
    <br><br>

    Course:
    <select name="course">
        <option>B.Sc Computer Science</option>
        <option>BCA</option>
        <option>B.Sc IT</option>
    </select>
    <br><br>

    <input type="submit" name="submit" value="Submit">

</form>

<?php

if (isset($_POST['submit'])) {

    echo "<h3>Registration Successful</h3>";
    echo "Name: " . htmlspecialchars($_POST['name']) . "<br>";
    echo "Email: " . htmlspecialchars($_POST['email']) . "<br>";
    echo "Gender: " . htmlspecialchars($_POST['gender']) . "<br>";
    echo "Date of Birth: " . htmlspecialchars($_POST['dob']) . "<br>";
    echo "Course: " . htmlspecialchars($_POST['course']) . "<br>";

}

?>

</body>
</html>
outputs:
1. OUTPUT – WELCOME TO HTML

Welcome to HTML
This is my first HTML and PHP program.


2. OUTPUT – HEADINGS, PARAGRAPHS AND LINE BREAKS

Main Heading
Sub Heading
HTML Programming

HTML is used to create webpages.
PHP is used to create dynamic webpages.
Both can be used together.

Welcome to Web Programming.


3. OUTPUT – ORDERED AND UNORDERED LIST

Ordered List

1. HTML
2. CSS
3. JavaScript
4. PHP

Unordered List

• Computer Science
• Information Technology
• Computer Applications


4. OUTPUT – STUDENT DETAILS

Student Details

+---------+-------+---------+-------+
| Roll No | Name  | Course  | Marks |
+---------+-------+---------+-------+
| 101     | Arun  | B.Sc CS | 85    |
| 102     | Priya | BCA     | 90    |
| 103     | Rahul | B.Sc IT | 80    |
+---------+-------+---------+-------+


5. OUTPUT – TEXT FORMATTING

Text Formatting

Bold Text

Italic Text

Underlined Text

Water = H₂O

Mathematical Expression = X² + Y²


6. OUTPUT – IMAGE AND HYPERLINK

Image

[College Image]

Visit Google

Image and Hyperlink Program


7. OUTPUT – REGISTRATION FORM

Student Registration Form

Name:          [________________]

Email:         [________________]

Password:      [________________]

Gender:        ( ) Male   ( ) Female

Date of Birth: [______________]

Course:        [B.Sc Computer Science ▼]

               [ Submit ]


AFTER CLICKING SUBMIT:

Registration Successful

Name: Arun
Email: arun@gmail.com
Gender: Male
Date of Birth: 15/05/2005
Course: B.Sc Computer Science
