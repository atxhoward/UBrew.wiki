## User Auth

**As a user without an account, I want to sign up for an account via a form so that I can log in.**

- What information do I need to sign up?

  - Users will need to provide their first and last name, email address, username, and a password to register.

- Where am I redirected after signing up?

  - Users will be redirected to their personal dashboard

- What happens if I enter a username or email that is already in use?
  - Users will be stopped from creating an account with an existing email or username

**As a user with an account, I want to log in to my account.**

- What information do I need to log in?

  - Users can enter either their username or email along with their password

- Where am I redirected after successfully logging in?

  - Users will be redirected to their personal dashboard

- What happens if I try to log in with the wrong credentials?

  - Users will be given a message telling them their credentials weren't valid

- If I'm on the log in page but I don't have an account, what can I do to sign up?
  - Users can click a link on the login form to be redirect to the signup page

**As a logged-in user, I want to be able to log out.**

- How can I log out of my session?
  - Users can click the "Log Out" button in the navbar dropdown to log out

**As a user without an account, I want to be able to test out the website.**

- How can I log in without creating an account?
  - Users can click the "Demo User" button on the login form

## Recipe Search

**I want to be able to search for Brew Recipes that have been posted by others**

- How would I be able to search for recipes?

  - Users can enter a keyword into the search bar that persists in the navbar, regardless of whether or not they have an account. 

  - Users can also select a Beer Style from a dropdown menu to further filter their search. 

- How will search results be displayed?

  - After a user performs a search, a list view page will be rendered with the most relevant Brew Recipes according to entered keyword + selected Beer style 

  - Recipes will be listed as card elements with photo and basic info that will link to each Recipe's own view page 

- What can I do with the search results?
  - Users can click on the recipe card to view the recipe's full info view page (ingredients, instructions, etc) 

## User Profile

**As a logged-in user, I want to be able to view a user profile that displays uploaded recipes created by that user.**

- If I'm on my own user profile, what additional functionality do I have access to?
  - I can create, edit, or delete my own Brew Recipes 
  - View a feed of updates from other Users I am currently following 
  - I can add/remove/change status of the Recipes within my Rotation collection
  - Set milestone brew dates on my brewing calendar to keep track of my current brew's progress 

## Create A New Recipe (Form)

**As a logged-in user, I want to be able to create a new Brew Recipe**

- How would I be able to create a new Brew Recipe?

  - Users can click a button either on their profile page or the navbar to be redirected to a form page to create a new recipe.

- What information do I need to supply to create a new recipe?

  - Users will need to provide a 
       -photo 
       -title 
       -beer style 
       -description of flavour profile
       -ingredients
       -Optimal Temperature Range 
       -Primary Fermentation Length (in weeks) 
       -Secondary Fermentation Length (in weeks)
       -Bottle Conditioning Length (in weeks) 
       -Desired Origina/Final Gravity
       -Expected ABV% (alcohol by volume)
       -Expected IBU% (hop bitterness)
       -Expected SRM (color profile) 
       -Brewing Instructions

- What happens once I successfully submit the form to create a new recipe?
  - Users will be redirected to the newly created recipe's detail page

## Recipe Detail Page

**As a user with or without an account, I want to be able to view an recipe's detail page.**

- What can I see on the detail page for a given recipe?
  - The recipe's detail page will display a photo of the artwork along with its title, style, description, author, ingredients, ABV, IBU, SRM, OG/FG, Fermentation Temperature and Time Lengths, Brewing Instructions.
  - Recipe detail pages will also display a list of associated comments

**As a logged-in user, I want to be able to modify my created recipes.**

- If I created a recipe, how can I edit its page?

  - If a user is looking at a detail page for a recipe they created, they'll be able to click an "Edit" button

- How can I delete one of my locations?
   - If a user is looking at a detail page for a recipe they created, they'll be able to click an "Delete" button

**As a logged-in user, I want to be able to write comments on Recipe's pages.**
art location
- How can I write a comment on an art location's page?
  - Users can enter their comment into a textarea displayed above the list of comments

**As a logged-in user, I want to be able to follow other Users on site**

-How can I follow other users? 
  -Users can click a 'Follow' button on the specified User's profile page.  Conversely User's can 'Unfollow' any followed users via same method. 

** As a logged in User I want to track my current brews that I have in rotation** 

-How can I view current brews in my Rotation?
  - Users can view the Rotation list from within their User Profile. Rotation list will display each brew in a column based on it's current status. Recipes set with a status of 'None' will not be displayed, but can be viewed in the user's 'View All Recipes' page 

-How can I change the status of a brew in my Rotation? 
  -Users can select a status option associated with each brew in their Rotation to mark it as 'None', 'On Deck', 'In Primary', 'In Secondary', 'Bottled' or 'Drinking' 

**As a logged in User I want to track my milestone days on a calendar**

-How can I set milestone day on a calendar? 
  -User's can mark specific milestone days by selecting a date on the calendar and entering the name of the brew and the corresponding milestone to attach to that date (ie Brew Day, Move to Secondary Fermentation, Bottling Day, Ready to Drink!) 
