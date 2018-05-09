Tolani Basorun
ICEN 150 – Intro to Engineering Analysis
Dr. Cortesi
May 8, 2018
Final Project
       My program for the final project of the Simon says game is simple and easy to understand. My first design in Tinkercad was complicated, however, my new design is a simpler version of my original design. The only difference here is that the three 330-ohm resistors used to bridge ground to the leds directly from the rail instead of having separate wires bridging them; this makes the breadboard easier to comprehend. I also bridged the other three 10k-ohm resistors directly from ground and the 5 Volts directly from its rail. For more simplicity, I made sure that I routed all wires on the outer side of the breadboard. Both old and new design are shown below.

https://www.dropbox.com/s/8snbqs3t16t1kj6/1.png?dl=0

https://www.dropbox.com/s/1msrorhi1nefthr/2.png?dl=0
  
        To begin the game the user must first press button 2 and button 3. The program then generates a random number ranging from 1 to 3 into an array which has the size of 9. A for loop makes sure that the random array will generate a new number every round and a second for loop in the setup makes sure that every time the user passes a level, the amount of random number(s) produced every round gets implemented by one. Inside of my function “input()”, while a button is pressed, the program will insert a value into the user inputted array. These values will correspond with the values of the leds. (the value for ledPin1 & buttonPin1 will be 1 and so on) When the value for the user inputted array and the value of the random array are equal, the led will light up and play the specific tone for that led. Every time a new level is started, all leds will flash twice and the amount of random numbers generated will increase. 
	When the user selects the wrong button, the program will play the falling tone located in the function “fail()”. Then the user will have to reset the game on the Arduino. If the user gets to the tenth level of the game, the program will play the winning tone located in the function “win()” infinity in a for loop until the user manually resets the game to start over. 
        To create my schematic design, I basically copied the breadboard design from Tinkercad and recreated it into the Fritzing program. Then I navigated to the schematic tab and clicked the auto-route option. This option simply wires all parts automatically. But given how scattered my parts were, the option was only able to route 8 out of 14. Because of this I had to organize my schematic design in a way so that the computer will be able to route it easier. However, the computer doesn’t always route the parts in the neatest way, so I had to make a few modifications to the design. Both designs, old version and modified version along with a parts list, are displayed below.
OLD
https://www.dropbox.com/s/y4ek61nqqhajrb2/3.png?dl=0

MODIFIED
https://www.dropbox.com/s/vtjgq7wj44jf0t1/4.png?dl=0
 
Below I also have a PCB view of the same design as well as the front and back of the fabricated version.
PCB
https://www.dropbox.com/s/x5vjfwu9ihsg7y7/5.png?dl=0

https://www.dropbox.com/s/chowoh4bypl4nrp/6.png?dl=0
https://www.dropbox.com/s/zl1wv8uq84eurt2/7.png?dl=0
   

	This assignment served to be very beneficial to me in terms of circuit building. I received very valuable experience, given that this was my first time using a program such as fritzing. I learned how to edit a breadboard in the schematic view as well as in the PCB view which was first for me; this assignment played a huge role in my understanding of creating circuits and will greatly help me in the long run.

