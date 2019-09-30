Log_Debug() is **fprintf(stderr**, ... )


```c
/* Georgi Angelov 2019 */
#include <Arduino.h>

void STD_TO_UART(int fd, void *file) {
  if (fd > -1) {
    int *p = (int *)((char *)file + 60); // offset to FILE->fd
    //Serial.printf("[STD] OLD FD: %d\n", *p);
    *p = fd;
    //Serial.printf("[STD] NEW FD: %d\n", fd);
  }
}

void setup() {
  Serial.begin(115200);
  Serial.println("Azure Explore");

  /* UART FD */
  int fd = Serial.FD();
  Serial.printf("UART = %d\n", fd);

  /* REDIRECT TO UART FD */
  //STD_TO_UART(fd, stdin); // 0
  STD_TO_UART(fd, stdout);  // 1 for printf
  STD_TO_UART(fd, stderr);  // 2 for Log_Debug()

  /* TEST */
  printf("[TEST] printf() %d\n", 42); 
  fprintf(stdout, "[TEST] fprinf()\n");
  puts("[TEST] puts");
  Log_Debug("[TEST] Log_Debug() %f", 22.0 / 7);
}

```
NEW:
simple use [Serial.redirect( stderr )](https://github.com/Wiz-IO/framework-azure/blob/0da2c3caccc7a411d3f00a06d921730410eda059/arduino/core/HardwareSerial.h#L52)

HINT: by default stdio is buffered ...
```c
// unbuffer
setvbuf(stderr, NULL, _IONBF, 0);  
setvbuf(stdout, NULL, _IONBF, 0);  
  
printf("test"); // work without \n  
```