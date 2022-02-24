## **High-level system organization**
![HighLevel drawio](https://user-images.githubusercontent.com/73589451/155515659-a7bd2c67-5f31-4fd9-bbac-9a41656470b0.png)

## Flow of data through the system
![flowOfData drawio](https://user-images.githubusercontent.com/73589451/155516040-acaf9059-e5b4-4752-8db7-af960e9a42fe.png)

## Flow of control through the system

First time app users will have to first create an account by entering their own data, their child's data as well as the current vaccination data, weight and height of the child. Users who already have an account can simply log in using their username and password. Both of them will be directed to the home page.
* Users will be asked to enter their child's weight once every month at a given date through the button on the home page. They can also choose to do so by clicking "Child Weight Growth" on the sidebar. In both instances they will be directed to the "Child Weight Growth" interface where a message will be displayed about their child's weight growth. 

* Users will be asked to enter their child's height once every month at a given date through the button on the home page. They can also choose to do so by clicking "Child Height Growth" on the sidebar. In both instances they will be directed to the "Child Height Growth" interface where a message will be displayed about their child's height growth

* After the initial Vaccination data is entered, the system will compare that data with the standard vaccine schedule and display when the next vaccine is due on the home page. When the child is administered the due vaccine parent can fill that information through clicking the "Vaccination" button on the sidebar. This window also allows the user to change previously entered data. They can view their progress (The vaccines that have been administered so far and the remaining vaccines) by clicking the button in the home page.

* There are options to change the general information given by the user and a help window to get around the app.


![Flowchart (5)](https://user-images.githubusercontent.com/73589451/155522657-e128e18f-fda8-4e80-904e-ea37d3d9e411.jpg)


## Storage of Data at Various Points in the System


* The programmer will enter the most up to date information about the standard vaccination programme, a child's weight and height growth over 0-5 years to the database
* Initially When the user sign up, General data about the user, child and child's vaccination, weight and height data will be committed to the database
* Afterwards continuous data about the child's weight ,height(on a monthly basis) and due vaccine administered dates will be taken and committed to the database
* The users are allowed to change the data they once entered and the database will be changed according to these updates 
