Linux Commands for DevOps:

1. pwd -----------> prints present working directory. So if the user wants to know in which directory they are present currently or at the moment they can simply typr pwd and hit enter and it will give the exact path of the Directory they are in currently.

ec2-user@ip-172-31-3-213 ~ $ pwd
/home/ec2-user

2. whoami ----------> whoami displays the username of the currently logged in user.It is useful in determining which user accopunt you have currently logged in as.

ec2-user@ip-172-31-3-213 ~ $ whoami
ec2-user

3. ls -------------> it lists everything inside a folder/directory :

ec2-user@ip-172-31-3-213 ~/Linux-Commands-Practice $ ls
Linux-Commands-For-DevOps-Documentation.md  linux-session-5Sept26.txt  testdir

## We use several flags with ls command to view the contents of a directory in different format:

i) ls -l --------> lists everything in long/detailed format

ec2-user@ip-172-31-3-213 ~/Linux-Commands-Practice $ ls -l
total 100
-rw-r--r--. 1 ec2-user ec2-user     0 Sep  5 11:48 Linux-Commands-For-DevOps-Documentation.md
-rw-r--r--. 1 ec2-user ec2-user 98583 Sep  5 10:16 linux-session-5Sept26.txt
drwxrwxr-x. 5 ec2-user ec2-user    45 Sep  5 09:58 testdir

ii) ls -al -------> lists everything inside a folder including hidden files/folders in long format

ec2-user@ip-172-31-3-213 ~/Linux-Commands-Practice $ ls -al
total 140
drwxr-xr-x. 4 ec2-user ec2-user 16384 Sep  5 12:02 .
drwx------. 4 ec2-user ec2-user   142 Sep  5 10:22 ..
-rw-r--r--. 1 ec2-user ec2-user 12288 Sep  5 12:16 .Linux-Commands-For-DevOps-Documentation.md.swo
-rw-r--r--. 1 ec2-user ec2-user 12288 Sep  5 11:51 .Linux-Commands-For-DevOps-Documentation.md.swp
drwxr-xr-x. 7 ec2-user ec2-user   150 Sep  5 11:27 .git
-rw-r--r--. 1 ec2-user ec2-user     0 Sep  5 11:48 Linux-Commands-For-DevOps-Documentation.md
-rw-r--r--. 1 ec2-user ec2-user 98583 Sep  5 10:16 linux-session-5Sept26.txt
drwxrwxr-x. 5 ec2-user ec2-user    45 Sep  5 09:58 testdir

iii) ll --------> long list --- ll is usually an alias for ls -l , it displays files and directories in long/detailed format including permissions,owner,group,size and modification time

ec2-user@ip-172-31-3-213 ~/Linux-Commands-Practice $ ll
total 100
-rw-r--r--. 1 ec2-user ec2-user     0 Sep  5 11:48 Linux-Commands-For-DevOps-Documentation.md
-rw-r--r--. 1 ec2-user ec2-user 98583 Sep  5 10:16 linux-session-5Sept26.txt
drwxrwxr-x. 5 ec2-user ec2-user    45 Sep  5 09:58 testdir

iv) ls -lt --------> lists everything inside a folder in a time sorted order, that is the newest file shows on top and the oldest at the bottom:

ec2-user@ip-172-31-3-213 ~/Linux-Commands-Practice $ ls -lt
total 100
-rw-r--r--. 1 ec2-user ec2-user     0 Sep  5 11:48 Linux-Commands-For-DevOps-Documentation.md
-rw-r--r--. 1 ec2-user ec2-user 98583 Sep  5 10:16 linux-session-5Sept26.txt
drwxrwxr-x. 5 ec2-user ec2-user    45 Sep  5 09:58 testdir

v) ls -lrt -------> lists everything inside a folder in a reverse time sorted order, that is the oldest file shows on top and the newest file shows at the bottom:

ec2-user@ip-172-31-3-213 ~/Linux-Commands-Practice $ ls -lrt
total 100
drwxrwxr-x. 5 ec2-user ec2-user    45 Sep  5 09:58 testdir
-rw-r--r--. 1 ec2-user ec2-user 98583 Sep  5 10:16 linux-session-5Sept26.txt
-rw-r--r--. 1 ec2-user ec2-user     0 Sep  5 11:48 Linux-Commands-For-DevOps-Documentation.md

vi) ls -R -------> Recursive listing, lists contents of subdirectories

ec2-user@ip-172-31-3-213 ~/Linux-Commands-Practice $ ls -R
.:
Linux-Commands-For-DevOps-Documentation.md  linux-session-5Sept26.txt  testdir

./testdir:
test1  test2  test3

./testdir/test1:
FirstDir

./testdir/test1/FirstDir:
Child1Dir

./testdir/test1/FirstDir/Child1Dir:
CopiedFile2  File2  File3  NewFile1

./testdir/test2:

./testdir/test3:
ec2-user@ip-172-31-3-213 ~/Linux-Commands-Practice $ \

vii) ls -d ------> List directory itself
