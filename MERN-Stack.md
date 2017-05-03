 We decided to implement our application with the **MERN stack**, which stands for [Mongo](https://www.mongodb.com/), [Express](https://expressjs.com/), [React Native](https://facebook.github.io/react-native/), and [Node](https://nodejs.org/en/).  

### Node
We chose Node for our server because of its event-driven and non-blocking I/O model that makes it extremely lightweight and efficient. It is very easy to set up a Node server to create any sort of application.  

Node runs on JavaScript. That means we can use the same language on the server and client, and even share some code between them such as form validation or encryption/decryption methods (which we did).  

In addition, we chose Node because of the rapid growth of packages that are conveniently hosted on GitHub. Looking at the graph below, NPM has surpassed all other package managers:  

![Module Count](https://github.com/derrickhnguyen/CECS-478-Project/blob/master/images/module-counts.png)  
_Image courtesy of [Module Count](http://www.modulecounts.com/)_  

### Express
_"Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications."_  

Using Express allows a level of abstraction that makes it simple for us to implement and create our Node server.  

### React Native
_"React Native lets you build mobile apps using only JavaScript. It uses the same design as React, letting you compose a rich mobile UI from declarative components."_

React Native makes it easy to create components that can be re-used throughout the entire application and even in other applications. Implementing React with [Redux](http://redux.js.org/) makes it even easier to handle variable states to be consistent and error safe.  

![React and Redux](https://github.com/derrickhnguyen/CECS-478-Project/blob/master/images/react-redux.PNG)  
_Image courtesy of [Stephn Grider](https://github.com/StephenGrider)_

To fully explain how React works with Redux, take a look at the image above.  

Redux is a container that stores data that the client needs to render all of its components. However, the client can't change the state of any data unless an action is called. Actions can be called upon through any user interaction within the client application such as a button press or an input change. Actions can be set to be anything! Redux allows states of data to be predictable based on its Action. It allows for safe control of any data's state. Redux is **simple, but effective.**  

### Mongo
MongoDB is a non-relational database management that allows flexibility, scalability, and performance.  

We decide to use Mongo compared to the traditional relational database, like MySQL, because there was no need to make any relationships, cardinality, or any other definitions inside relational databases. We just needed a simple database that held data. That's it, and Mongo did just that.