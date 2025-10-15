# 1) Find your current path

Syntax - pwd

![Screenshot 2025-09-22 current path](https://github.com/user-attachments/assets/328abf7f-0999-4667-a952-8d35fb48ba18)

# 2) By entering one command change your path to “/”

Syntax - cd ../..


![Screenshot 2025-09-22 one command to root](https://github.com/user-attachments/assets/04144498-812f-43f9-b631-4198ee95eec8)

# 3) Again change your path to “/home/ec2-user”

Syntax - cd

![Screenshot 2025-09-22 command for user directory](https://github.com/user-attachments/assets/52ac71df-15d9-4dbb-a594-8f9f12437f30)

# 4) Create a directory with your first name

Syntax - mkdir che3

![Screenshot 2025-09-22 create directory-1](https://github.com/user-attachments/assets/a534c19b-e646-4f9b-9f90-323abdc40f7d)

To check it command is “ls -rtl” (created directory will be at bottom).

[Screenshot 2025-09-22 create directory-2](https://github.com/user-attachments/assets/09215a10-fcc6-400a-aaa0-b765e12c3cbb)

# 5) Create a directory along with sub directory( Parent Directory : sub directory  <sha>)

Syntax - mkdir che3/patel

![Screenshot 2025-09-22 create directory-0](https://github.com/user-attachments/assets/0a918265-da9c-4b06-b62b-aa04ad3bd72a)
![Screenshot 2025-09-22 create directory along with subdirectory](https://github.com/user-attachments/assets/94cdb2e6-9bf1-412e-8534-65e6bf168ba4)

# 6) Long list all directory and files with hidden directory & files

Syntax - ls -al

![Screenshot 2025-09-22 list all files with hidden include](https://github.com/user-attachments/assets/b4c39867-0352-4ce2-9fee-7df56d753412)

# 7) Long list in reverse order

Syntax - ls -artl

![Screenshot 2025-09-22 list all file with hidden in reverse order](https://github.com/user-attachments/assets/0217c22e-a6ab-4a0d-b0f9-e0bedd07c113)

# 8) Redirect long list of / mount point to your directory which you had created with a file name

Snytax - ls - l / > che3/mylist

![Screenshot 2025-09-22 root content to mylist file](https://github.com/user-attachments/assets/f7e33530-7bbe-4494-965b-45db38010b4c)

# 9) Copy to <mylist> to <newmylist>

Syntax - cp che3/mylist mynewlist

![Screenshot 2025-09-22 copy mylist to mynewlist](https://github.com/user-attachments/assets/40ae4c60-d68c-484a-8d4b-a40c83eb1833)

to check it 

Syntax - ls -rtl 

![Screenshot 2025-09-22 copy mylist to mynewlist-2](https://github.com/user-attachments/assets/d0d7381b-f08b-40f6-abb2-1c7d90557895)

To check the content of file command is “cat mynewlist”
![Screenshot 2025-09-22 cat command](https://github.com/user-attachments/assets/8ecf203c-419c-4e27-80f4-551effff7509)


# 10) Rename to <mylist> to <mylist.old>

Syntax - mv che3/mylist mylist.old

![Screenshot 2025-09-22 rename mylist to mylist old](https://github.com/user-attachments/assets/be1e9d3a-f56d-48ad-92ca-d87fb8d583b0)
![Screenshot 2025-09-22 result of rename file](https://github.com/user-attachments/assets/0dc20b80-b63b-4017-9f0a-b4eec791ed6a)

 # 11) Create a new directory with your last name and a sub directory under ec2-user  directory (Using single command)

NOTE:- It will throw error if we use command “mkdir patel/sub” (we are creating both at the same time, usually parent directory already located)

We need to assign path for creating new directory/sub-directory in single command as below

Syntax - mkdir -p che3/patel/sub

![Screenshot 2025-09-22 create directory and subdirectory with assign path](https://github.com/user-attachments/assets/9e01e0a5-0bd7-495e-84aa-eb74fc69f739)

![Screenshot 2025-09-22 result of 1-11](https://github.com/user-attachments/assets/feeb1463-1e93-413f-993e-0eb554687830)

# 12) Copy <first name> directory to <last name>/<your location> directory

Syntax - cp -r che3 patel

![Screenshot 2025-09-22 copy directory to another directory](https://github.com/user-attachments/assets/b3f63ba2-a1ad-416f-bae1-85d50fa69226)

# 13) Delete directory from ec2-user directory

Syntax - rmdir empty-temp

![Screenshot 2025-09-22 1 13 2](https://github.com/user-attachments/assets/3e8be7c0-ca6a-49f8-98f2-7a51f43caff8)

# 14) Redirect the output of calendar 2025 to keeping all previous contain of the file

Syntax - 