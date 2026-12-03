#include <stdio.h>
#define PI 3.14159

int main() {
    int choice;
    double length, width, radius, base, height;

    printf("Area Calculator\n");
    printf("1. Rectangle\n2. Circle\n3. Triangle\n");
    printf("Enter your choice (1-3): ");
    scanf("%d", &choice);

    switch (choice) {
        case 1:
            printf("Enter length and width: ");
            scanf("%lf %lf", &length, &width);
            printf("Area of rectangle = %.2lf\n", length * width);
            break;
        case 2:
            printf("Enter radius: ");
            scanf("%lf", &radius);
            printf("Area of circle = %.2lf\n", PI * radius * radius);
            break;
        case 3:
            printf("Enter base and height: ");
            scanf("%lf %lf", &base, &height);
            printf("Area of triangle = %.2lf\n", 0.5 * base * height);
            break;
        default:
            printf("Invalid choice.\n");
    }
    return 0;
}
