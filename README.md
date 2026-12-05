# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="328" height="31" alt="image" src="https://github.com/user-attachments/assets/b9d32201-2082-4e34-8b8b-9292ffcdf2fd" />

<br>
Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="323" height="43" alt="image" src="https://github.com/user-attachments/assets/58f72a92-6170-4f71-939b-1300113a9572" />

<br>
Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="564" height="403" alt="image" src="https://github.com/user-attachments/assets/4b2c794c-1ca7-48d8-9c1e-267d0187c811" />

<br>
Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="486" height="92" alt="image" src="https://github.com/user-attachments/assets/3d09ecfd-19ad-4610-b5a8-5fd769b8e130" />

<br>
Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="493" height="91" alt="image" src="https://github.com/user-attachments/assets/30a158b1-51e9-4f79-b5a2-2af32f81991e" />
<br>
Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="336" height="42" alt="image" src="https://github.com/user-attachments/assets/c508dd16-0d21-4901-b610-88d1dab8ffce" />

<br>
List out all the associated file extensions 

## COMMAND AND OUTPUT
<img width="469" height="618" alt="image" src="https://github.com/user-attachments/assets/56e00e4c-1498-476c-9dde-4f4f7b60e2bf" />

<br>
Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
<img width="511" height="186" alt="image" src="https://github.com/user-attachments/assets/ff562f02-4b2c-4f46-b326-ac44fd8a75c2" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT

<img width="385" height="72" alt="image" src="https://github.com/user-attachments/assets/8487f752-6a03-4195-9826-5579ca6b3dbf" />

<br>
Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT

<img width="570" height="294" alt="image" src="https://github.com/user-attachments/assets/db76faa1-ae99-43bb-8917-bba757147600" />


<br>

Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="385" height="167" alt="image" src="https://github.com/user-attachments/assets/c76512d0-e5f7-4529-934e-81b2fcfe547b" />


<br>

Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT

<img width="457" height="130" alt="image" src="https://github.com/user-attachments/assets/9c743b5e-4823-4186-9df2-138e9fca9ac1" />

<br>
Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="412" height="432" alt="image" src="https://github.com/user-attachments/assets/c691e661-ce38-4dca-80bc-ab2bf1b70f3a" />

<br>
# RESULT:
The commands/batch files are executed successfully.

