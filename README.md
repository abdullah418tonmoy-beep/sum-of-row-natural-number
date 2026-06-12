#include<stdio.h>

int main()
{
    int n, i = 1, sum = 0;

    printf("Enter last num: ");
    scanf("%d", &n);

    while(i <= n)
    {
        sum += i;

        if(i < n)
            printf("%d+", i);
        else
            printf("%d=%d", i, sum);

        i++;
    }

    return 0;
}
