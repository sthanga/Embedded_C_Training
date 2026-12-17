# hackerrank testing part
## ----------------------------------------------------------------------------------------------------
<img width="762" height="391" alt="image" src="https://github.com/user-attachments/assets/00561b26-8525-4497-9b92-6c79e6b564a9" />
<img width="459" height="540" alt="image" src="https://github.com/user-attachments/assets/9be968ea-e033-47f0-9a43-c645cedf65d7" />

## code
``` c
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

void calculate_the_maximum(int n, int k) {
  int orr =0, andd =0, xorr=0; // initalize the three variable
  for(int i=1; i<n; i++) {
     for (int j=i+1; j<=n; j++) {
        //printf("%d vs %d \n", i, j); //debug points
        //printf("%d - %d - %d \n",(i&j), (i|j ),(i^j )); //debug points
        
        if(((i&j)<k) &&((i&j)!=0) && (i&j) > andd )
            andd = (i&j);
        if ((i|j)<k && ((i|j) !=0) && (i|j) >orr )
            orr=(i|j);
        if ((i^j)<k && ((i^j) !=0) && (i^j) > xorr )
            xorr=(i^j);
     }
  }
  printf("%d\n", andd);
  printf("%d\n", orr);
  printf("%d\n", xorr);
}

int main() {
    int n, k;
    scanf("%d %d", &n, &k);
    calculate_the_maximum(n, k);
 
    return 0;
}

```
## ----------------------------------------------------------------------------------------------------
