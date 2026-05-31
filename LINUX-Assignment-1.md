
# 1. Create a github page to show how to create github account and create wiki document.

[Create a Github Account](https://github.com/che3patel/linux_docx/wiki/1.--How-to-create-a-Github-Account)

# 2. Connect with putty to login cloud server.

[Connect with Putty](https://github.com/che3patel/linux_docx/wiki/2.-Connect-to-a-Remote-Linux-Server-on-Windows-Using-PuTTY)

# 3. Which command will display your current working directory?
```pwd``` stands for present working directory.

```
pwd
```
<img width="817" height="514" alt="image" src="https://github.com/user-attachments/assets/d5f83745-c376-4479-b40e-da660fa32d39" />

# 4. List all files and directories, including hidden ones, in your current directory in a detailed format.
```
ls -al
```
<img width="820" height="519" alt="image" src="https://github.com/user-attachments/assets/62eb2cb7-abe1-45f1-b261-bbee546e0de9" />


# 5. Create a directory named project_files inside your Home directory.
```
mkdir /home/chetan/project_files
```
<img width="821" height="515" alt="image" src="https://github.com/user-attachments/assets/b586486d-7164-418e-bd16-1f6d6210c9c1" />


# 6. Change your current working directory to /etc and verify it.
```cd``` stands for change directory.

```
cd /etc
```
<img width="842" height="518" alt="image" src="https://github.com/user-attachments/assets/cec65580-b7dc-4fa8-b9d3-9b036f3aee48" />



# 7. Create three empty files named report1.txt, report2.txt, and report3.txt in the project_files directory.

first change directory to project_files location.

```
cd /home/chetan/project_files
```
then create 3 empty files.

```
touch report1.txt report2.txt report3.txt
```
<img width="821" height="492" alt="image" src="https://github.com/user-attachments/assets/95c1e169-d702-45f8-aa8f-d8b3440d1813" />

or we can create each file with below command:
```
touch /home/chetan/project_files/report1.txt
```

<img width="1002" height="557" alt="image" src="https://github.com/user-attachments/assets/6cddab48-1d4a-4b16-802d-994658e09da9" />

# 8. Use the cat command to create a new file named notes.txt and add some text content to it.
```
cat > notes.txt
```
<img width="1001" height="561" alt="image" src="https://github.com/user-attachments/assets/bcd2f170-4788-47ef-8014-7d81b9a9eacc" />

**NOTE**: ``` ctrl+D ``` to exit write mode.

# 9. Display the calendar for the year 2026.
```cal``` command to display calendar.
<img width="1004" height="564" alt="image" src="https://github.com/user-attachments/assets/918b9c09-cb85-45a7-b170-c03716ee15d4" />


# 10. Display the calendar for the month of October 2025.
```
cal 10 2025
```
<img width="998" height="549" alt="image" src="https://github.com/user-attachments/assets/8c923851-36b3-4373-bf38-c6320eda5e9b" />

# 11. Show the current date and time in your terminal.
```date``` command to display day & time.
<img width="985" height="530" alt="image" src="https://github.com/user-attachments/assets/78a17c24-18f0-4432-ad2c-d304aa6fc06f" />


# 12. Find out the username of the currently logged-in user.
```whoami``` command gives the current username.
<img width="1003" height="534" alt="image" src="https://github.com/user-attachments/assets/f85f8ceb-0a38-4e6b-bfbb-39b549dd7247" />

# 13. Create a nested directory structure home location/training/linux/commands in a
single command.
here -p stands for path.
```
mkdir -p /home/chetan/location/training/linux/commands
```
<img width="1004" height="544" alt="image" src="https://github.com/user-attachments/assets/70293622-a222-4ac4-8f86-a991c23c0e9c" />

# 14. Create a file calendar inside commands location, which should contain calendar of
2030
result of cal 2030 will save directly into calender using ">"(write mode).
```
cal 2030 > /home/chetan/location/training/linux/commands/calendar
```
<img width="1002" height="562" alt="image" src="https://github.com/user-attachments/assets/92f4568b-c719-439c-991e-bb24d9f962b5" />

# 15. List all files in the /tmp directory that start with the letter “s”.
```
ls -a /tmp/s*
```

# 16. Display files in reverse order sorted by modification time.
```
ls -rtl
```
<img width="1001" height="527" alt="image" src="https://github.com/user-attachments/assets/54a50ff8-8726-47b0-9165-4e5f62fe97e3" />


# 17. Display the content of calendar file on the screen.
```
cat /home/chetan/location/training/linux/commands/calendar
```

<img width="1004" height="539" alt="image" src="https://github.com/user-attachments/assets/dc24ef76-4a0e-4bed-8a95-a01848f81517" />

