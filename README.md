#include <stdio.h>
#include <stdlib.h>

int main() {
    printf("25331a05c7\n");
    int *m, *c;
    int n = 5;

    m = (int*)malloc(n * sizeof(int));
    printf("malloc values:\n");
    for(int i = 0; i < n; i++) {
        m[i] = i + 1;
        printf("%d ", m[i]);
    }

    c = (int*)calloc(n, sizeof(int));
    printf("\ncalloc values:\n");
    for(int i = 0; i < n; i++) {
        printf("%d ", c[i]); 
    }

    return 0;
}
