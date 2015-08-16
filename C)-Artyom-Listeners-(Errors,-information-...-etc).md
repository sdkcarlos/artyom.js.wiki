### Artyom uses listeners in order to give you a better Debug

# artyom.when()

This method provides the user of information about errors , info messages that gives artyom in its runtime:


## Checking for artyom errors : 

```javascript

// Artyom Error Listener
artyom.when("error",function(error){
     //error is a object that have the following structure
     //{
     //  code: "artyom_unsupported",
     //  message: "Artyom is not supported in this browser. Please consider in update for a WebKit browser like Google Chrome"
     //}
     alert(error.message);
});


// When artyom listen to you
artyom.when("Recognition",function(data){
     //error is a object that have the following structure
     //{
     //  code: "artyom_listen",
     //  message: "Artyom is listening to you."
     //}
     alert(data.message);
});

// When artyom do not listen to you
artyom.when("FinishRecognition",function(data){
     //error is a object that have the following structure
     //{
     //  code: "artyom_dont_listen",
     //  message: "Artyom stop listening"
     //}
     alert(data.message);
});

// Other info messages
artyom.when("info",function(data){
     //infois a object that have the following structure
     //{
     //  code: "artyom_is_running_already",
     //  message: "Artyom is already running in other window, only 1 instance of artyom is available in the browser at time"
     //}
     alert(data.message);
});

```