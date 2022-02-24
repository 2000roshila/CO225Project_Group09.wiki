## Database:

This app uses a remote database to keep track of the data entered by the users. These data are kept in tables. The standard vaccine schedule is saved in the database. The name of these vaccines, the age at which they should be administered and their expiry data are kept in this database.

From the user's perspective, Each user's data will be kept in the database. For each child, the vaccines administered so far and the vaccines to be administered will be kept in the database along with the due date for the vaccines to be administered and the administered data for the vaccines taken so far.

The weight and height of the baby will also be kept in the database.  Weight and height data will be taken on a monthly basis and will be kept that way. The standard weight and height of a baby from age 0-5 on a monthly basis will also be kept in the database.

## UI - Android Studio Interface:

The above interfaces will be implemented using Android Studio Interface. Interface components include checkboxes, buttons, text fields, etc. 


## Java Code- Back End

The Back End will implement the action listeners. So once buttons are pressed the   appropriate information is taken from the database to show the users or the user's data will be committed to the database. It also shows the appropriate messages when a new vaccine is due. The back end will also perform basic arithmetic operations to figure out whether a child’s weight and height are in the standard range and will output messages accordingly.

## API

API will connect the Database to the application. Since the database and application communicate with each other over the internet, the API will mediate that communication.
