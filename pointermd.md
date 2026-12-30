## 1. Reverse a string without using an additional array
``` c
#include <stdio.h>

int stringlength(char *str) {
    int count =0;
    while(*str !='\0') {
            count++;
            str++;
    }
    return count;
}

void revstr(char *str) {
    int len = stringlength(str);
    int left =0;
    int right = len -1;
    while (left < right) {
            char temp = str[left];
            str[left] = str[right];
            str[right] = temp;
            left++;
            right--;
    }
}

int main() {
    char str[] = "thanga";
    printf("%s \n",str);
    revstr(str);
    printf("%s \n",str);
}

// Expected output:
//    thanga 
//    agnaht 
```
## 2. Implement your own memcpy()
