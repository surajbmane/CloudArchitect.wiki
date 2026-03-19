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

for checking hide file

ls -a

<img width="527" height="50" alt="image" src="https://github.com/user-attachments/assets/9610d0b8-70f6-4a94-8464-50edf0d31539" />



<img width="1061" height="163" alt="image" src="https://github.com/user-attachments/assets/fbe4bc2c-3e6a-420d-9074-bc2edee475ea" />

