# Summary
This project is an exploratory learning platform about food industry which gives the users an opportunity for interactive learning. Project is connected to USDA Food Composition Database, to recieve all food informations and nutrient informations related for each food. Users are able to see all information with a simple search. Also users are able to see nutrients information for the different amount user enters.

#Background
Glossary part consists of keywords that are used very much in ‘Requirements’ part and their explanations. This section is totally for giving prior knowledge about our project.

Requirements part is divided two main parts. The part of ‘Functional requirements’ covers behaviour of system and services the system provides. There are two subtopics in this part: User Requirements, System Requirements. The part of ‘Non-Functional requirements’ consists of information about system properties, constraints and process requirements. 

# Requirements
# 1. FUNCTIONAL REQUIREMENTS

 * **1.1. USER REQUIREMENTS**
  * 1.1.1. Search
    * 1.1.1.1. The users shall be able to search foods from the database.
    * 1.1.1.2. The users shall be able to select one of the search results to see more information.
  * 1.1.2. Actions
    * 1.1.2.1. The users shall be able to enter amount for selected food with the given unit to see nutrients data.
    * 1.1.2.2. The users shall be able to go back to search page.
 
 * **1.2. SYSTEM REQUIREMENTS**
  * 1.2.1. User Interface
    * 1.2.1.1. The system shall be able to list the search results.
    * 1.2.1.2. The system shall be able to show the nutrients information for the selected food.
    * 1.2.1.3. The system shall be able to get the quantity and the unit related, from the database for the selected food.
    * 1.2.1.4. The system shall be able to calculate nutrients information according to given amount by the user.

 
# 2. NONFUNCTIONAL REQUIREMENTS

 * 2.1. SECURITY
   * 2.1.1. The system shall be able to support HTTP protocols.
 * 2.2. PERFORMANCE
   * 2.2.1. The system shall respond to requests within 1 second.
   * 2.2.2. The system shall work 7 days 24 hours except the maintenance periods
 * 2.3. RELIABILITY
   * 2.3.1. The system shall recover its last state that it was at the moment of crash.
   * 2.3.2. The system shall handle excessive storage usage. 
 * 2.4. AVAILABILITY
   * 2.4.1.The users shall be able to enter the system from a smart phone, tablet or pc.
   * 2.4.2 The website should support most recent versions of Google Chrome, Mozilla Firefox, Opera, Internet Explorer, Safari browsers.
 * 2.5. USABILITY
   * 2.5.1 The system language shall be English.


# GLOSSARY:
 
* **System**: Software that can be used through web or mobile applications.
* **Website**: Web client part of the system.
* **User**: A user who uses the system without login.
* **Search**: The service which allows user to search foods or nutritions.
* **Food**: All commercial foods (meals, snacks etc.) available in the USDA database.
* **Nutrients**: All nutrients which are included in spesific food (energy, protein, calcium etc.)
* **Unit**: Measurement factor for calculating nutrients information (g., cup, tbsp etc.)
* **Quantity**: A number given for the unit for each food.
* **Amount**: A number given by the user to replace with quantity for recalculation.


