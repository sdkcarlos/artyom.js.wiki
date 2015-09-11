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

# artyom.say()

This method uses speechSynthesis if is available. You can call it whenever you want but remember initialize it before with **artyom.initialize**  method.

Currently there is a problem with the original speechSynthesis API, what is that problem ? When you use the normal methods : 

```javascript
var msg = new SpeechSynthesisUtterance();
msg.volume = 1;
msg.rate = 1;
msg.text = 'Extensive reading (or free reading, book flood, reading for pleasure), is a way of language learning, including foreign language learning, through large amounts of reading. As well as facilitating acquisition and learning of vocabulary, it is believed to increase motivation through positive affective benefits. Proponents such as Krashen (1989) claim that reading alone will increase encounters with unknown words, bringing learning opportunities by inferencing. The learner"s encounters with unknown words in specific contexts will allow the learner to infer and thus learn those words" meanings. While the mechanism is commonly accepted as true, its importance in language learning is disputed';
msg.lang = 'en-US';

speechSynthesis.speak(msg);
```

You can run the above example in the console of this windows. You will note that it simply **STOPS TALKING AFTER X NUMBER OF CHARACTERS**, then
you need execute : 
```javascript
speechSynthesis.cancel();
```
To fix the SpeechSynthesisUtterance, otherwise when execute again that , nothing will happen till the browser restart.

Well, Artyom solves that problem and keeps improving this method to offer you a good alternative to speechSynthesis normal methods.

Use **artyom.say("Here your text")** instead :

```javascript
//Initialize the artyom language
artyom.initialize({
   lang:"en-GB"
});
//and then talk !
artyom.say('Extensive reading (or free reading, book flood, reading for pleasure), is a way of language learning, including foreign language learning, through large amounts of reading. As well as facilitating acquisition and learning of vocabulary, it is believed to increase motivation through positive affective benefits. Proponents such as Krashen (1989) claim that reading alone will increase encounters with unknown words, bringing learning opportunities by inferencing. The learner"s encounters with unknown words in specific contexts will allow the learner to infer and thus learn those words" meanings. While the mechanism is commonly accepted as true, its importance in language learning is disputed');
```

Super ! artyom.say() have a callback when the text has been read. For example : 

```javascript
//Initialize the artyom language
artyom.initialize({
   lang:"en-GB"
});

artyom.say("I'm hungry",function(){
   alert("Artyom finished the text reading.");
});
```
# artyom.getAvailableCommands()

This function will return an array with all the available commands till the moment is executed.

It will return an object like : 

```javascript

  {
     description : "When you say hello, artyom will say whatsup !!!",
     indexes:["Hello"],
     smart:false // False or True according to the command
  }

```

# artyom.doInstruction()

You need to test a voice command but no microphone is available ? Use .doInstruction !

this function will simulate exactly a voice command recognized usually by microphone. Instead give the instruction
as first parameter and let it run !

 

```javascript

// Simulating a hello voice command !
// This function returns a boolean <- True if the command is founded otherwise a false will be thrown
   if(!artyom.doInstruction("Hello")){  // If the command exist it will be executed normally
       // do something if the  command doesn' exists !
   }

```

# artyom.sayRandom()

Imagine a command like "hey how are you today?".

We dont want to listen "I'm ok thanks for asking" everytime that we ask something to artyom ! So use the artyom.sayRandom function to choose a sentence within an array which artyom will talk automatically

```javascript
   artyom.sayRandom([
       "I will say this",
       "But sometimes this",
       "And this too ... Only one at time !"
   ]);
```
# artyom.shutUp()

Hey ! Tired of the long Artyom speeches ? Simply order to stop with this method ! For example : 

```javascript
 // a really long and boring text that artyom will say :(
artyom.say('Extensive reading (or free reading, book flood, reading for pleasure), is a way of language learning, including foreign language learning, through large amounts of reading. As well as facilitating acquisition and learning of vocabulary, it is believed to increase motivation through positive affective benefits. Proponents such as Krashen (1989) claim that reading alone will increase encounters with unknown words, bringing learning opportunities by inferencing. The learner"s encounters with unknown words in specific contexts will allow the learner to infer and thus learn those words" meanings. While the mechanism is commonly accepted as true, its importance in language learning is disputed');

// JUST SHUT UP IMMEDIATELY!!!!!

artyom.shutUp();
// OK :(
```

# artyom.speechSupported()
@returns boolean

Check if artyom can talk in this browser.

Returns true if is supported and false if is not supported.

```javascript
window.onload = function(){
   if(artyom.speechSupported()){
      alert("Yes, I can talk");
   }else{
      alert("I have bad news about my voice ...");
   } 
}
```


# artyom.recognizingSupported()
@returns boolean

Check if artyom can listen to you in this browser.

Returns true if is supported and false if is not supported.

```javascript
window.onload = function(){
   if(artyom.recognizingSupported()){
      alert("Yes, I can understand you");
   }else{
      alert("I'm not so smart, sorry.");
   } 
}
```

# artyom.detectErrors()

If you started artyom ... and nothing but absolutely nothing happens although you have all the artyom listeners
:( this function will try to say you the problem :+1: 

```javascript
//If artyom didn't find anything will return null.
// otherwise will give the browser problem message.
artyom.detectErrors(function(problem){
     console.log(problem);
});
```

# artyom.getVoices()

The original getVoices method is asynchronous.
The solution that artyom offers to this "problem" is simple and you don't have to do anything.

At the start of artyom.js file if speech is supported, the voices will be loaded. That will give some time till they're ready.

That's the reason of the recommendation : "Include artyom.js file in the <header></header>"
Then an synchronous method will be available :+1:  **artyom.getVoices();**


```javascript
    var voices = artyom.getVoices(); // Synchronous method !
           
    for(var i = 0;i < voices.length;i++){
         var voice = voices[i];
         console.log(voice); // This object contains information about the vendor voice.
    }
```

# artyom.is.active() # DEPRECATED

If you started artyom two times before, you will notice that all stop working fine ! and you need to restart your browser due to errors.

Artyom give a solution to this problem, detecting when artyom is already running or not
[Check for the artyom.when("info") in the other article, give your user a message when artyom detects automatically that it's already running]

You can use this method which returns a boolean.

@true if artyom is already running in the browser
@false if artyom is not running in the browser

```javascript
 if(artyom.is.active()){
 console.log("Artyom is running in other tab ! Artyom prevent google  chrome crash automatically");
 }else{
 console.log("Artyom is not running, if you initialized before artyom will start without problem !!");
 }

 //Plus use the listener when artyom is running already !
   artyom.when("info",function(info){
   if(info.code == "artyom_is_running_already"){
      alert("Voice recognition will be available in the active window, here not !");//Say the user that here doesn't start because artyom is running in other tab !
   }
  });

```
# These articles still in edition and constantly update.