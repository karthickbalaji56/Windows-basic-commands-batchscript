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

Remove the directory "my-folder"
```
mkdir %userprofile%\Desktop\MyLab
```
<img width="808" height="61" alt="Screenshot 2026-12-14 184801" src="https://github.com/user-attachments/assets/8f73b797-5848-4a81-bf6d-540d939eac2b" />


## COMMAND AND OUTPUT


Create the file Rose.txt
```
cd %userprofile%\Desktop\MyLab
```
<img width="583" height="57" alt="image" src="https://github.com/user-attachments/assets/2384c8a3-3b1b-4fb4-8975-5b44817c3fa5" />


## COMMAND AND OUTPUT


Create the file hello.txt using echo and redirection
```
dir %userprofile%\Desktop\MyLab
mkdir %userprofile%\Desktop\Backup
```
<img width="942" height="331" alt="image" src="https://github.com/user-attachments/assets/4b7e63a1-151a-4d08-8649-41b6c37f1dd5" />


## COMMAND AND OUTPUT

Copy the file hello.txt into the file hello1.txt
```
copy MyFile.txt %userprofile%\Desktop\Backup
```
<img width="907" height="51" alt="image" src="https://github.com/user-attachments/assets/b11fe5ae-909b-44de-b273-8e7d2806fe60" />


## COMMAND AND OUTPUT

Remove the file hello1.txt
```
move MyFile.txt %userprofile%\Documents
```
<img width="843" height="51" alt="image" src="https://github.com/user-attachments/assets/8623b44c-4bc4-4373-8c6c-56d7694e6daf" />


## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT

List out all the associated file extensions 

## COMMAND AND OUTPUT


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

```
@echo off
mkdir "%userprofile%\Desktop\DocBackup"
copy "%userprofile%\Documents\*.docx" "%userprofile%\Desktop\DocBackup"
echo Backup completed successfully!
pause
```



## OUTPUT

<img width="955" height="228" alt="image" src="https://github.com/user-attachments/assets/30db9700-6912-4510-94ac-524eb5526d78" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.

```
@echo off
mkdir "%userprofile%\Desktop\DocBackup"
copy "%userprofile%\Documents\*.docx" "%userprofile%\Desktop\DocBackup"

if errorlevel 1 (
    echo Backup failed! Original files are preserved.
    pause
    exit /b 1
)

del "%userprofile%\Documents\*.docx"

echo Backup and deletion completed successfully!
pause
```


## OUTPUT
<img width="923" height="232" alt="image" src="https://github.com/user-attachments/assets/e87fcc56-1160-4364-829a-5e8977e8c1ba" />





Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT



# RESULT:
The commands/batch files are executed successfully.

