Welcome to the cowpatty-4.7-multithreaded wiki!

I have added pthread (multithreading) support to the cowpatty v4.6 genpmk.c tool.
In the future, I will be adding pthread support to the cowpatty.c hashfile attack as well.
Changes made to Makefile:
 -added the -f switch to rm to hide the file not found errors when running make clean
 -linking the pthread library.
I fixed some 'set but not used' compiler warnings in both genpmk.c and cowpatty.c.
I changed the %u printf modifier to %zu when printing the size_t type in both genpmk.c and cowpatty.c
I fixed a bug after the stat call where genpmk.c would exit instead of creating a new hashfile if it didn't exist already.