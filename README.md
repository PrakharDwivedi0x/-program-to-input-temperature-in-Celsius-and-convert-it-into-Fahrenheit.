# -program-to-input-temperature-in-Celsius-and-convert-it-into-Fahrenheit.

 #include <stdio.h>

int main()
{
  float celcius,farenheit;
  
  printf("enter celcius\n");
  scanf("%f", &celcius);
  

  farenheit=1.8*celcius+32;
  
  printf("farenheit %f\n", farenheit);

    
}
