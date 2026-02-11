# C5
#include<stdio.h>
#include<math.h>
int main()
{
    fioat principle,rate,time,CI;
    printf("enter principle(amount);");
    scanf("%F",&principle);
    printf("enter time:");
    scanf("%F",&time);
    printf("enter rate:");
    scanf("%F",&rate);
    CI=principle*(power((1+rate/100),time));
    printf("compound interest=%F",CI);
    return 0;
}
