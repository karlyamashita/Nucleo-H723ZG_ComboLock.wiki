Welcome to the Nucleo-H723ZG_ComboLock wiki!

Do you need to create an electronic combination type of lock but have some limitations?
* Maybe the form factor of the device is too small to implement a 10 keypad? 
* Maybe your microcontroller has limited I/O's to implement a 4x3 matrix?

With this project I'll show you how to use 2 buttons for entering a combination value.
* One button is for entering the `digits` which can be almost any value. Each press of this button increases the value.
* The 2nd button acts as the `Enter` key. If no `digits` are entered, then pressing `Enter` interprets the value as `0`. 

For demonstration, I'm only lighting up 3 color LED's.
* Red = Lock state
* Green = Unlock state
* Amber = in Programming state.


***


The combination value can be customized from 1 `digit` to up to lets say `4,294,967,296` `digits`, lol.<br>
For this project demonstration, we'll use a 4 digit value. Each digit can have a value from 0-256 and does not have to be 0-9. 

So lets say we customize our combination to be 4 digits, which is a typical keypad input amount, we can customize our lock value as `15,0,2,1` as shown below.

For example;
* 1st digit = 15.
* 2nd digit = 0
* 3rd digit = 2
* 4th digit = 1 

> On a typical 10 keypad with 4 digit combination, you'll only get 10,000 different possible combinations. Or values 0000-9999<br>
Because I've customized slots to go up to 15, it is essentially 16 different values which includes `0`. That makes 65,536 (16<sup>4</sup>) different combination values. 



To enter the value `15,0,2,1` when the device is in the lock state, you would do the following...
* `1st digit` - Press `Digit` key 15 times. Then press the `Enter` key. 
* `2nd digit` - Press the `Enter` key which will accept the `digit` as `0`.
* `3rd digit` - Press `Digit` key 2 times. Then press the `Enter` key.
* `4th digit` - Press `Digit` key 1 time. Then press the `Enter` key. 

At this point the FW will check to see if the entered value matches the `Unlock` value.
  > This project only stores the `Unlock` value in RAM. It is up to the user to write their own driver to save the `Unlock` value in flash memory so it stays persistent.


***

### Hardware 
* NUCLEO-H723ZG
  * This board has 3 LED's while smaller NUCLEO 32/64 boards only have 1 LED. That is why I'm using this board for quick development and evaluation.  
* Normally open Contact switches. 
  * I'm using a 5 button keypad with 5 independent I/O's with a common signal. I'm only using 2 of the 5 buttons.
  * I'm using internal pull-ups on the EXTI pins.
### Drivers
* I'm using the `TimerCallback` driver to help debounce the buttons and to count the number of button presses.
  * See the [YouTube](https://www.youtube.com/watch?v=o0qhmXR5LD0) video for other cool tricks with this `TimerCallback` driver.
### Software
* STM32CubeIDE v1.19.0 

<br>

***

