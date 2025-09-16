# Exercise-L3
Getting Started with ESP32 + Arduino IDE + FreeRTOS

8) What to submit
 GITHUB link:
·       A short lab note README, with a Serial Monitor screenshot and a brief description of each task.

·       Your answers to the Experiments (concise but precise).

·       Your .ino sketch file (final version). 

<img width="1920" height="1014" alt="{65AEF109-F5B1-45B1-B893-FED154CAB203}" src="https://github.com/user-attachments/assets/4f5ac8a3-d3c1-4542-a8ea-7430880e7c85" />

## 1.       Priority swap: Make TaskSerial priority 1 and TaskCompute priority 2. What changes do you observe in serial output regularity (jitter)?

We are not able to see a diference in the output.

## 2.       Heavier CPU load: Increase the inner loop in TaskCompute from 50000 to 200000. Does the LED still blink at the same rhythm? Why?

They seem to be blinking a little bit slower.

## 3.       Period vs. execution time: In TaskLED, change period to 200 ms while keeping ON time 150 ms. What is the duty cycle? What happens if ON time approaches the period?


