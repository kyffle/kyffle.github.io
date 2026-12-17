# kyffle.github.io

Julian Calendar Calculator Using Zeller's Congruence

📖 About the Project

The Julian Calendar Calculator is a simple web-based application that determines the day of the week for a given date in the Julian Calendar using Zeller's Congruence.

Users can enter a specific day, month, and year, and the application will calculate whether the date falls on a Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, or Sunday.

The application also displays the step-by-step mathematical solution to help users understand how Zeller's Congruence works.

✨ Features

Date Input: Allows users to enter a date using the Julian Calendar.

Day Calculation: Determines the corresponding day of the week.

Zeller's Congruence: Uses the Julian Calendar formula to calculate the result.

Step-by-Step Solution: Displays the mathematical calculations used to obtain the answer.

Date Validation: Checks whether the entered date is valid, including Julian leap years.

User-Friendly Interface: Provides a simple and accessible website design.

🧮 Mathematical Formula

The application uses the Julian version of Zeller's Congruence:

[
h = (q + \lfloor \frac{13(m+1)}{5} \rfloor + K + \lfloor \frac{K}{4} \rfloor + 5 - 2J) \mod 7
]

Variables

Variable

Description

h

Day of the week

q

Day of the month

m

Month number

K

Year of the century

J

Zero-based century

Month Adjustment:

March = 3

April = 4

...

December = 12

January = 13 (previous year)

February = 14 (previous year)

Day of the Week Mapping

h

Day

0

Saturday

1

Sunday

2

Monday

3

Tuesday

4

Wednesday

5

Thursday

6

Friday

🛠️ Technologies Used

HTML5 – Structure of the website.

CSS3 – Styling and layout.

JavaScript – Date validation and Zeller's Congruence calculations.

🚀 How to Use

Open the Julian Calendar Calculator website.

Enter the day of the month.

Enter the month (1–12).

Enter the year.

Click the Calculate Day button.

View the calculated day of the week.

Review the step-by-step solution to understand the calculation.

📌 Example

Input:

Day: 4

Month: 10

Year: 1582

Output:

Day of the Week: Thursday

This example uses October 4, 1582, which was a Thursday in the Julian Calendar.

📂 Project Structure

Julian-Calendar-Calculator/
│
├── index.html
└── README.md

📅 Calendar System

This project specifically uses the Julian Calendar, which differs from the Gregorian Calendar in its leap year rules and date calculations.

The application uses the Julian leap year rule, where every year divisible by 4 is a leap year.

Note: Dates entered into this calculator are interpreted as Julian Calendar dates. The application does not automatically convert dates between the Julian and Gregorian calendars.

🎯 Project Objective

The main objective of this project is to demonstrate the practical application of mathematical algorithms in programming. By implementing Zeller's Congruence, users can explore how mathematical formulas can determine the day of the week for historical and modern Julian Calendar dates.
