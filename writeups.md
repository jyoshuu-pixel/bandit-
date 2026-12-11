# level 0
--
Successfully established an SSH connection to the OverTheWire Bandit server using Kali Linux, logged in as bandit0, explored the remote directory,
and retrieved the password for Level 1 from the readme file.
the password used to enter this level : bandit0
--
#level 1
--
Successfully identified a file named - in the Bandit Level 1 home directory and accessed its contents using the cat ./- command to retrieve the
password for Level 2.
the password used for enter this level :6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
--
#level 2
Successfully identified the file named --spaces in this filename-- in the Bandit Level 2 home directory and retrieved the next-level password using
the cat command with quotation marks.
the password used for enter this level : PK8fYLZg2hnHSz83plBL1iEPKdD3QToB

#level 3 to level 4
--
By using the ls-a command i saw the hidden file present in the inhere directory.after that using the cat 
command i am able to see the password for the next bandit
the password used to enter this level:7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
--

#level 4 to level 5
--
By using the command ls -la finding the files present in the inhere directory after that by using the command
file ./* identified the type of file either it is human readable or not then after knowing that reading
the file by using cat command
the password used to enetr this level:xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
--

#level 5 to level 6
--
By using the command find . -type f -size 1033c ! -executable we find the type of the file present in thedirectory after that using the file command we can understand that type of file in it at last using the cat command we came to know about the password for the next level
the password used to enter this level : 6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
--
#level 6 to level 7
--
By using the command find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null we can understand the file which is in that format and we can get the file after using the cat command 
cat /var/lib/dpkg/info/bandit7.password we can read the password present in it
the password used to enter this level : pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
--
# level 7 to level 8
--
By using the command ls i found the file data.txt in it then i used the grep command to find the millionth and the command used is grep "millionth" data.txt atlast i found the password for the next level
the password used to enter this level is : Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
--

#level 8 to level 9
--
By using the command ls at first i find the data.txt directory then by using the sort command to arranges the lines alphabetically, placing identical lines together.after that using the command 
sort data.txt | uniq -u which occurs at once then it is the password for the next level
the password used to enter this level is : VR1ljMayciFxbnUokuQmJFw6QC9VKtub
--

#level 9 to level 10
--
By using the command strings data.txt to displays readable text from a file, even if the file contains binary data after that using strings data.txt | grep "=" command to Find the text preceded by = and atlast we get the password for the next level
the password used to enter this level is : EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
--
#level 10 to level 11
--
By using the command ls i came tl know the directories present in it then using the cat command cat.txt we read the file then to decode it we use the command base64 -d data.txt at last after this we got the password for the next level.
the password used to enter this level is :B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
--

#level 11 to level 12
--
By using the command cat data.txt we used to read the data presemt in it then after this to rotate/translate the letters by 13 positions we use the command cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m' and after entering this command we got the password for the next bandit
the password used to enter this level : pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
--

#level 12 to level 13
--
I created a temporary directory using mktemp -d and copied data.txt into it. I converted the hexdump using xxd -r and identified the file types using file. I repeatedly decompressed the files using gzip, bzip2, and tar until I obtained a readable ASCII text file. Finally, I used cat data8 to retrieve the password for Level 13.
the password used to enter this level is : GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
--

#level 13 to level 14
--
connected to Bandit Level 13 using ssh bandit13@bandit.labs.overthewire.org -p 2220 and checked the files using ls. Then, I used exit to return to Kali and created a folder using mkdir -p /tmp/bandit13. I copied the private key using scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private /tmp/bandit13/ and changed its permissions using chmod 600 /tmp/bandit13/sshkey.private. Next, I logged in as Bandit 14 using ssh -i /tmp/bandit13/sshkey.private bandit14@bandit.labs.overthewire.org -p 2220. Finally, I verified the login using whoami and retrieved the next password using cat /etc/bandit_pass/bandit14.
the password used to enter this level is : qQYQiHOBPR8zR61qxYqX45quvihF2uzk
--

#level 14 to level 15
--
the password used to enter this level : aaWecNkG4FhxJQxz07uiwzVP6bJiYS65



