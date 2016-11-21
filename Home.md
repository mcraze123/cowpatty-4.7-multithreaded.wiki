Welcome to the cowpatty-4.7-multithreaded wiki!<br /><br />

A summary of my modifications are as follows:<br />
I have added pthread (multithreading) support to the cowpatty v4.6 genpmk.c tool.<br />
In the future, I will be adding pthread support to the cowpatty.c hashfile attack as well.<br />
Changes made to Makefile:<br />
 -added the -f switch to the rm command to hide the file not found errors when running make clean.<br />
 -linking the pthread library.<br />
I fixed some 'set but not used' compiler warnings in both genpmk.c and cowpatty.c.<br />
I changed the %u printf modifier to %zu when printing the size_t type in both genpmk.c and cowpatty.c<br />
I fixed a bug after the stat call where genpmk.c would exit instead of creating a new hashfile if it didn't exist already.<br /><br /><br /><br />

Please check out my blogpost describing my work at: [My Coding Blog](http://crazesweb.blogspot.com/2016/11/pthread-support-added-for-cowpatty-46.html)<br />