# Week 2 – Study and Installation of Full-Stack Technologies

## Objective
To study the purpose of Node.js, React.js, MongoDB, Express.js, and Angular, and understand how to install and verify each technology.

## 1. Node.js

### Study
Node.js is a JavaScript runtime that allows JavaScript to run outside a web browser. It is commonly used to build server-side applications, APIs, and development tools. It includes npm for managing packages.

### Installation and Verification
1. Visit the official Node.js website: https://nodejs.org/
2. Download the recommended LTS version for the operating system.
3. Run the installer and follow the installation instructions.
4. Open a new terminal and verify the installation:

```bash
node --version
npm --version
```

## 2. React.js

### Study
React is a JavaScript library for building user interfaces. It uses reusable components and supports state-driven updates. React is commonly used to create single-page applications.

### Installation and Setup
1. Install Node.js and npm first.
2. Create a React project using Vite:

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

3. Open the local address displayed in the terminal to view the application.

Official documentation: https://react.dev/

## 3. MongoDB

### Study
MongoDB is a NoSQL document database. It stores information as flexible, JSON-like BSON documents grouped into collections. It is useful when an application needs a document-oriented data model.

### Installation and Setup
1. Visit the official MongoDB Community Server download page: https://www.mongodb.com/try/download/community
2. Select the operating system and download the Community Server installer.
3. Run the installer and follow the setup instructions. Choose the service configuration offered by the installer.
4. Optionally install MongoDB Compass, a graphical tool for viewing databases and collections.
5. Connect to the local MongoDB server using Compass or a MongoDB client.

Official documentation: https://www.mongodb.com/docs/

## 4. Express.js

### Study
Express.js is a lightweight web framework for Node.js. It simplifies the creation of web servers and REST APIs through routing, middleware, and request/response handling.

### Installation and Setup
1. Create a project folder and open it in the terminal.
2. Initialize a Node.js project and install Express:

```bash
mkdir express-demo
cd express-demo
npm init -y
npm install express
```

3. Create a file named `server.js` with a basic server:

```javascript
const express = require('express');

const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.send('Express server is running!');
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

4. Start the server:

```bash
node server.js
```

5. Visit `http://localhost:3000` in a browser.

Official documentation: https://expressjs.com/

## 5. Angular

### Study
Angular is a TypeScript-based web application framework. It provides features such as components, routing, forms, dependency injection, and tools for building structured applications.

### Installation and Setup
1. Install Node.js and npm.
2. Install the Angular CLI:

```bash
npm install -g @angular/cli
```

3. Verify the CLI installation:

```bash
ng version
```

4. Create and run a new Angular project:

```bash
ng new my-angular-app
cd my-angular-app
ng serve --open
```

Official documentation: https://angular.dev/

## Study Experiment and Observations
I studied the role of each technology in a full-stack application and reviewed its installation workflow. Node.js provides the runtime, Express.js can handle server routes and APIs, and MongoDB can store application data. React and Angular are alternative choices for building the front-end user interface; they are not normally required together in the same application.

The commands above provide a basic setup workflow. Installation and successful execution should be verified in the local development environment.

## Outcome
I learned the purpose of the five technologies and the basic commands used to install or create projects with them. I also understood how a front end, back end, and database can work together in a full-stack application.

## Conclusion
This week's study introduced the main tools used in a JavaScript-based full-stack development environment. These technologies provide a starting point for building and testing a simple web application.
