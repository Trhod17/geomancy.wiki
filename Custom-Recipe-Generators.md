# Setup

if your brave enough to attempt alone (if not you can always ask for help ).

Required Tools:
 - java 17
 - An IDE, preferably [eclipse](https://www.eclipse.org) but there are others.
 - Git [Download Here](https://git-scm.com/downloads)

Steps:
 - Step 1: create a folder for the repo and open your preferred command line / terminal in that folder e.g command prompt (windows), powershell (windows), Konsole (KDE Linux), whatever the hell its called on mac
 - Step 2: Using git clone this repository with `git clone https://github.com/Trhod17/geomancy`
 - Step 3: run gradlew eclipse (if using eclipse), once thats done run gradlew geneclipseruns
 - Step 4: Open eclipse and import the project into the workspace (im not good at explaining things)
 - Step 5: Once in eclipse find the package explorer (its usually on the left hand side of the screen), at the top of the package explorer there should be a 3 vertical dots click on them, then select package presentation and change it to hierarchical
 - Step 6: you should see a folder called gemmod or whatever the folder you created is called, click on the arrow on to the right of it to open it
 - Step 7: find the folder called src/datagen/main/java, and open it and then do the same for the folder inside it.
 - Step 8: go to common then recipes and open GeomancyRecipeProvider.java
 - Step 9: scroll down till you see a method called InfusionRecipes and DippingRecipes
 - Step 10: add more recipes to those methods
 - Step 11: when done run gradlew rundata and then gradlew build in your preferred command line
 - step 12: open file explorer and go to the project folder then build > libs and copy the files in there and paste into the mods file in .minecraft or whatever launcher you use to test the recipes
 - Step 13: when you want to commit the new recipes to the main repo (aka here) open the command line in the project folder and run git add . && git commit -m "commit message here". it will then ask you for a username and password (and youll need to be a collaborator unless you want to be dealing with pull requests.