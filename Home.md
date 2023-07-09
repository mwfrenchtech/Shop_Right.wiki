# Welcome to the **Shop Right** Android App Home wiki!

**# Project Description** 

When shopping, I always seem to forget something until I am on my way home. This app will allow the user to create a list of items to purchase, it will also allow the user to import ingredients from an online recipe and then as they find the ingredients, they will have the ability to identify the store and price for future reference. 

**# Problem Addressing **

Tired of using the pen an paper method to create your shopping list? What to drag your spouse into the digital age, kicking and screaming? Then this is the app for you. Shop Right will allow you to create custom shopping lists, import ingredients from your favorite online recipe and store the information for later use. When you have found the item that you want to buy, there is an option for you to list the store you found the item in, and you can even record the price to compare future purchases later. Platform I am building this app to be used on the Android mobile phone platform, using Android Studio, in Java with the Nexus 5X API build 25.2 Android 7.1.1 Google Play x86. Front/Back End Support Front End: Reserved for future use. BackEnd: SQLITE database • Table: Menu o MenuID- Auto_Number, PK o MenuItem- Text o MenuDesc- VarChar • Table:- List o ListID- Auto_Number. PK o ListDate- Date, Format(MM/DD/YYYY) • Table: Ingredient o IngredientID - Auto_Number, PK o Ingredient- VarChar o Store- VarGhar o Price- Currency o Sale- Yes/No • Table- Shop_List o ListID- FK, PK o IngredientID- FK, PK o Purchased- Yes/No

**# Functionality **

Once Users launch the app and it is loaded, the user will be at the Main Menu screen. This screen will consist of a title bar at the top, below that on the Left is an optional menu selector that allows the user to jump to another feature at any time. On the Right is the exit icon to allow the user to close the app. 

In the main body of the screen are 4 Menu Buttons: 
* New- This allows the user to create a custom shopping list by adding individual line items. 
* Import- This allows the user to select a UIRL and the app will scrape the ingredients to create a list from the recipe requested. 
* Shop- This pulls up the saved shopping list to allow the user to check-off the items they purchased. 
* Update- This allows the user to enter the Store, Price and indicate if the item was on sale. 

When the user selects the New Button, the system creates a new entry in the List Table and redirects the user to the New List screen. The user will enter the ingredient on the available Item Line. When that is done, they can click the ADD button to add another ingredient or the Save to complete the shopping list. When the user selects the Add button, the system will create a new record for the item entered. The user can add as many Items as they want. 

When they select the SAVE button the system adds the last item entered and creates the link for the Shop_List Table, one ListID and all the IngredientIDs entered and returns the user to the Main Menu screen. When the user selects the Import button, the system creates an entry in the List Table and then directs the user to the Import Screen 1. This screen allows the user to enter a URL that contains a Recipe they are interested in. The app will scrape the ingredient list from the website and enter each ingredient as a separate Line item. When this operation is complete the app redirects the user to Impoort Screen 2, where the user can then Add additional items as detailed in the Custom function or they can save the list. The app will complete the same functions as defined in the Custom list feature. All database entries will be updated in the same manner and the user will be redirected to the Main Menu screen. 

When the user is ready to shop, the system will pull the information contained in the Shop_List table and display the list of ingredients contained in the database. Next to each item will be a check box. When the user selects the check box the app will update the Shop_List table to indicate the item was purchased. When the user completes the shopping, they will select save and the system will save all the table updates and return the user to the Main Menu. 

When the user selects the Update button, the system will generate a list of all the items that the user indicated they purchased from the Shop_List. This list will have a check box next to the item. The user will select the item they want to update and select the Update button. When selected, the app will open the ingredient table form that will show the ingredient name, and allow the user to enter the Store where it was purchased, the Purchase Price and indicate if it the Item was on Sale. When the user selects the Save Button, the system will update the ingredient record and return the user to the Update screen. Where the User can update any other items. 

On all Screens there will be a Menu indicator that will allow the user to select any feature they want. When selected, the system will ask if they want to save the changes they have made, if the data has not been updated yet. If the User selects yes, the appropriate data table will be updated and saved before the system redirects the user to the new feature screen. If they select No, the changes will be abandoned, and the user will be routed to the new screen. 

On all screens with be an Exit button. When selected, the system will ask if they want to save the changes they have made, if the data has not been updated yet. If the User selects yes, the appropriate data table will be updated and saved before the system exits the application. If they select No, the changes will be abandoned, and the application will exit. 

**# Future Functionality **

In a future release(s) I will: • Comparison of Store / Pricing for similar items. • Locate online sales pricing and create a list option for the best priced store items. • Generate In-App reports to see which stores the user frequents most, or how much the user spends at each store in each month. The user will be able to create custom reports. • Carry over items that the user did not purchase on previous lists. • Create the opportunity to share the List with other people through SMS Messaging. This will allow someone to share the list with anyone that is looking to repeat the recipe.
