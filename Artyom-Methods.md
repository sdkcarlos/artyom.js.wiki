### Those are all the available methods for Artyom actually

# artyom.initialize()

This function allows the user start artyom with custom properties.

These are the properties that can be changed with this function :

* **listen** : (boolean) if listen is true , when artyom.initialize is called , the recognition will start, otherwise only the other properties will be saved.
* **speed** : (float) moderates the speed with which speech Artyom [minValue = 0.1 - maxValue = 1]
* **debug** : (boolean) choose between showing and not showing the text that Artyom recognized.
* **volume** : (float) adjust the volume of the artyom voice [minValue = 0.1 - maxValue = 1]
* **lang** : (string) This property set the language of artyom [fullSupported : es-CO, es-ES,de-DE,en-GB]
if your language is not supported , then you can only use voice recognition but not SpeechSynthesis. Use this list to find out the code of your language : [Other Languages for speechRecognition](http://stackoverflow.com/questions/14257598/what-are-language-codes-for-voice-recognition-languages-in-chromes-implementati/14302134#14302134)


