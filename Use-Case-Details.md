##  **Title: Create an Account**
### **Actor: User**
### **Scenario:** 
1. User has to input E-mail, Password, Name, Gender, Phone Number, and Address.
2. Check Email Addresses if valid or not.
3. The password should contain more than 6 characters.
4. Store a new data in firebase. 

### **Exception:**
1.	Email Address is not valid.
2.	Please fill-up the form. 
3.	Internet connection error. 
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:** 
1.	**Successful:** Account has been created successfully.
2.	**Unsuccessful:** Internet connection error / User has not filled up all the information.
3.	**Exception:** Stay on the same page 


## **Title: User Login to Application** 
### **Actor: User**
### **Scenario:**
1.	Must input Email and Password
2.	Check Email and Password with database if valid or not 
### **Exception:**
1.	Internet connection error.
2.	Have not created any account
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:** 
1.	**Successful:**  Login to the application 
2.	**Unsuccessful:** Stay the same page with showing user id and password incorrect/ please fill-up the form 
3.	**Exception:** Internet error and will stay on the same page.


## **Title: User can edit profile**
### **Actor: User**
### **Scenario:** 
1.	User can view their profile information.
2.	User can set their profile picture by choosing from device or taking a photo 
3.	User can edit their Name, Addresses, Phone number, Gender, Profile photo
4.	User cannot edit their Email ID
### **Exception:**
1.	Stay on a blank page.
2.	Internet connection error.
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:** 
1.	**Successful:** Profile Edit successfully
2.	**Unsuccessful:** Please fill up your information 
3.	**Exception:** Internet  connection error/ Stay in blank page


## **Title: User can Search for products**
### **Actor: User**
### **Scenario:**
1.	User can search an item with its name and it doesn’t matter if it’s capital letter or small letter 
2.	If the desired item is not available, then it will show “no item found”
### **Exception:**
1.	Internet connection error.
2.	Stay on a blank page.
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:** 
1.	**Successful:** Items will show on the page
2.	**Unsuccessful:** Items are not found
3.	**Exception:** Internet error / blank page / stay in same page 


# **Title: User can see Items Information**  
### **Actor: User**
### **Scenario:**
1.	User can see all categories of items
2.	User can see details of the items.
3.	User can see top sell and treading items on home page 
### **Exception:**
1.	Stay on a blank page.
2.	Internet connection error.
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:**
1.	**Successful:** If items are available user can see
2.	**Unsuccessful:** If items are not available user can see a blank page
3.	**Exception:** Internet error / stay in blank page.


# **Title: User can add items on add to cart**
### **Actor: User**
### **Scenario:**
1.	User can add items to the cart
2.	User can edit their add cart
3.	User can delete the old items and add new items to the cart 
4.	Users can increase their items quantity  
### **Exception:**
1.	Show a blank page
2.	Internet connection error 
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:** 
1.	**Successful:**  Add cart will be shown on page
2.	**Unsuccessful:** No products found on the cart
3.	**Exception:** Internet connection error / Show a blank page


## **Title: User can Purchase items** 
### **Actor: User**
### **Scenario:** 
1.	User has to click payment button.
2.	Automatically all their information will be added on payment option 
3.	User has to pay cash on delivery.
### **Exception:**
1.	Show blank page.
2.	Internet connection error.
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:** 
1.	**Successful:**  Payment successfully 
2.	**Unsuccessful:** No items found, add items 
3.	**Exception:** Internet connection error / show blank page 


## **Title: User can Contact with Us** 
### **Actor: User**
### **Scenario:** 
1.	User can send their important message 
2.	Users can chat with us.
### **Exception:**
1.	Stay on a blank page.
2.	Internet connection error.
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:** 
1.	**Successful:**  Message has been sent to our admin
2.	**Unsuccessful:** Message is not sent please try again 
3.	**Exception:** Internet connection error.


## **Title: User can Logout** 
### **Actor: User**
### **Scenario:**
1.	User can logout from the application
2.	Next time will have to login again 
### **Exception:**
1.	Stay in blank page.
2.	Internet connection error.
### **Pre-conditions:**
1.	User can read and write English.
2.	User will have an Android phone.
3.	User is familiar with different apps and knows their functions.
4.	User has an Internet connection.
### **Post Conditions:**
1.	**Successful:**  Logout successfully done 
2.	**Unsuccessful:** Logout error please check internet connection
3.	**Exception:** Internet connection error.
