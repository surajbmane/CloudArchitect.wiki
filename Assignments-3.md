# 1. Create a file fl02.txt with following text

Linux is a powerful open-source operating system based on Unix architecture.
It is widely used in servers, cloud computing, and enterprise environments.
Linux supports multiuser and multitasking capabilities efficiently.
It is known for its stability, security, and high performance.
The Linux kernel was created by Linus Torvalds in 1991.
There are many Linux distributions such as Ubuntu, Red Hat, and CentOS.
Linux provides a strong command-line interface for system administration.
It supports various file systems like ext4, XFS, and Btrfs.
Most supercomputers and large data centers run on Linux.
Due to its flexibility and customization options, Linux is highly preferred by
developers and IT professionals.
 
Vi flo2

type the text 

save the file  (press escape button and then :wq)

check the file

cat flo2


# 2. Find the No. of lines , No. of words and No. of character in the above file
wc -l flo2 

wc -w flo2

wc -c flo2

<img width="973" height="202" alt="image" src="https://github.com/user-attachments/assets/c43ff784-2501-4cd4-ad04-386fcfd4214c" />

# 3. change the permission of the above file as following owner rwx group user rw- and public r-x

chmod 765 flo2

<img width="875" height="318" alt="image" src="https://github.com/user-attachments/assets/42ffc72e-0887-42ea-9b48-04d4a2835968" />


# 4. copy the file to project directory with a different name as flie.txt




# 5. copy project directory into u01 directory

cp -r project u01 

<img width="973" height="242" alt="image" src="https://github.com/user-attachments/assets/6bbc3254-7d24-4a07-9cf1-a970514b027c" />


# 6. Hide project directory

mv project .project

<img width="527" height="50" alt="image" src="https://github.com/user-attachments/assets/9610d0b8-70f6-4a94-8464-50edf0d31539" />


for checking hide file

ls -a

<img width="1061" height="163" alt="image" src="https://github.com/user-attachments/assets/fbe4bc2c-3e6a-420d-9074-bc2edee475ea" />


# 7. Unhide project directory

mv .project project

<img width="623" height="552" alt="image" src="https://github.com/user-attachments/assets/36bd37a0-6762-4c32-ade2-5b031924fbc9" />

# 8. rename project directory as project_new

mv project project_new

<img width="562" height="95" alt="image" src="https://github.com/user-attachments/assets/c5688110-7f2a-4dd0-8d65-f2210e34e9fa" />

# 9. Remove project_new directory

rmdir project_new

<img width="612" height="46" alt="image" src="https://github.com/user-attachments/assets/8c3fc33c-1886-4cb0-88a8-8cdeafbf1bc2" />


# 10. search linux word in the file fl02.txt

grep linux fl02

<img width="1418" height="192" alt="image" src="https://github.com/user-attachments/assets/0011c8ed-144f-45fe-a046-790d53482b4a" />


# 11. Display all lines from file fl02.txt except the lines with word linux

grep -v linux flo2

<img width="1126" height="322" alt="image" src="https://github.com/user-attachments/assets/df7c7fec-a044-416c-87b7-3d63abef0aed" />


<img width="1126" height="322" alt="image" src="https://github.com/user-attachments/assets/52143566-e8f6-4501-8582-38fc7d5689c1" />

