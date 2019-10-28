## Objective:
   The main objective of this application is to create a login page using PUG and using cookies to store data in node. Using express static method load the css files.

## Pre requisites:
1. WebStorm IDE
2. Node
3. Expressjs
4. Angular
5. PUG 

## Implementation:
1. Created login pug file in views folder.
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/1.PNG)

2. Created index.js file and added the code to connect to port 3000.set pug as view engine
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/2.PNG)

3. Using pug syntax, created login page.
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/3.PNG)
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/4.PNG)

4. Created user details pug file and written code using pug syntax.
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/5.PNG)

5. Loaded external css files using express static method.
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/6.PNG)

6. Storing user details using cookie parser. Installed cookie parser using npm install cookie -parser.
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/7.PNG)

## Sample Output:
1. By default, Login page will be shown. In that page user can register or login
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/8.PNG)

2. Added validations for register and login pages.
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/9.PNG)

3. After registration, it will open the sign in tab.
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/10.PNG)

4. Alert message will be displayed after sign in method. User details which are stored in cookie will be displayed.
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/11.PNG)
![](https://github.com/Sbhavyarao/ASE_Lab9/blob/master/screenshots/12.PNG)

## Conclusion:
* We analyzed the given source code and created templates using pug. Used cookies to store user data. and also used express static method to load css and js files.


