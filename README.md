# C-5
Programme to add 2 numbers
#include<stdio.h>
union data{
int i;
floatf;
charch;
};
int main(){
union data d;
d.i=10;
printf("integer : %d \n", d.i);
d.ch='a';
printf("character:%c\n", d. ch)
return 0;
}

