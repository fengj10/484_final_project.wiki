# Project report: Synthesizer Based on Ardunio Uno 
## Introduction:
In this project, I have constructed a synthesizer using the Arduino Uno board, along with buttons, a buzzer, and an LED light. The synthesizer possesses the capability to play two pre-programmed rhythms and incorporates a function that enables it to produce a specific note upon pressing a button.
## Functionalities
The synthesizer has been designed with two primary functions: playing pre-programmed melodies and enabling a keyboard mode for playing individual notes. However, due to the limited number of pins on the Arduino Uno board, the buttons used for selecting melodies and activating the keyboard mode are shared. To avoid any confusion, an LED light has been integrated as an indicator. When the LED light is lit, it signifies that the keyboard mode is active, allowing users to freely press the keys to produce different notes. To exit the keyboard mode, a reset button has been incorporated. By pressing the reset button, the LED light will turn off, returning the synthesizer to the melody selection mode. Additionally, an LCD display has been included to provide a clear visual representation of the chosen mode.

## Instructions for use
There are a total of six buttons available for users. The leftmost button serves as the exit button for the keyboard mode. On the right side, there are five buttons. The first two buttons are used for selecting rhythm1 and rhythm2 in non-keyboard mode. The third button is the selection button to enter the keyboard mode. When you press the select button in non-keyboard mode, the LCD will display the currently selected mode. To prevent accidental touches, simply pressing the select button is not sufficient. The user also needs to press the fourth button, the OK button, in order to confirm the melody selection or enter the keyboard mode.
![image](https://github.com/fengj10/484_final_project/assets/120220095/486927f2-4906-4c97-9496-07c21e095a22)
In keyboard mode, the LCD will remain in that mode, while the LED light will be illuminated. The five keys on the right side represent the C, E, F, G, and B scales respectively. To exit the keyboard mode, simply click the exit button on the left. As a result, the LED light will turn off, and the LCD display will return to its default state.



## Components Required:
* Arduino Uno board
* Buttons
* Wires and Resistors
* Buzzer
* LED light
* LCD screen
## Circuit
The Circuit diagram for this project is shown below:
![image](https://github.com/fengj10/484_final_project/assets/120220095/4de77a1f-8eb2-4539-b3ab-ef4c378a5426)

## Picture of the prototype
![IMG_0857](https://github.com/fengj10/484_final_project/assets/120220095/9ad04986-6e28-415b-a7ec-aba4221c4581)

## Demo video:
A demo video of the synthesizer which shown all the function of it:
https://youtu.be/LXPgxdbaGKE

## Limitations and Future Improvements:
The synthesizer exhibits several limitations and potential areas for future improvements. The current version of the synthesizer is limited in terms of the available melodies, as it only supports two pre-programmed rhythms. The button sharing mechanism, necessitated by the limited number of pins on the Arduino Uno board, can be confusing for users, as they need to remember specific button for different functions.Furthermore, the sound quality produced by the buzzer may not be optimal. Another potential future improvement is the addition of recording functionality to enable users to save their compositions.
## Conclusion
In conclusion, the Arduino-based synthesizer project successfully achieved its objectives of playing melodies and enabling a keyboard mode. Future improvements should focus on expanding the melody selection, addressing button sharing, improving sound quality, and adding recording functionality.
