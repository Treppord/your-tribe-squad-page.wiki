# LinkUp - FDND Student Social Platform

Welcome to the LinkUp GitHub Wiki! LinkUp is a social platform designed for FDND (Front-End Development) students at HVA (Hogeschool van Amsterdam). It provides a space for students to showcase their GitHub profiles and receive upvotes from their peers. LinkUp aims to foster a sense of community among FDND students and promote collaboration.







## Table of Contents
- [Development Cycle](#development-cycle)
- [Code Snippets](#code-snippets)
- [Design](#design)
- [Contributing](#contributing)

## Development Cycle

We started by discussing what we wanted to make, very quickly we came up with a social media platform to host all the profile cards.
Soon after that we started designing breakdowns and logo designs, and along the way we came up with the name 'LinkUp'. Why LinkUp?
You **link** your github profile card to the website to recieve **up** votes!.

### Analyse

We started off by analysing different social media platforms such as Facebook and Instagram and inspect their webpages to view how they created and shaped their platforms. Following that process we tried out different color patterns and see what would most fit our breakdown and current thought idea.

### Designing

After we made up our minds and had certainty in our goal we started designing. Sammy quickly started creating a logo and thinking about what the best way was to express the color patterns into the website. Soon we had a blueprint on which we could expand our thought process. That's when Koen and Jasper started diving deep into the HTML and CSS of the front page.

#### Logo

After talking about the different names that came to mind, we eventually came up with the name LinkUp. We also talked about names like YourFDND, MyProject and more. After deciding on naming the site LinkUp we thought about adding a subtitle called: A FDND project.
 
We made different sketches for the name. We wanted to do something with the typography. Some sketches did some different things with the up in LinkUp. It had us thinking about the up sign in Mario Bros when you collect a up item. When that idea came to mind we decided to try to recreate it in Illustrator

<img src="https://i.imgur.com/6BajcIY.png" alt="Your Image" width="200">


Sammy Took the idea into the program and after some sketches and making, Sammy created a style guide.

<img src="https://i.imgur.com/hgAlfmt.png" alt="Your Image" width="200">
<img src="https://i.imgur.com/XzcTb5y.png" alt="Your Image" width="200">
<img src="https://i.imgur.com/VX4bN5O.png" alt="Your Image" width="200">


#### Typography

We were looking for a good font besides the logo. We fooled around with some fonts like Skyscraper, and Montserrat. Eventually we used Montserrat as main font, which we also use for the logo. But after that we decided to change it into Mosk a Free open source professional font and used it for most of the site. 

#### Color pattern

While making the site we walked into some ideas. Firstly we made the background a gradient and everything besides that we made white. After some developing we got feedback for our made identity for LinkUp. Someone said we could make it more align with the FDND identity. Eventually we made it more calm by making the background grayish and the text and logo still white to create a obvious contrast. We wanted to make de identity modern and tight. 


### Building

After Designing was set and done Jasper focussed on the JS functionality of each frame and a Login/Register system to give the website a more professional feel. Koen made sure the HTML had the right setup, using elements and classes such as `<span>` and `<div>` to give it a clean and tidy setup.

### Intergrate

During the Intergration process we tried to connect every single Profile Card into the iframe's, which was quite a task in itself.

### Test

During the testing process we found out some of the methods used within HTML, CSS and JS Code was quite primitive or out dated. So we went through the cycle a few more times before we are satisfied with the result.


***


### Miro Documentation

![](https://i.imgur.com/ShUooRk.png)

### Notepad Drawings

<img src="https://i.imgur.com/2kvltnr.jpg" alt="Your Image" width="200">
<img src="https://i.imgur.com/YD0Kx6n.jpg" alt="Your Image" width="200">
<img src="https://i.imgur.com/tGlNpOL.jpg" alt="Your Image" width="200">

#### The Teamcanvas

At the beginning of this project, we had to create a team canvas. We had to discuss what goal we were seeking. We also had to look into thing like our strengths & weaknesses. We have filled in this form and created some rules and roles.

![Team canvas](https://i.imgur.com/Y8mVBWh.png)

#### Sketches

We've made different sketch for the design. We had different ideas and make different drawing to visualize it.

<img src="https://i.imgur.com/5a8B92n.jpg" alt="Your Image" width="200">
<img src="https://i.imgur.com/VwkkDaL.jpg" alt="Your Image" width="200">



#### The breakdown sketches

eventually we made a design and we analyzed the page so we can create it in visual studio code

<img src="https://i.imgur.com/hYJkDXC.jpg" alt="Your Image" width="400">


***


## Code Snippets
<details>
<summary>Login button functionality</summary>

```javascript
// Function to show the login/register pop-up
function showPopup() {
    const popup = document.getElementById("popup");
    popup.style.display = "block";
}

// Function to close the login/register pop-up
function closePopup() {
    const popup = document.getElementById("popup");
    popup.style.display = "none";
}

// Event listener for the login/register button
document.getElementById("loginButton").addEventListener("click", showPopup);

// Event listener for the close button in the pop-up
document.getElementById("closeButton").addEventListener("click", closePopup);
```

</details>
<details>
<summary>Login and register functionality using a .json file as account information</summary>

```javascript
// Function to handle user login
function loginUser() {
    const username = document.getElementById("loginUsername").value;
    const password = document.getElementById("loginPassword").value;

    // Read user data from the JSON file (assuming you're using the File System API)
    fetch('/data/users.json')
        .then(response => response.json())
        .then(data => {
            const users = data.users;
            const user = users.find(u => u.username === username);

            if (user && user.password === password) {
                // Set user as logged in
                setLoggedIn(true);

                // Close the pop-up
                closePopup();
            } else {
                alert("Invalid username or password");
            }
        })
        .catch(error => {
            console.error("Error reading users.json:", error);
        });
}

// Function to handle user registration
function registerUser() {
    const newUsername = document.getElementById("registerUsername").value;
    const newPassword = document.getElementById("registerPassword").value;

    // Read user data from the JSON file (assuming you're using the File System API)
    fetch('/data/users.json')
        .then(response => response.json())
        .then(data => {
            const users = data.users;

            // Check if the username is available
            const existingUser = users.find(u => u.username === newUsername);
            if (!existingUser) {
                // Add the new user to the list
                users.push({ username: newUsername, password: newPassword });

                // Update the JSON file with the new user
                return fetch('/data/users.json', {
                    method: 'PUT', // You may need to use 'POST' or 'PATCH' depending on your setup
                    body: JSON.stringify(data),
                    headers: {
                        'Content-Type': 'application/json'
                    }
                });
            } else {
                alert("Username already exists");
            }
        })
        .then(() => {
            // Set user as logged in
            setLoggedIn(true);

            // Close the pop-up
            closePopup();
        })
        .catch(error => {
            console.error("Error reading or updating users.json:", error);
        });
}

// Function to set the user as logged in and update the button text
function setLoggedIn(loggedIn) {
    const loginButton = document.getElementById("loginButton");
    if (loggedIn) {
        loginButton.innerText = "Log Out";
        loginButton.removeEventListener("click", showPopup);
        loginButton.addEventListener("click", logoutUser);
    } else {
        loginButton.innerText = "Login/Register";
        loginButton.removeEventListener("click", logoutUser);
        loginButton.addEventListener("click", showPopup);
    }
}

// Function to handle user logout
function logoutUser() {
    // Set user as logged out
    setLoggedIn(false);
}
```
</details>

<details>
<summary>Visite Kaartje click functionality</summary>

```javascript
function enlargeFrame(button) {
    const frame = button.closest('.frame');
    frame.style.position = 'fixed';
    frame.style.top = '0';
    frame.style.left = '0';
    frame.style.width = '80%';
    frame.style.height = '80%';
    frame.style.zIndex = '100';
    button.style.display = 'none';

    // Add an exit button
    const exitButton = document.createElement('button');
    exitButton.innerText = 'Exit';
    exitButton.className = 'exit-button';
    exitButton.onclick = function () {
        frame.style.position = 'static';
        frame.style.width = '15em';
        frame.style.height = '15em';
        frame.style.zIndex = 'auto';
        button.style.display = 'block';
        exitButton.remove();
    };
    frame.appendChild(exitButton);
}
```

</details>

<details>
<summary>Visite Kaartje overlay functionality</summary>

```javascript
// Get all iframe containers and their corresponding overlays
const iframeContainers = document.querySelectorAll('.iframe-container');

// Add event listeners to show the overlay on hover
iframeContainers.forEach(container => {
    const iframe = container.querySelector('iframe');
    const overlay = container.querySelector('.iframe-overlay');

    iframe.addEventListener('mouseenter', () => {
        overlay.style.opacity = 0.5; // Adjust the opacity as needed
    });

    iframe.addEventListener('mouseleave', () => {
        overlay.style.opacity = 0; // Make the overlay invisible again
    });
});
```
</details>


## Design

`SAMMY SCHRIJF HIER WAT HET PROCESS WAS VAN HET LOGO ONTWERP EN WEBSITE DESIGN`

## Contributing

We have worked together a lot. For instance we started to think about what kind of website we wanted to create. Did we want to create an overview of everbody's card? Or did we want to create a kind of platform in which you can share your own profile card. One that is also interactive in which you can login and upvote? We decided we wanted to go with the latter option.

We all made our own sketches and designs of the site, but also of the logo we wanted to use. We decided to use Sammy's logo for the site and we all had the same ideas of how the website itself should look like. That same day we had already started building our website and came quiet a long way. 

Since Jasper already had some experience with Javascript. He made a login button after school and we were all very excited about the progress on the next day. Koen focused on the html and made the pop up available for when you click on the iframes. Sammy found a really nice fond to use and her background in graphic design really helped us get everything in shape. 

Everybody was communicating very clear during the whole process. Which was a big relieve because it had made everything very easy and calming.

After the campfire session we came to the conclusion that we did quiet well, regarding not only the website but also how we worked together and communicated with each other.
We came to the conclusion that the insides from Koen has significantly helped the functionality and the operation of the site, also he showed good initiative and had a lot of ideas. Furthermore we were really happy the way that Sammy made the website to look so much better graphically and her designs, sketches and tips were very useful and Koen and Jasper have learned a lot from her. Jasper already has a lot of experience, especially with Javascript and it has put us at such an advantage. He is also so passionate and enthusiastic about the website and working together for this project which gives him a lot of very creative ideas. Because of his excitement about the project he made sure everybody got involved and it made the working progress way more fun. 

![](https://i.imgur.com/uKwIU8D.png)

`KOEN SCHRIJF HIER WAT IEDEREEN HEEFT GEDAAN VOOR T PROJECT`