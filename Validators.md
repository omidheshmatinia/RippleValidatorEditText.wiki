This Library contains 7 ready validator. It also let you to write you custom validator. 

**EMPTY** , **EMAIL** , **EQUAL** , **BEGIN** , **END** , **MIN_LENGTH** , **PHONE**

All validators should be written in code. For using these validators, you should use this method.

`RVEValidatorFactory.getValidator(VALIDATOR_TYPE,ERROR_TEXT,SPECIAL_OBJECT)`
***
### EMPTY
It prevent your input box to be empty.

`RVEValidatorFactory.getValidator(RVEValidatorType.EMPTY,"Name can't be empty",null)`

### EMAIL
It uses regular expression to verify the entered email is correct.

`RVEValidatorFactory.getValidator(RVEValidatorType.EMAIL,"Email is not correct",null)`

### EQUAL
It check whether the entered text is equal to something.

`RVEValidatorFactory.getValidator(RVEValidatorType.EQUAL,"Name should Be Angelina","Angelina")`

### BEGIN
It check whether the beginning of entered text is the same as something you want

`RVEValidatorFactory.getValidator(RVEValidatorType.BEGIN,"Name should Begin with A","A")`

### END
It check whether the end of entered text is the same as something you want
  
`RVEValidatorFactory.getValidator(RVEValidatorType.END,"Email Should End with com","com")`

### MIN_LENGTH
It prevent the text to be less than your desired number of words

`RVEValidatorFactory.getValidator(RVEValidatorType.MIN_LENGTH,"Minimum length is 5 words",5)`

### PHONE
It check whether the entered text is a valid phone number

`RVEValidatorFactory.getValidator(RVEValidatorType.PHONE,"Phone number is wrong",null)`

***
# Custom validation
You can also write your custom validation in code :

```xml
new RVEValidator() {   
   @Override public boolean isValid(@NonNull CharSequence text) { 
      // DO YOUR LOGIC HERE
   }     
}
```