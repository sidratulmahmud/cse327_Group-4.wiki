# Software Requirements Specification

## Prepared by:

Mitul Shalehin (1812913642)\
Sidratul Mahmud (1812629042)\
Asma Khanam Sarmin (1811285042)\
Shahriar Hossain (1811938042)


North-South University\
Software Engineering (CSE - 327)

## Revision History

| Revision | Date | Author(s) | Description|
| ------------- | ------------- |------------- |------------- |
| 01 | 30.06.2021 | Asma Khanam Sarmin, Shahriar Hossain | |
| 02 | 02.06.2021 | Sidratul Mahmud| |
| 03 | 05.07.2021 | Mitul Shalehin| |
| 04 | 07.07.2021 | Asma Khanam Sarmin, Shahriar Hossain | |

# Chapter 1
### Introduction
We know Bangladesh is a developing country where Information, Communication, and Technology are playing their respective roles to make it more developed. And at present due to the Covid-19 pandemic, we can see that all the sectors are going for an online approach to fulfill the needs accordingly. Starting from education to cultural activities etc. are now taking place online. For this people have to purchase their necessary items from online stores. And as people have to work from home now the demand for electronic items such as phones, laptops, desktops, etc. has increased at a great pace. So, if these products can be purchased online and received at home, it will benefit everyone.
## 1.1 Purpose
Our project aims to create an E-commerce Android App that will be specialized in selling different electronic products (such as Computers, keyboards, mice, etc.) which can be bought online and delivered at home. It will be like a virtual store where customers can browse the catalogs, select the desired products and purchase them. The selected items will be added to a shopping cart. To purchase they will have to create an account and the items will be added to the cart and showed as an order.

## 1.2 Intended Audience
•	Software developers.\
•	Project Consultants.\
•	Team Manager.\
•	Marketing and sales team

## 1.3 Intended Use

**1.Software Developers:**
The developers will be able to easily understand this project by studying the SRS. They will also be able to understand which part they should focus more on, which part to improve, find if there is any scope to add new features or functions for any upgrade.

**2.	Project Testers:**
The project testers will be able to test the software by studying the SRS, as per requirements. This will make the testing more organized and help them easily understand where to look and what error or bug they should be looking for.

**3.	Team Manager:**
The team manager will organize the team in such a way so that the work is distributed properly and will also help to maintain balance among the working curve of the team.

 **4.	Marketing and Sales Team:**
The marketing and sales will use this SRS to get an idea about what they are going to promote and how to make it as promoting as possible. They will also highlight the features of this project so that users can understand them properly.

## 1.4 Product Scope:
In this project, we are going to build an Android App for a specific computer retailer store which will be useful to common individuals who need to purchase products such as laptops, desktops, computer accessories. As we begin from scratch, it will be a new application.  
Benefits of this Android App:
1.	Users can have a glimpse of various computing products.
2.	Users can find products of different categories and it will save their time.
3.	Users can search for a specific product in an instant.
4.	User can see product details such as a price, ratings, description.
5.	User can have profile options where one can edit their information.
6.	Users can purchase any desired product by adding them to a cart and then placing an order.
7.	User can contact the shop employee.
8.	User can give their review about a product and services
## Aim of our Android App:
•	Provide a platform for general people to purchase computing products from the comfort of home through the Internet.
### Goals:
•	Our goal is to ensure that people can buy every type of computing product for education or entertainment purpose.
•	We will try to provide online services so that people do not have to go outside during this pandemic situation
•	We will ensure to give the best product to our customers and there will be no scope for the inconvenience.



## 1.5 Risk Definition

1.	Users can face problems during order placement if the Internet connection is unstable.

2.	Because of resource and platform dependency, there can be budget issues.

3.	There is a scope for customer dissatisfaction if the design and developer team cannot maintain regular updates and any requirements are misinterpreted by them.





# Chapter 2

Overall Description:
We are going to build an E-commerce Android App for a specific computer retailer shop that will provide a various range of computing products such as laptops, computer accessories, desktop, gaming PC to purchase through online services.

## 2.1 User classes and Characteristics

This Android-based application helps every common individual to purchase any products without any difficulties. This application will be user-friendly so everyone in our country can use this app and obtain online services.
•	User will be general people in our country.

## 2.2 User Needs
In the present world, the demand for computing products always remains higher than anything. Because of advanced technology, we need these products in our regular life to execute our work. Especially, due to the COVID-19 pandemic, we can observe the online approach in every sector such as education, entertainment, business, communication, etc. At present, students need laptops to attend online classes and exams.  

## 2.3 Operating Environment:

The operating environment to build ‘Amader Shop’ project is listed below:
•	Operating System: Android
•	Database: Firebase
•	Platform: Dart Language, Flutter framework.

## 2.4 Constraints:
•	We have to develop the application using Dart language in the flutter framework.
•	We have to finish the project within 50 days.
## 2.5 Assumptions:

1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.


 
# Chapter 3

## Requirements
## 3.1 Functional Requirements
1. As a user, I want to see the trending and new products after login.\
Confirmation:\
•	At first, the user has to create an account by filling up a form with information such as Name, Email, password, phone number, address. Here, the 
        password must have 6 characters.\
•	Next sign up, user can log in in the app with his/her email and password\
•	After successful login, the user can see the trending and new products appear on the screen.\
•	If the user does not put the email and password correctly while login, he/she will remain on the same page and a message will appear about the 
        problem.

2. As a user, I want to see categorized options for products like a mouse, keyboard, monitor, etc. so that I will be able to browse through various products which will be sorted according to their category.\
Confirmation:\
•	After successful login in, users can find different Icons such as monitor, keyboards, mice, headphones, laptops which will refer to each type of individual product.\
•	By clicking on the keyboard icon, it will take the user to another page where he/ she can see all types of keyboards.

3. As a user, I want to search products by name.\
Confirmation:\
•	From the search button, the user will be able to search for the desired product at an
Instant by giving the first few letters of the product name as an input.

4. As a user, I want to see product details after clicking on a particular product.
Confirmation:\
•	After selecting the product, the user can see the product details which include price, rating, and description.\
•	In the description, the user can see more complete details such as color, warranty, etc.

5. As a user, I want to find a menu bar on the homepage.\
Confirmation:\
•	User can find a menu bar on the top left side of the homepage.\
•	At first, the user can see his/ her profile picture, name, and email at the top of the menu bar.\
•	Then, users can find different options such as profile, home, checkout, contact us, about us, and logout.

6. As a user, I want to have a profile option.\
Confirmation:\
•	User can view his / her information such as profile picture, name, email, gender, phone number, address by clicking on the profile option.\
•	User can edit his/her information provided while signing up by clicking on the ‘edit profile’ option if they wish to.
7. As a user, I want to have an option to contact the shop.\
•	User will find the contact us option in the menu bar.\
•	User can send messages about any query and problems to the shop through a form where they need to put their name, email, and message. Then he/she 
        need to submit the form.

8. As a user, I want a cart option where my wished product can be listed.\
•	At first, after selecting the desired product, the user can add the product to the cart as many quantities as he/she wants.\
•	After adding to the cart, the user can see the total amount, quantity, and order option by clicking on the payment option.\
•	Then, users can place an order if they want to. By clicking order, there will be a message for the confirmation of the order. 

9. As a user, I want to have a preview option so that I can give my review regarding any product or service.\
•	User will have an option to review the product if the product is bad or good and
        can give the review accordingly.
	
## 3.2 Non-Functional Requirements

## Performance Requirements:
• Our app will be able to be downloaded by an unlimited number of users, and also multiple users can interact at the same time.

• The response time will not be more than 1 sec to appear on the screen for any function. 
  Security Requirements: 
• As we are using firebase the database will be a lot secured. 

• Normal users can just read the details of the product but will have no access to modify or bring any changes.
  Safety Requirements: 
• System use must not cause any harm to human users.

• It will not be bloated with any virus or harmful stuff.

# Appendices

### Appendix A
### Glossary

**SRS**: A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.