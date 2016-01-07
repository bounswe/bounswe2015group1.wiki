## TEST ID: #1 ##

**Test Priority:** 9/10

**Test Title:** Verify that user can comment

**Description:** Test that user can can comment on a recipe

**Module Name:** Comment Module

**Test Designed by:** [Çağla Balçık](CaglaBalcik)

**Test Designed date:** 21.05.2015

**Test Executed by:** Muratcan Karacabey, Erdem Toraman, Mert Oğuz, Atakan Arıkan, Buğra Çil

**Test Execution date:**  7/1/2016

**Requirements Tested:** 1.1.6.3

**Preconditions:**
  * To be a registered user of the system. 
  * To have an added recipe of the "Karnıyarık"

| Step | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|:-----|:-----------|:----------|:----------------|:--------------|:-------|:------|
| 1 | Go to main page  | MainPageURL | See homepage for the user and a menu at the top | See homepage for the user and a menu at the top | Done | -- |
| 2 | Click on Recipe  | RecipePageURL =  Recipe URL  | See the recipe  | Recipe is shown | Done | -- |
| 3 |Click on Add Comment  | Comment = Rezil bir tarif | Comment is added | Comment is shown | Done | -- |


**Postconditions:**
  * Comment is successfully added.


---


## Test ID: #2 ##

**Test Priority:** 8/10

**Test Title:** Verify that user can deactivate his/her account

**Description:** Test that user can deactivate his/her account

**Module Name:** User account settings

**Test Designed by:** [Onur Musaoglu](OnurMusaoglu)

**Test Designed date:** 03.29.2015

**Test Executed by:** N/A

**Test Execution date:** N/A

**Requirements Tested:** 1.1.1


**Preconditions:**
  * To be logged in.

| Step | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|:-----|:-----------|:----------|:----------------|:--------------|:-------|:------|
| 1 | Go to main page  | MainPageURL | See homepage for the user and a menu at the top | N/A | N/A |    |
| 2 | Click on Settings  | SettingsPageURL | | See the settings page | N/A | N/A |    |
| 3 |Click on Deactivate my account button  | Pop-up appears | See a verification message | N/A | N/A |    |
| 4 | Click 'I am sure button' | status = deactivated | User redirected to Home Page | N/A | N/A |    |

**Postconditions:**
  * Account should be deactivated.
  * User cannot logged in.


---


## Test ID: #3 ##

**Test Priority:** 8/10

**Test Title:** Verify that user can follow other users

**Description:** Test that user can follow other users

**Module Name:** Following

**Test Designed by:** [Onur Güler](OnurGuler)

**Test Designed date:** 29.03.2015

**Test Executed by:** N/A

**Test Execution date:** N/A

**Requirements Tested:** 1.1.6.1


**Preconditions:**
  * To be a registered user.
  * There should be another user to follow in the system

| Step | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|:-----|:-----------|:----------|:----------------|:--------------|:-------|:------|
| 1 | Go to main page  | MainPageURL | See homepage for the user and a menu at the top | -- | -- | -- |
| 2 | Write a name to search bar and search  | text = "Onur Güler" | Search results are seen in another page | -- | -- | -- |
| 3 | Click the "follow" button on one of the results  |  | "Follow" button changes to "Following" | -- | -- | -- |
| 4 | Go to main page again | MainPageURL | Activities of followed user can be seen in Activity Feed | -- | -- | -- |

**Postconditions:**
  * Followed user receive a notification that they are followed
  * System updates database about the following


---


## Test ID: #4 ##

**Test Priority:** 9/10

**Test Title:** Profile Management

**Description:** Test that user can change his/her profile.

**Module Name:** User account settings

**Test Designed by:** [Mert Tiftikci](MertTiftikci)

**Test Designed date:** 29.03.2015

**Test Executed by:** N/A

**Test Execution date:** N/A

**Requirements Tested:** 1.1.2


**Preconditions:**
  * To be a registered user.

| Step | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|:-----|:-----------|:----------|:----------------|:--------------|:-------|:------|
| 1 | Go to main page  | MainPageURL | See homepage for the user and a menu at the top | -- | -- | -- |
| 2 | Click on My Profile  | ProfilePageURL | See the profile page which shows menus, meals etc. | -- | -- | -- |
| 3 | Click on edit button  | ProfilePageURL | See a page with editable informations, and add/remove/change at will | -- | -- | -- |
| 4 | Click on save button | ProfilePageURL | See the edited profile page | -- | -- | -- |

**Postconditions:**
  * System updates database related to User.


---


## Test ID: #5 ##

**Test Priority:** 9/10

**Test Title:** Test of Basic Search functionality

**Description:** Test that any user (registered or guest) can search for things using basic search

**Module Name:** Basic Search

**Test Designed by:** [Pınar Sığın](PinarSigin)

**Test Designed date:** 03.29.2015

**Test Executed by:** --

**Test Execution date:** --

**Requirements Tested:** 1.1.4


**Preconditions:**
  * Search textbox should be accessible from every page (except possibly from login or register pages)
  * System should be able to select, sort and display results in a descending rating order for queried keywords by users.
  * System should not differentiate between registered or guest users and should work well for these 2 parties.


| Step | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|:-----|:-----------|:----------|:----------------|:--------------|:-------|:------|
| 1 | Any page  | AnyPageURL | See search textbox at the top | -- | -- | -- |
| 2 | Enter keywords in the textbox | BSReturnURL | If the user is registered, see previously searched-for items as hints. Recently searched first. If user is guest, then no search history  | -- | -- | -- |
| 3 | Click on search icon or and press enter | BSReturnURL | Matched recipes, nutritions, meals, recommendations etc. in descending rating order | -- | -- | -- |


**Postconditions:**
  * User's keywords should be logged for more tailored recommendations.


## Test ID: #6 ##
**Test Priority:** 9/10

**Test Title:**  Verify that providers can add new menus

**Description:** Test that a provider can form new menus from previously added products.

**Module Name:** Provider Menu

**Test Designed by:** Mustafa Efendioğlu

**Test Designed date:** 03.29.2015

**Test Executed by:** --

**Test Execution date:** --

**Requirements Tested:** 1.1.3.4

**Preconditions:** To be logged in a provider account, Provider previously added SuperDuperUber Wrap, Ayran, Pommes Frites to recipes or meals.

| Step | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|:-----|:-----------|:----------|:----------------|:--------------|:-------|:------|
| 1 | Go to main page  | MainPageURL | See homepage for the user and a menu at the top | -- | -- | -- |
| 2 | Click on My Profile  | ProfilePageURL | | See the profile page for the provider which shows menus, meals etc. | -- | -- | -- |
| 3 |Click on Add Menu  | AddNewMenuURL | See a page with meals previously added which allows selection of different meals | -- | -- | -- |
| 4 | Select meals, enter a name for menu and click add button | Selections: SuperDuperUber Wrap, Ayran, Pommes Frites  MenuName: SuperDuperUber Menu | See provider page with a message which indicates that menu is succesfully added | -- | -- | -- |

**Postconditions:** Menu should be successfully added.

---

## Test ID: #7 ##

**Test Priority:** 7/10
-
**Test Title:** Rate/Comment a Recipe

**Description:** Test that user can suggest his/her opinion via comment or rating the meal

**Module Name:** Rating and Commenting

**Test Designed by:** Alper Yayıkçı

**Test Designed date:** 29.03.2015

**Test Executed by:** N/A

**Test Execution date:** N/A

**Requirements Tested:** 1.1.6


**Preconditions:**
  * To be a registered user.
  * There should be at least one meal in the system.

| Step | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|:-----|:-----------|:----------|:----------------|:--------------|:-------|:------|
| 1 | Navigate to the page of the recipe | URL | The comments and rate of the recipe are visible | -- | -- | -- |
| 2 | Click the rate button underneath the page  |  | A rating scale is visible | -- | -- | -- |
| 3 | Rate the recipe 7 over 10 | rate = "7" | User's chosen rate can be seen | -- | -- | -- |
| 4 | Click on ok button |  | Recipe's rating is updated on the database | -- | -- | -- |
| 5 | Click on add comment button at the top of the comments section |  | A text box to enter comment is visible | -- | -- | -- |
| 6 | Write comment for the recipe | comment="Awesome recipe!" | User's new comment can be seen in text box | -- | -- | -- |
| 7 | Click on send button |  | The comment is saved to the database and displayed under the recipe | -- | -- | -- |

**Postconditions:**
  * System will show the comment and rate in the meal's page.


---

---

## Test ID: #8 ##

**Test Priority:** 9/10
-
**Test Title:** Add a Recipe

**Description:** Test that user can add a recipe to other users can benefit.

**Module Name:** Add a Recipe

**Test Designed by:** Alp Hekimoğlu

**Test Designed date:** 05.04.2015

**Test Executed by:** Murat Cenk Batman, Bünyamin İnce, Furkan Kerim Kavukçu,Mert Even, Sinan Ünlü

**Test Execution date:** 06.01.2016

**Requirements Tested:** 1.1.11

**Preconditions:**
  * User shall be a registered user of system.
  * User shall login the system.

| Step | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|:-----|:-----------|:----------|:----------------|:--------------|:-------|:------|
| 1 | Go to main page | Main page URL | See homepage for the user and a menu at the top | User show the login button at the right top of our web site and clicked it | successfull | user only cared login button didnt care that much about rest |
| 2 | Go to login page  | login page URL | See login page which contains 2 text box which are user mail and pasword | user loged in | succesful | user already had saved ıd and pas on browser he used it |
| 3 | Clicked on User Name   | Profile page URL | See profile page and profile informations | User saw his profile| successful | User directly started to search for create recipe button it was little hard to find for him evenhe is a regular for our web site |
| 4 | Click add a new recipe buttom | Add a recipe page URL | See add recipe page | User saw the creating recipe page  | successful | user easily understood the creating page |
| 5 | User fills name, category, tags and ingredient fields and adds instructions. User clicks create button. | recipe name,tag, ingredient, instructions| The recipe is added to the database. User can see the new recipe under my recipes tab and other users can find the recipe using search methods.  | recipe created successfuly but user had difficulty with understanding he created or not because he was still looking empty recipe creating page | partily successful | user had diffucilty with ingredient units. |


**Postconditions:**
  * System will show the recipe on the profile of user under added recipes.


---

---