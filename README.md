# OS-Linux-commands-Shell-scripting
Operating systems Lab exercise
# Linux commands-Shell scripting
Linux commands-Shell scripting

# AIM:
To practice Linux Commands and Shell Scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Execute the following commands

### Step 3:

Testing the commands for the desired output. 

# COMMANDS:
### Create the following files file1, file2 as follows:
cat > file1
```
chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
```
cat > file2
```
anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
```
### Display the content of the files
cat < file1
## OUTPUT

<img width="422" height="181" alt="627043824-85c3764f-65ca-43a5-824a-6914300a9b51" src="https://github.com/user-attachments/assets/e35d5cf9-39f1-4235-a0a8-965e152eddcd" />



cat < file2
## OUTPUT

<img width="382" height="197" alt="627044005-5d9e0ce6-8661-42fe-a86a-b98427fa8270" src="https://github.com/user-attachments/assets/c9442a91-ccc8-447f-9712-f4ac060aedc8" />


# Comparing Files
cmp file1 file2
## OUTPUT

 <img width="426" height="95" alt="627044245-00828879-46e6-4622-b056-ea1a970b2ba1" src="https://github.com/user-attachments/assets/1993b3aa-c6a7-43a8-ba00-b0584dedf6fb" />

comm file1 file2
 ## OUTPUT
 
<img width="550" height="292" alt="627044504-ad47e135-1c08-4ba6-8c20-cd0195fa95a6" src="https://github.com/user-attachments/assets/34ef6e0a-9956-4f2d-a048-8fbe9a9dc33e" />

 
diff file1 file2
## OUTPUT

<img width="455" height="317" alt="627044721-19c310b8-8818-4afe-b60f-ce390e0a3665" src="https://github.com/user-attachments/assets/ee04dd79-435b-41d2-a534-8b3077e122c7" />


#Filters

### Create the following files file11, file22 as follows:

cat > file11
```
Hello world
This is my world
^d
```
## OUTPUT

<img width="415" height="92" alt="627045737-1bc131dc-7120-46d8-99d6-ef56f0cd0f79" src="https://github.com/user-attachments/assets/693ae3f6-c414-40f1-843f-dc9e1f38d80e" />

cat > file22
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
```
## OUTPUT

<img width="437" height="127" alt="627045905-b731a65e-5614-4e09-a001-05b541242a06" src="https://github.com/user-attachments/assets/a9f382f0-0832-41f2-9c27-6dc6df5f87bf" />



cut -c1-3 file11
## OUTPUT

<img width="421" height="107" alt="627046047-dee9e8ec-43b6-4744-9ac1-51f263ea34ce" src="https://github.com/user-attachments/assets/bff6b078-a28f-4f3c-a6c3-4df8d9eb85e0" />



cut -d "|" -f 1 file22
## OUTPUT

<img width="425" height="127" alt="627046323-d815891d-1fbf-4d4d-b701-624f7c1364ce" src="https://github.com/user-attachments/assets/c71d7180-8ebe-44e4-a093-2772f549a745" />


cut -d "|" -f 2 file22
## OUTPUT

<img width="366" height="122" alt="627046605-b9048550-afb9-428d-b986-626f20325e9a" src="https://github.com/user-attachments/assets/c0feb41a-2f08-4f06-8d72-229b485a5bf4" />


cat < newfile 
```
Hello world
hello world
^d
````
cat > newfile 
Hello world
hello world
## OUTPUT

<img width="437" height="112" alt="627047418-158d920b-6b0c-4485-9b47-72a3c5d97a80" src="https://github.com/user-attachments/assets/8250c982-2a21-4e3a-b8a2-0e3ed3719546" />

 
grep Hello newfile 
## OUTPUT

<img width="327" height="76" alt="627050385-b5bc6b48-9ef8-4123-9b2f-c2a2bda45df0" src="https://github.com/user-attachments/assets/99b3a9c4-002a-4015-ba97-45e9c4d1e866" />


grep hello newfile 
## OUTPUT


<img width="277" height="137" alt="627051371-51638577-c272-461f-97f8-34dc7476e844" src="https://github.com/user-attachments/assets/94f49405-ad58-4bb7-bddf-8c317a935015" />


grep -v hello newfile 
## OUTPUT

<img width="362" height="77" alt="627051621-63c5b410-455a-4a02-9b02-1c6f4e4bcec6" src="https://github.com/user-attachments/assets/19f52472-ce78-4583-95e9-53c9d5931d30" />


cat newfile | grep -i "hello"
## OUTPUT


<img width="502" height="171" alt="627052060-60636515-374b-4009-8fa2-ad7990264bfd" src="https://github.com/user-attachments/assets/b654af20-3fd6-49cc-be92-c6ba0ef6ba78" />


cat newfile | grep -i -c "hello"
## OUTPUT

<img width="476" height="81" alt="627052392-be97679d-1a7f-473a-8939-093ede1decbf" src="https://github.com/user-attachments/assets/f048bbf9-817c-49ae-92b9-f2413bc42e8c" />



grep -R ubuntu /etc
## OUTPUT

<img width="801" height="557" alt="627052806-ae09ecc8-ebfa-4669-9361-f397f6e0b84f" src="https://github.com/user-attachments/assets/578a7f47-d29e-45c0-ab0c-a76616a6f3fc" />


grep -w -n world newfile   
## OUTPUT

<img width="422" height="132" alt="627053344-e27121b6-44a4-471f-be12-42ff8c8d08cb" src="https://github.com/user-attachments/assets/94aa28f2-8b1f-4a6d-84d7-fe69dca6523a" />


cat < newfile 
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
```

cat > newfile
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
 ```

## OUTPUT

<img width="502" height="347" alt="627053973-69a62b1e-f677-4a9b-b98a-4115bc444250" src="https://github.com/user-attachments/assets/8308620e-64e4-4acd-836c-eb29477a7e4d" />

egrep -w 'Hello|hello' newfile 
## OUTPUT

<img width="451" height="131" alt="627054203-3d1dcac4-54e0-4663-aacb-fcbe92c2c439" src="https://github.com/user-attachments/assets/6f885159-3945-4246-a198-3a147b767446" />


egrep -w '(H|h)ello' newfile 
## OUTPUT

<img width="616" height="152" alt="627258404-aeaa6a14-8deb-4095-a395-1ad2528d5455" src="https://github.com/user-attachments/assets/03bbcfbf-89f4-4cea-82fe-fe1dbd3462c6" />


egrep -w '(H|h)ell[a-z]' newfile 
## OUTPUT

<img width="462" height="107" alt="627273649-ce8b77e5-076a-4bdc-bd26-503d1d705449" src="https://github.com/user-attachments/assets/8437f842-64fc-4c5d-9376-ffd546d71884" />



egrep '(^hello)' newfile 
## OUTPUT

<img width="446" height="81" alt="627273893-d4df2506-9ba6-4a7f-9be3-b02114a2c4fe" src="https://github.com/user-attachments/assets/52540ed2-7902-4ada-a8a6-5f325779d1c8" />


egrep '(world$)' newfile 
## OUTPUT

<img width="452" height="110" alt="627274168-3a4c5b2f-521b-48ee-92f0-1023e643f121" src="https://github.com/user-attachments/assets/30d79b1b-db7c-43b8-94e6-135f53176491" />


egrep '(World$)' newfile 
## OUTPUT

<img width="481" height="80" alt="627274362-97119d37-0589-4811-9205-139fb2a125a2" src="https://github.com/user-attachments/assets/897d7f3b-4ceb-4358-a8fb-596e9ea5e260" />

egrep '((W|w)orld$)' newfile 
## OUTPUT

<img width="502" height="137" alt="627274604-9c1b0ea0-a206-4a2e-867e-e70da3c41580" src="https://github.com/user-attachments/assets/5b4882e5-c676-413c-a0fa-7c196913ec3b" />


egrep '[1-9]' newfile 
## OUTPUT

<img width="511" height="82" alt="627274757-3b821cd8-f37c-4f23-84cd-b35cf2e6cbfb" src="https://github.com/user-attachments/assets/5782ce62-6bff-450a-8b95-ea3cd6a169c5" />


egrep 'Linux.*world' newfile 
## OUTPUT

<img width="502" height="76" alt="627274973-a48bd0b2-40a3-416e-87c4-d1b1b8ca4d2a" src="https://github.com/user-attachments/assets/38f5a0f7-d93e-427c-8eb9-b882dfd8203b" />

egrep 'Linux.*World' newfile 
## OUTPUT

<img width="515" height="82" alt="627275196-76ed0410-e67c-49ea-be99-42f025938e6c" src="https://github.com/user-attachments/assets/dba37518-1729-442a-9260-94d730ec62e7" />

egrep l{2} newfile
## OUTPUT

<img width="477" height="106" alt="627275388-1feaaeab-c7bf-4622-ade0-cc97c3b161e4" src="https://github.com/user-attachments/assets/0297af3c-e0e5-4749-9719-dccc0e86b7ef" />


egrep 's{1,2}' newfile
## OUTPUT 

<img width="455" height="122" alt="627275584-d461e47f-2f8b-464d-a24c-46846960daf3" src="https://github.com/user-attachments/assets/b787873e-cdd6-4bc9-ab8e-bd51ad294a91" />


cat > file23
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
```


sed -n -e '3p' file23
## OUTPUT

<img width="447" height="86" alt="627275962-0b316301-f984-4433-b938-11d32f29ec9d" src="https://github.com/user-attachments/assets/d713da61-da0a-4aa7-b621-e3ddb24f9830" />


sed -n -e '$p' file23
## OUTPUT

<img width="505" height="82" alt="627276131-78df2f6d-1ae7-4af9-b13a-9bb193da105d" src="https://github.com/user-attachments/assets/a0f8ebbf-9cb9-432e-85af-16f8fb4bda2d" />


sed  -e 's/Ram/Sita/' file23
## OUTPUT

<img width="535" height="256" alt="627276348-60d0100a-6e60-4d7b-b96f-0c569716ecc5" src="https://github.com/user-attachments/assets/e7b4064b-40e1-473b-985f-21fa8c792b2f" />


sed  -e '2s/Ram/Sita/' file23
## OUTPUT

<img width="527" height="252" alt="627276614-d0d5aa8a-2d5d-4815-94ef-619f8452bac3" src="https://github.com/user-attachments/assets/f202d1ab-b328-4c5c-bfe2-fded012bb8f0" />


sed  '/tom/s/5000/6000/' file23
## OUTPUT

<img width="602" height="257" alt="627276904-ee87ce34-cf59-4adf-a362-2d01742fed7d" src="https://github.com/user-attachments/assets/0c99d8d8-4e5c-49d0-87d2-83c4fe0dc1b4" />


sed -n -e '1,5p' file23
## OUTPUT

<img width="476" height="185" alt="627277142-1b4fb9d2-56b2-4822-a00a-98f693e0a41b" src="https://github.com/user-attachments/assets/4a9ba686-41d0-4850-aa83-8a47e6383948" />


sed -n -e '2,/Joe/p' file23
## OUTPUT


<img width="500" height="132" alt="627277298-d58f0818-927e-41c0-949e-28898ce48930" src="https://github.com/user-attachments/assets/10af3151-715d-4941-a7a4-484932150893" />


sed -n -e '/tom/,/Joe/p' file23
## OUTPUT

<img width="486" height="107" alt="627277512-072f03aa-5e4a-4e65-b3a1-0deab6e68e5b" src="https://github.com/user-attachments/assets/6b6155fa-d9c7-4da5-8889-44a7a2a80d84" />


seq 10 
## OUTPUT

<img width="467" height="302" alt="627277765-2c03d7de-631a-4fa2-a526-1a226196cf86" src="https://github.com/user-attachments/assets/9bca8a1c-b32c-4b29-af42-57cf1e1f6858" />


seq 10 | sed -n '4,6p'
## OUTPUT

<img width="422" height="127" alt="627277980-12edc6f2-3fab-4766-aaf6-6aac1a71577b" src="https://github.com/user-attachments/assets/6068a845-9ff4-4319-add7-f1cfbb251370" />


seq 10 | sed -n '2,~4p'
## OUTPUT

<img width="425" height="125" alt="627278177-553fbaee-7bc5-463f-8968-5f6ea69e489e" src="https://github.com/user-attachments/assets/8236bc44-4de5-45f1-a9dc-f8a2753c0991" />


seq 3 | sed '2a hello'
## OUTPUT

<img width="517" height="155" alt="627278485-bccba5b4-df67-4b9d-8c38-cfd686b9d5a4" src="https://github.com/user-attachments/assets/f224f4f0-a704-47fb-bbcd-74789593d24c" />


seq 2 | sed '2i hello'
## OUTPUT

<img width="452" height="125" alt="627278716-8eb2e52f-ad62-4c6b-b2d6-953ded484122" src="https://github.com/user-attachments/assets/7b273fa4-19ff-4897-ace8-d5986058cb2a" />

seq 10 | sed '2,9c hello'
## OUTPUT

<img width="472" height="127" alt="627278942-beb197c2-f4e0-4a53-bf50-3ad2c68156b7" src="https://github.com/user-attachments/assets/8eff550d-d59a-4c8c-904b-87ade27a573e" />

sed -n '2,4{s/^/$/;p}' file23
## OUTPUT

<img width="491" height="131" alt="627279187-a3010957-10ce-4383-b28a-d987f97a3a75" src="https://github.com/user-attachments/assets/ad795251-0576-4254-b3fb-0b470fe1b28a" />


sed -n '2,4{s/$/*/;p}' file23
## OUTPUT

<img width="505" height="136" alt="627279432-dff09f1b-5b37-4d5a-8987-799d9461790b" src="https://github.com/user-attachments/assets/b9a9e565-3265-4e8f-a89c-6edac7734f53" />


#Sorting File content
cat > file21
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
sort file21
## OUTPUT

<img width="542" height="357" alt="627279857-3edc9f60-074a-47f3-b3f5-7ed82bf6ac41" src="https://github.com/user-attachments/assets/29321566-ba00-4c67-b99d-36537d90f153" />

cat > file22
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
uniq file22
## OUTPUT

<img width="677" height="375" alt="627280300-f93c644b-5c0b-4dfc-a000-632580b51e02" src="https://github.com/user-attachments/assets/bd80d06f-1856-448a-b224-2c47e83441e5" />


#Using tr command

cat file23 | tr [:lower:] [:upper:]
 ## OUTPUT
 
<img width="532" height="252" alt="627280522-7206006a-160a-4cb1-8961-904ba78ae67e" src="https://github.com/user-attachments/assets/215d3d60-c77b-4826-b033-1379b58d1996" />

cat < urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
^d
 ```
cat > urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
 ```
## OUTPUT

<img width="477" height="256" alt="627281143-d1dea4a9-717b-4f2a-aac7-4ec89b04da11" src="https://github.com/user-attachments/assets/68923fd6-64d6-4a80-bde4-064b9bc73804" />

cat urllist.txt | tr -d ' '
 ## OUTPUT

<img width="491" height="130" alt="627281290-ff8a3926-ef09-4d71-a05c-a0acf390ac35" src="https://github.com/user-attachments/assets/4125c17c-a703-4c95-9df6-aa1711aa9d9f" />

 
cat urllist.txt | tr -d ' ' | tr -s '.'
## OUTPUT

<img width="552" height="132" alt="627281522-46099f13-9ea6-4a67-8645-9886d810b975" src="https://github.com/user-attachments/assets/d5bd5e60-8120-43c6-a6b3-93c36247b15c" />


#Backup commands
tar -cvf backup.tar *
## OUTPUT

<img width="670" height="702" alt="627281860-b8f70164-1807-4daa-b98b-cea5750cd332" src="https://github.com/user-attachments/assets/8c005cd9-e9cf-4434-8fb4-9ba452abe756" />

mkdir backupdir
 
mv backup.tar backupdir

cd backupdir
 
tar -tvf backup.tar
## OUTPUT

<img width="807" height="702" alt="627283978-0279c30b-364f-478a-9010-2f4c1578a1ed" src="https://github.com/user-attachments/assets/d433c0d4-5b70-4986-968c-361d3fc73935" />


tar -xvf backup.tar
## OUTPUT

<img width="738" height="693" alt="627284091-947ebe0a-8cdd-43f9-ad12-8cfc7112be7b" src="https://github.com/user-attachments/assets/ab1af0fd-9c28-4a5a-bb29-df2726011917" />

gzip backup.tar

ls .gz
## OUTPUT

 <img width="547" height="122" alt="627284321-c791fdba-9e03-44ae-8c63-ed75e578be56" src="https://github.com/user-attachments/assets/825dcf5d-8948-4233-adf5-d0abd619aacd" />

gunzip backup.tar.gz
## OUTPUT

 <img width="436" height="92" alt="627284445-b496290a-72f9-4cda-a2c8-9a00e22fb8d0" src="https://github.com/user-attachments/assets/2871de06-5092-404c-ab32-36ec69d17073" />

# Shell Script
```
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
```
chmod 755 my-script.sh
./my-script.sh
## OUTPUT

 <img width="516" height="227" alt="629994637-51fba364-2a53-407b-9401-f65b0ca45980" src="https://github.com/user-attachments/assets/1e114773-8113-45a9-9740-df3936e3924b" />

cat << stop > herecheck.txt
```
hello in this world
i cant stop
for this non stop movement
stop
```

cat herecheck.txt
## OUTPUT

<img width="452" height="272" alt="629994650-d47add4b-8c00-4b09-b970-5ab9799a53df" src="https://github.com/user-attachments/assets/782886df-fb63-4280-9d75-f8a12d052333" />

cat < scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $1#
echo 'The $$ is ' $$
ps
^d
 ```

cat scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $\#
echo 'The $$ is ' $$
ps
```
 
chmod 777 scriptest.sh
 
./scriptest.sh 1 2 3

## OUTPUT

 <img width="707" height="347" alt="629995157-4f052c9c-c23a-4dc6-b9a7-e8862abd075f" src="https://github.com/user-attachments/assets/f26d9f50-926e-4830-9ad8-463d631fdcd7" />

ls file1
## OUTPUT

<img width="293" height="74" alt="629995206-bf21dd0c-5c06-422a-8398-35b774381c51" src="https://github.com/user-attachments/assets/06b0aa74-48c3-4123-901b-79338a945152" />

echo $?
## OUTPUT 

<img width="377" height="75" alt="629995239-38390637-dff0-48d0-80c0-0facf4827b10" src="https://github.com/user-attachments/assets/d44e9b33-b73d-498a-b7ae-1452be713243" />

./one
bash: ./one: Permission denied
 
echo $?
## OUTPUT 

 <img width="367" height="80" alt="629995255-cfe4d8eb-5aad-4f0c-94f8-dc59d6378cd9" src="https://github.com/user-attachments/assets/2d8b6db9-2a44-40a8-ad13-bb3ec415d40c" />

abcd
 
echo $?
 ## OUTPUT
 
<img width="367" height="80" alt="629995263-ff9cb5e4-90b9-4465-ba3c-5b91ded86c0e" src="https://github.com/user-attachments/assets/741293bf-f59c-4978-9007-d3db0119e7e2" />


 
# mis-using string comparisons

cat < strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
^d
```

cat strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
```
## OUTPUT

<img width="827" height="281" alt="629995893-b95d35a9-0c40-4073-8c49-5a2da36cb6f7" src="https://github.com/user-attachments/assets/20f6e9a3-c71f-4d8b-8d19-d4f5b5ef1e98" />


chmod 755 strcomp.sh
 
./strcomp.sh 
## OUTPUT

<img width="677" height="156" alt="629996143-703409e0-0a4b-475a-8de6-10ee97365d44" src="https://github.com/user-attachments/assets/f8ccb835-867f-4b2f-8bb0-15ea242c9615" />

# check file ownership
cat < psswdperm.sh 
```bash
\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
```

cat psswdperm.sh 
```bash
/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
 ```
./psswdperm.sh
## OUTPUT

<img width="750" height="237" alt="629996519-b2021d18-d456-4669-b7db-5384fe4a3156" src="https://github.com/user-attachments/assets/fa9c6229-2ee3-4d98-bbd8-a9e42147d973" />

# check if with file location
cat>ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```
cat ifnested.sh 
```
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

./ifnested.sh 
## OUTPUT

<img width="657" height="475" alt="629996920-2e0b56e0-c8c7-406d-b79f-46d9519f8356" src="https://github.com/user-attachments/assets/6a83f580-b9f0-4c50-b04f-e2e51ace399e" />



# using numeric test comparisons
cat > iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
^d
```


cat iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
```

$ chmod 755 iftest.sh
 
$ ./iftest.sh 
## OUTPUT

<img width="613" height="166" alt="629997341-f3433adc-ed5f-43f3-8012-e7674971cd6c" src="https://github.com/user-attachments/assets/33994bff-4d3a-42d7-ba35-9ed5636951f8" />

# check if a file
cat > ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```

cat ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

$ chmod 755 ifnested.sh
 
$ ./ifnested.sh 
## OUTPUT

<img width="791" height="200" alt="629997677-86fc2cd3-99a6-452e-b54f-e30562ed27fc" src="https://github.com/user-attachments/assets/cdaf5f21-497a-4ad6-b8fa-1bfdc4d597d3" />


# looking for a possible value using elif
cat elifcheck.sh 
```bash
\#!/bin/bash
if [ $USER = Ram ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Rahim ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Robert ]
then
echo "Special testing account"
elif [ $USER = gganesh ]
then
echo "$USER, Do not forget to logout when you're done"
else
echo "Sorry, you are not allowed here"
fi
```

$ chmod 755 elifcheck.sh
 
$ ./elifcheck.sh 
## OUTPUT

<img width="782" height="167" alt="629998232-ea2d12b1-7b6f-443a-969c-b2d48df7c236" src="https://github.com/user-attachments/assets/0c260220-f513-422f-974c-79b01b2ccf2a" />


# testing compound comparisons
cat> ifcompound.sh 
```bash
\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
```
$ chmod 755 ifcompound.sh
$ ./ifcompound.sh 
## OUTPUT

<img width="890" height="177" alt="629998464-817aabcb-4be9-4746-80a4-f266fae602de" src="https://github.com/user-attachments/assets/495d268f-d2e9-48c2-8017-fae16e30d0ec" />

# using the case command
cat >casecheck.sh 
```bash
case $USER in
Ram | Robert)
echo "Welcome, $USER"
echo "Please enjoy your visit";;
Rahim)
echo "Special testing account";;
gganesh)
echo "$USER, Do not forget to log off when you're done";;
*)
echo "Sorry, you are not allowed here";;
esac
```
$ chmod 755 casecheck.sh 
 
$ ./casecheck.sh 
 ## OUTPUT
 
 <img width="587" height="137" alt="629998719-9dede2a9-ddb1-42ea-b083-3134229e66a0" src="https://github.com/user-attachments/assets/70cda561-24d3-4b4d-80d4-b7ee995fbbe1" />

cat > whiletest
```bash
#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
```
$ chmod 755 whiletest.sh
 
$ ./whiletest.sh
 
## OUTPUT

<img width="366" height="339" alt="629999166-70df3b4e-eec5-4e7d-bffc-ac8f141a91d3" src="https://github.com/user-attachments/assets/5ffee2a5-3312-4891-8913-88f84932d100" />

cat untiltest.sh 
```bash
\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
``` 
$ chmod 755 untiltest.sh
 
## OUTPUT

<img width="671" height="237" alt="629999476-6a3147dd-ab0e-4ec1-b5d5-25c6088ed331" src="https://github.com/user-attachments/assets/9bdea40e-1695-4a9a-9e8c-9d5612ea05da" />

 
cat forin1.sh 
```bash
\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
 ```
 
$ chmod 755 forin1.sh
 ## OUTPUT
 
 <img width="682" height="311" alt="629999760-167b7f63-df96-441f-badc-225d14fae7c9" src="https://github.com/user-attachments/assets/0194fcb3-0941-4e3d-9690-fa1d78fbca63" />

 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
 ```
 
$ chmod 755 forin2.sh
 ## OUTPUT
 
 <img width="737" height="221" alt="630000026-441af616-b478-4354-8b05-3972e40fb8db" src="https://github.com/user-attachments/assets/da09afe2-2b4c-4393-9476-0a43bb89a2d6" />

cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
```
$ chmod 755 forin2.sh
 
$ ./forin2.sh 
 ## OUTPUT
 
 <img width="737" height="221" alt="630000026-441af616-b478-4354-8b05-3972e40fb8db" src="https://github.com/user-attachments/assets/1d141270-23e3-4561-907c-a9bd7f41b571" />

cat forin3.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
```
$ ./forin3.sh 
 ## OUTPUT
 
 <img width="842" height="307" alt="630000439-47114637-9a0b-482a-a1b6-ee3a1831b2f1" src="https://github.com/user-attachments/assets/50dee161-f3ff-49b4-abf2-3ee98f982f7a" />

cat forin1.sh 
```bash
#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
```
$ chmod 755 forin1.sh

## OUTPUT

<img width="551" height="257" alt="630000782-ecf0e380-c59a-476b-886e-bd519963ff06" src="https://github.com/user-attachments/assets/310ac1f0-570d-4b86-9645-e5b5215adb72" />

cat forinfile.sh 
```bash
#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
```
$ chmod 777 forinfile.sh
$ cat cities
Hyderabad
Alampur
Basara
Warangal
Adilabad
Bhadrachalam
Khammam

## OUTPUT

<img width="517" height="257" alt="630001449-6f9acb7b-bc53-4491-9a36-18dd8d5d7888" src="https://github.com/user-attachments/assets/9e282408-d61b-425d-973f-b11cf1466274" />

cat forctype.sh 
```bash
#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
````
$ chmod 755 forctype.sh
$ ./forctype.sh 
## OUTPUT

<img width="600" height="230" alt="630001700-73393767-0cfb-4fda-b8e8-8398177f77af" src="https://github.com/user-attachments/assets/5b09dd2f-34d3-4221-aa58-1e3b7310f350" />

cat forctype1.sh 
```bash
#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
```
$ chmod 755 forctype.sh
$ ./forctype1.sh 
## OUTPUT

<img width="441" height="230" alt="630002111-29b3601e-f19e-4ad0-a24a-26ec33a785de" src="https://github.com/user-attachments/assets/89c2352c-c253-44d6-b420-8f688808563f" />

cat fornested1.sh 
```bash
#!/bin/bash
# nesting for loops
for (( a = 1; a <= 3; a++ ))
do
echo "Starting loop $a:"
for (( b = 1; b <= 3; b++ ))
do
echo " Inside loop: $b"
done
done
```
$ chmod 755 fornested1.sh
 
$ ./fornested1.sh 
 ## OUTPUT
 
<img width="517" height="402" alt="630002300-1d6440da-c151-415d-9017-6bdc4117a650" src="https://github.com/user-attachments/assets/176dc162-4f84-482f-b5aa-0c1fd71d1004" />

 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
break
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```
## OUTPUT

<img width="720" height="155" alt="630002683-ff5a968f-14f5-4d2d-ba6e-5baba0f6a128" src="https://github.com/user-attachments/assets/5efaa132-a3d6-4dbc-b112-3b54dcd688f3" />

$ chmod 755 forbreak.sh
 
$ ./forbreak.sh 
 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
continue
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```

 
$ chmod 755 forcontinue.sh
 
$ ./forcontinue.sh 
## OUTPUT

<img width="532" height="197" alt="630003081-b41ea305-b848-4922-adeb-04f6c4a0c832" src="https://github.com/user-attachments/assets/f21fdf0f-70e2-42a0-8b58-fbd02193f76a" />
 
cat exread.sh 
```bash
#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
 ```
 
$ chmod 755 exread.sh 
 
$ ./exread.sh 
## OUTPUT

<img width="600" height="155" alt="630003477-a6b26d7c-9aaa-4b08-ba18-1da0cdd83829" src="https://github.com/user-attachments/assets/ef491949-e01a-4beb-b9cb-571046adf616" />

 cat exread1.sh
```bash
#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
``` 
$ chmod 755 exread1.sh 

## OUTPUT


<img width="407" height="127" alt="630004176-859208e1-e2f5-4b7a-bd20-353060b2fecd" src="https://github.com/user-attachments/assets/7d122474-e7b1-47cc-a5a4-9cc3c75116af" />

$ ./exread1.sh 
 
cat funcex.sh
```bash
#!/bin/bash
# trying to access script parameters inside a function
function func {
echo $[ $1 * $2 ]
}
if [ $# -eq 2 ]
then
value=`func $1 $2`
echo "The result is $value"
else
echo "Usage: badtest1 a b"
fi
```
./funcex.sh 

 
 ./funcex.sh 1 2
## OUTPUT

 <img width="502" height="210" alt="630004644-ead5ecf8-e5fa-4e5b-91d3-cbddc7b0068f" src="https://github.com/user-attachments/assets/96078fcd-b762-48e3-96bc-d4208b218107" />



cat argshift.sh
```bash
#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
```
$ chmod 777 argshift.sh

## OUTPUT
$ ./argshift.sh 1 2 3

 <img width="309" height="127" alt="630005128-4dee4714-aa72-4d2f-98d0-7cc91205629c" src="https://github.com/user-attachments/assets/36f4df68-5124-4603-83ed-bee1512d8c83" />

 cat argshift1.sh
```bash
 #/bin/bash 
 # store arguments in a special array 
args=("$@") 
# get number of elements 
ELEMENTS=${#args[@]} 
 # echo each element in array  
# for loop 
for (( i=0;i<$ELEMENTS;i++)); do 
    echo ${args[${i}]} 
done
```
$ chmod 777 argshift.sh
## OUTPUT

<img width="486" height="172" alt="630005439-dcc57f64-f595-4024-8914-0ea759dcde9e" src="https://github.com/user-attachments/assets/ab516eb9-6d91-46a6-bfe1-d879189a3748" />

$ ./argshift.sh 1 2 3
 
cat argshift.sh
```bash
#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
```
## OUTPUT

<img width="665" height="462" alt="630006316-09ff7b62-33f8-49de-a73a-81aa5d134467" src="https://github.com/user-attachments/assets/3cb1874e-af3b-4ff8-9e7f-23e6db9a9ab0" />

 ./argshift.sh 1 2 3
 
 
cat > nc.awk
```bash
BEGIN{}
{
print len=length($0),"\t",$0 
wordcount+=NF
chrcnt+=len
}
END {
print "total characters",chrcnt 
print "Number of Lines are",NR
print "No of Words count:",wordcount
}
 ```
cat>data.dat
```bash
bcdfghj
abcdfghj
bcdfghj
ebcdfghj
bcdfghj
ibcdfghj
bcdfghj
obcdfghj
bcdfghj
ubcdfghj
```
awk -f nc.awk data.dat
## OUTPUT 

 <img width="472" height="381" alt="630006750-41aee01c-ddae-4604-8dc6-ea7e392d3c16" src="https://github.com/user-attachments/assets/2521d982-9b0c-4755-96fe-1b2595451e98" />

cat > palindrome.sh
```bash
#num=545
echo "Enter the number"
read num
s=0
rev=""
temp=$num
while [ $num -gt 0 ]
do
	# Get Remainder
	s=$(( $num % 10 ))
	# Get next digit
	num=$(( $num / 10 ))
	# Store previous number and
	# current digit in reverse
	rev=$( echo ${rev}${s} )
done
if [ $temp -eq $rev ];
then
	echo "Number is palindrome"
else
	echo "Number is NOT palindrome"
fi
```
## OUTPUT 

<img width="590" height="185" alt="630007348-ac9c13f5-8ad4-4f9d-9e84-ff7c2a6288a3" src="https://github.com/user-attachments/assets/6cfe8f48-f2b2-43fd-b50a-e895192e39bf" />


# RESULT:
The Commands are executed successfully.
