### Those are all the available methods for Artyom actually

# artyom.initialize()

This function allows the user start artyom with custom properties.
The first parameters must be an object.

These are the properties that can be changed with this function :

* **listen** : (boolean) if listen is true , when artyom.initialize is called , the recognition will start, otherwise only the other properties will be saved.
* **speed** : (float) moderates the speed with which speech Artyom [minValue = 0.1 - maxValue = 1 - default = 1]
* **debug** : (boolean) choose between showing and not showing the text that Artyom recognized.
* **volume** : (float) adjust the volume of the artyom voice [minValue = 0.1 - maxValue = 1 default = 1]
* **lang** : (string) This property set the language of artyom [fullSupported : es-CO, es-ES,de-DE,en-GB]
if your language is not supported , then you can only use voice recognition but not SpeechSynthesis. Use this list to find out the code of your language : [Other Languages for speechRecognition](http://stackoverflow.com/questions/14257598/what-are-language-codes-for-voice-recognition-languages-in-chromes-implementati/14302134#14302134)
* **mode** {### JUST TO TEST}: (string) If mode is set to "quick" , artyom will process every word that you say, this provides a quickest recognition, however this mode is not recommended when you use smart commands o long normal commands, but ... why? for example if we have the following commands in the following order

   1. ["don't add reminder"]
   2. ["add reminder"]

If you say to artyom "add reminder" in quick mode; Artyom will execute the 1. instruction because he find add reminder in that command although there's other exactly command with "add reminder".
This mode can be used if you use very simple and different commands.

### Example of artyom.initialize()

```javascript
artyom.initialize({
    lang:"es-CO", // spanish
    debug:true, //debug active
    listen:true //pay attention inmediately
});
```

# artyom.fatality()

This method stops the Artyom recognition.
Call it when Artyom is listening and you don't want it anymore, this causes a change in "continuos" property of artyom too, So remember activate it again when you use this method.

```javascript
//If artyom is listening, then stop it.
artyom.fatality();
```
