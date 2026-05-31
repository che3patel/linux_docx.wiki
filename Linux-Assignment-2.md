
# 1. Run a command to display your current working directory path.

```pwd``` stands for present working directory.

```
pwd
```
<img width="817" height="514" alt="image" src="https://github.com/user-attachments/assets/d5f83745-c376-4479-b40e-da660fa32d39" />


# 2. Move to /etc and verify your location.

```cd``` stands for change directory.

```
cd /etc
```
<img width="842" height="518" alt="image" src="https://github.com/user-attachments/assets/cec65580-b7dc-4fa8-b9d3-9b036f3aee48" />


# 3. Change your directory from /etc to /usr/bin and confirm using pwd.

```cd /usr/bin
```
to check it.
```pwd```

<img width="1002" height="561" alt="image" src="https://github.com/user-attachments/assets/7949f023-4fe3-46e6-9620-e06f7efe8f4f" />


# 4. Move one level up from your current directory.
```cd .. ``

<img width="1001" height="539" alt="image" src="https://github.com/user-attachments/assets/c606393b-5c0b-4136-9e55-3087cef21c5d" />


# 5. Return to your home directory from anywhere in the filesystem using a single command.
``` cd ```
<img width="998" height="528" alt="image" src="https://github.com/user-attachments/assets/c8cfea87-f648-49fb-bb8c-adc9e37e66d4" />

# 6. List all files and directories (including hidden ones) in your home directory.
``` ls -al ```
<img width="820" height="519" alt="image" src="https://github.com/user-attachments/assets/62eb2cb7-abe1-45f1-b261-bbee546e0de9" />

# 7. Display files in long format, showing file permissions, size, and date.
``` ls -l ``` here l stands for long list.
<img width="991" height="526" alt="image" src="https://github.com/user-attachments/assets/ccedd0f8-5a05-4566-a8f7-fbb9731eeb56" />

# 8. List all files in /var/log sorted by modification time, with the newest first.
``` ls -t /var/log ``` here t for time.
<img width="1004" height="540" alt="image" src="https://github.com/user-attachments/assets/ab8b9c8f-42e8-489c-906f-de473deaaadf" />


# 9. Create a directory named backup_files inside home directory
```
mkdir /home/chetan/backup_files
```
<img width="1002" height="548" alt="image" src="https://github.com/user-attachments/assets/94c674d3-50ea-4976-ad11-d86f5ae0991c" />



# 10. Create a nested directory structure home directory/projects/java/src in a single
command.
```
mkdir -p /home/chetan/projects/java/src
```
<img width="998" height="523" alt="image" src="https://github.com/user-attachments/assets/d155e36d-c183-4391-817c-33e59db4ff04" />


# 11. Create three empty files: log1.txt, log2.txt, and log3.txt in the current directory.
```
touch log1.txt log2.txt log3.txt
```
<img width="1003" height="515" alt="image" src="https://github.com/user-attachments/assets/14e2d655-2178-46ac-98f8-21159521fe52" />


# 12. Update the modification timestamp of log1.txt without changing its contents.
```cat >> log1.txt 
```
then enter and exit using ``` ctrl+D ``` & then ls -rtl and check time.

<img width="821" height="504" alt="image" src="https://github.com/user-attachments/assets/6f0d6abf-760a-4549-8e8c-0484b1687b9b" />


# 13. Display the content of the file /etc/oratab on the terminal.
```
cat /etc/oratab
```

<img width="821" height="499" alt="image" src="https://github.com/user-attachments/assets/adcff410-3fe0-4f15-bbe4-d1ebefa3cfd3" />

# 14. Combine the content of part1.txt and part2.txt into a new file named final.txt.
first i create 2 files part1 & part 2 and text to it using commands
```cat > part1.txt ``` and ``` cat > part2.txt ``` 
and then combined it into new file using command:
``` cat part1.txt part2.txt > final.txt ```
<img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/d8040358-88c1-4f9d-a82f-3d6aa9f23906" />


# 15. Count the number of lines, words, and characters in a file named /var/log
```
wc /var/log
```
here log is a directory not a file. instead i use command over final.txt file to count lines,words,characters.
<img width="824" height="494" alt="image" src="https://github.com/user-attachments/assets/133b82bc-a072-4747-9cd4-e466e90a3585" />


# 16. Display only the number of lines in /etc/services.
```
wc -l /etc/services
```
<img width="820" height="476" alt="image" src="https://github.com/user-attachments/assets/97c9b7c5-3956-4e7b-8271-67a06c81771b" />


# 17. Find all lines containing the word “error” inside /var/log.

/var/log is a directory.
<img width="819" height="449" alt="image" src="https://github.com/user-attachments/assets/2504c666-9ff7-4c04-adb1-5b55ea8b37f2" />




# 18. Search recursively for the keyword “error” inside /var/log.
```
grep error -R /var/log
```

<img width="822" height="503" alt="image" src="https://github.com/user-attachments/assets/b3fa2062-3594-46c0-90f8-cf697c7a758a" />



# 19. Count how many times the word “failed” appears in auth.log. (not a directory)
# 20. Copy a file named part1.txt from home location to /backup /. (not a directory)
# 21. Copy an entire directory /scripts (including its contents) to /backup/scripts/.  (not a directory).
# 22. Rename the file part1.txt to data_old.txt.
```
mv part1.txt old.txt
```
<img width="823" height="519" alt="image" src="https://github.com/user-attachments/assets/26551b8a-89c1-469b-9128-e8f929f5b5f4" />

# 23. Move all .txt files from home directory to home directory/backup.
```
mv /home/chetan/*.txt /home/chetan/backup/
```
# 24. Display the full calendar for the year 2026.
```cal``` command to display calendar.
<img width="1004" height="564" alt="image" src="https://github.com/user-attachments/assets/918b9c09-cb85-45a7-b170-c03716ee15d4" />


# 25. Show the calendar for the current month along with the previous and next month.
```
 cal -3 
```

<img width="820" height="456" alt="image" src="https://github.com/user-attachments/assets/77f731ee-35cc-4adc-bae1-5beff92f2704" />


