This Library contains 7 ready validator. It also let you to write you custom validator. 

**EMPTY** , **EMAIL** , **EQUAL** , **BEGIN** , **END** , **MIN_LENGTH** , **PHONE**

All validators should be written in code. For using these validators, you should use this method.

`RVEValidatorFactory.getValidator(TYPE,ERROR_TEXT,SPECIAL_OBJECT)`

#### EMPTY
    It prevent your input box to be empty.

#### EMAIL
    It uses regular expression to verify the entered email is correct.

#### EQUAL
  It check whether the entered text is equal to something.

`RVEValidatorFactory.getValidator(RVEValidatorType.EQUAL,"Name should Be Angelina","Angelina")`


#### BEGIN
    It check whether the beginning of entered text is the same as something you want

#### END
    It check whether the end of entered text is the same as something you want
  
#### MIN_LENGTH
    It prevent the text to be less than your desired number of words

#### PHONE
    It check whether the entered text is a valid phone number


