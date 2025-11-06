#include <stdio.h>
int main(){
int current_weight,MAX_WEIGHT_CAPACITY=500;
printf("Enter the current total weight in the lift (in kg): ");
scanf("%d", &current_weight);
if(current_weight>MAX_WEIGHT_CAPACITY) {
 printf("Lift Overloaded! Please reduce the weight.\n");
 printf("Current weight: %d kg, Maximum capacity: %d kg.\n", current_weight, MAX_WEIGHT_CAPACITY);
    } else {
     printf("Lift is within safe weight limits.\n");
  printf("Current weight: %d kg, Maximum capacity: %d kg.\n", current_weight, MAX_WEIGHT_CAPACITY);
    }
return 0;
}
