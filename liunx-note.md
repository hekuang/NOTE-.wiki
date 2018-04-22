 
# Create user for Ubuntu
[Ubuntu16.04系统中创建新用户](https://blog.csdn.net/timothy93bp/article/details/77679000)

**usermod: no changes：**
Just create a home directory for them and grant them permissions.

`mkdir /home/$user `

`chown $user:$user /home/$user`

**一次创建多个文件，用{}** 😄  `mkdir {Documents,data,source}`
