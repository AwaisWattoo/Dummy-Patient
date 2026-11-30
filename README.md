# Dummy-Patient
Helping Tool
A doctor wants to store the following information about its patients: a unique patient ID, name,
body temperature, oxygen level. Create arrays of appropriate data types to store 10 patients
records. Randomly generate dummy patients’ data using the following criteria.
 Patient ID: must be a unique three-digit number, i.e., ensure that another patient doesn’t
get the same ID.
Patient name: randomly generated characters (including a-z, A-Z) to represent names of
different lengths, where the first letter must be a capital letter and the remaining letters
should be lower case characters. The length should also be set randomly for each patient.
 Temperature: randomly assign values between 98.6 to 104 (use rand() to generate
floating values).
§ Oxygen level: 85% to 100%
Once initialized, your program must perform the following tasks:
1. Sort all arrays by patient ID in ascending order.
2. Identify and display all details of critical patients, as follows.
3. Patients with fever (temperature ≥ 100.4)
Patient with minimum oxygen level (oxygen level percentage < 94)
