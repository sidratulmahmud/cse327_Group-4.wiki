## Specify the Type of Class Variables/Member

Always specify the type of member when its value type is known. Should avoid using var when possible because var is the dynamic type and take more space and time to resolve. Variable name should be in lower case

###  Example:
int time =18;\
final Car car=Car();\
const double timeOut=2000.4;

### To be noted not to write :
const timeOut=2000.4;\
final car=Car();

## Naming convention

Classes, enums, typedefs, and extensions names should in Upper Case. Naming conventions make sure that the programmer knows how to name variables and classes so that they will be consistent and contain all the right information.

###  Example: 
class MyApp {    },\
extension BucketList<A> on List<A> {   },


## Library specification imports for files

While developing an application we have to create multiple files in our lib folder and import them into one another. The use of absolute and relative together can create confusion. So to avoid this we should use relative imports for files.

###  Example:

1.	To create a simple page we have to imports\
        import 'package:flutter/material.dart'; 

2.	To link one page to another page we have to import\
        import '../screen/signup.dart';

3.	For link with firebase we have to import\
        import 'package:firebase_auth/firebase_auth.dart';

To be noted not to do like: import 'package:appname/utilities/app_config.dart';

## Use ListView

ListView is the most commonly used scrolling widget. It displays its children one after another in the scroll direction. In the cross axis, the children are required to fill the ListView.
There are four options for constructing a ListView 

###  Example: 

ListView(\ 

padding: const EdgeInsets.all(8),\

  children: <Widget>[\
       Container(\
              height: 30,\
              color: Colors.blue,\
              child:  Center(\
              child: Text(‘Text1')),\
    ),
       Container(\
              height: 50,\
              color: Colors.red,\
              child: const Center(\
              child: Text(‘Text2')),\
    ),\
  ],\
)

## Linked  Page 

We can link one page to other pages in an application by using  onPressed( ) 

### Example: 

   children: [\
                 Container(\
                           child: RaisedButton(onPressed: () {\
                           setState() {  page.name }\
                  }),

## Image Import: 

when we are taking any image for the app from firebase it is determined as NetworkImage and when the image is being taken from the file of the pc then it is determined as AssetImage

### Example: 

•	Firebase:  image: NetworkImage ("e.userImage "),\
•	From File: image:  AssetImage("images/welcome_logo.png ") 


## Use operator and avoid using as instead 

Use of as operator can throw an exception if the cast is not possible. To avoid this exception, we can use is.

### Example:

• Use Like that : 
  if (item is Profile)
  item.name = 'App';

• Not to use: 
  (item == Profile).name = 'App';

## Use an external package

You can use thousands of package for fluter which is help to make your app attractive and for add new things you have to add package.  You can find the  many packages for flutter in https://pub.dev/ 

### Example:  
  
•	For firebase : cloud_firestore: ^0.14.0+2\
•	For bottom: bottom_navy_bar: ^5.5.0\
•	For image slide show : carousel_pro: ^1.0.0.

