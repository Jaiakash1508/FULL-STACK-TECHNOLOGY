# Week 2 – Study and Installation of Full-Stack Technologies

## Objective
To understand the purpose of Node.js, React.js, MongoDB, Express.js, and Angular, and learn their basic installation and setup procedures.

## 1. Node.js

### Study
Node.js is a JavaScript runtime that executes JavaScript outside a web browser. It is widely used for server-side applications, APIs, and development tools. npm is included to manage packages.

### Installation and Verification
1. Visit https://nodejs.org/.
2. Download the recommended LTS installer for your operating system.
3. Run the installer and follow the setup instructions.
4. Open a new terminal and check the installed versions:

```bash
node --version
npm --version
```

## 2. React.js

### Study
React is a JavaScript library used to build user interfaces. It uses reusable components and helps create interactive single-page applications.

### Installation and Setup
1. Install Node.js and npm.
2. Create a React project using Vite:

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

3. Open the local URL shown in the terminal to view the application.

Documentation: https://react.dev/

## 3. MongoDB

### Study
MongoDB is a NoSQL document database. It stores data as BSON documents organized into collections. It is often used by applications that need a flexible document-based data model.

### Installation and Setup
1. Visit https://www.mongodb.com/try/download/community.
2. Select the operating system and download MongoDB Community Server.
3. Run the installer and follow the setup instructions.
4. MongoDB Compass can optionally be installed as a graphical interface for working with databases.
5. Use Compass or a MongoDB client to connect to the local server.

Documentation: https://www.mongodb.com/docs/

## 4. Express.js

### Study
Express.js is a web framework for Node.js. It simplifies the development of web servers and REST APIs using routing and middleware.

### Installation and Setup
1. Create a project folder and open it in the terminal.
2. Initialize the project and install Express:

```bash
mkdir express-demo
cd express-demo
npm init -y
npm install express
```

3. Create a file named `server.js`:

```javascript
const express = require('express');

const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.send('Express server is running!');
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

4. Run the server:

```bash
node server.js
```

5. Visit `http://localhost:3000` in a browser.

Documentation: https://expressjs.com/

## 5. Angular

### Study
Angular is a TypeScript-based framework for building web applications. It includes features such as components, routing, forms, and dependency injection.

### Installation and Setup
1. Install Node.js and npm.
2. Install Angular CLI:

```bash
npm install -g @angular/cli
```

3. Verify the installation:

```bash
ng version
```

4. Create and run a project:

```bash
ng new my-angular-app
cd my-angular-app
ng serve --open
```

Documentation: https://angular.dev/

## Study Experiment and Observations
I studied the purpose of each technology and reviewed its basic installation process. Node.js provides the JavaScript runtime, Express.js can be used to create server routes and APIs, and MongoDB stores application data. React and Angular are two alternative front-end choices; a project generally selects one rather than needing both.

The commands in this journal describe the setup workflow. The installation and successful execution of each tool should be checked on the local computer.

## Outcome
I learned the role of all five technologies and the basic commands used to install or create projects with them. I also understood how a front end, back end, and database can work together in a full-stack application.

## Conclusion
This week's study introduced the main technologies used in a JavaScript-based full-stack development environment and prepared me to build a basic web application.
