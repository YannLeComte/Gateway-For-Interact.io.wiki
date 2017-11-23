__TOC__

# 1. Application historic
## 1.1 First iteration:

### 1.1.1 Functionalities:

In the first iteraction, it's possible to login with the staging interact.io, email and password.
Once that is done, you will see the name, email and phone number of your contacts.

### 1.1.2 How it works:

In this version there is only 2 components: The Login and the Contacts component.
In each of the component, there are the API calls corresponding (/login for LoginComponent and /contacts for ContactsComponent). There is also the results of the API call (called "results"), and different other elements that might be useful to display (name, authToken ...).

- Login.component: if not logged in, display a form to login. If logged in, display a logout button and call the contacts component. 
- Contacts component: display the name, email and phone number of all the contacts in a table.


### 1.1.3 Different problems:

For now there are no visual error feedback.

When there are problems, there should be some red messages displayed for the user to see.

The code could be more commented, for example, for the parameters (what there are used for, where ect ...).
There is no work on the design yet, so it doesn't look nice.
Finally, the code should be cleaned and optimized in the next version.

## 1.2 Second iteration
For this second iteration, I did some work on the design.

###  1.2.1 How it works:

I created 2 new components. A Header component, with a bar on the top of the page, and a sliding menu.
A Footer component, not implemented yet, it will contain the important links.
Both are called form the App component.
The work on the design was done on the css file corresponding to component.

### 1.2.2 Different problems:

Still no error management. When the username/password is wrong or empty there should an error message.
Even if the design start to be better. There could be some improvements on the responsivness.


# 2. If you want to try the project:

As this project works with a local node.js server, I couldn't get the HTTP requests without errors because of cross-origin-domain. I suppose, because the API website is in httpS and the local server in HTTP.

To work around this problem I installed a google chrome extention called "Allow-Control-Origin:*"
(I will try to find a better solution, for a further iteration)
You can find the extention here: https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi?hl=en

Once the extention is installed, and the cross-origin ressource enabled, go in a terminal and:
- go in the project folder with "cd "
- do "npm build" 
- do "npm start"
- Open Google chrome and go to "http://localhost:4200/"

