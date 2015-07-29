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
```