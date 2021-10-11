# Introduction

The MERN Stack is an open-source web development stack that consists of MongoDB, Express, React and Node.js. These four technologies provide a framework for developers to create full-stack web applications. MERN is based on JavaScript and is closely related to the MEAN and MEVN stacks, the difference being the front-end frameworks of Angular and VueJS, respectively. 

# Brief History

Each of these technologies can exist independently and although they work well together, it isn't necessary to treat them as one entity. A good way to view the origin of this software stack would be to look at each component individually, then look at how they relate and interact. They are not in order as they appear in the acronym, rather, they are in order that they make sense from a functional standpoint. If you picture a web application stack as a literal stack, it would make sense to have the database at the bottom and the server components in the middle, with the UI technology at the top layer. 

## MongoDB

Dwight Merriman, Eliot Horowitz, and Kevin Ryan are the founders of MongoDB. They originally worked together at the internet advertising company [DoubleClick](https://en.wikipedia.org/wiki/DoubleClick), which was later acquired by Google.

MongoDB is a document-oriented database, which is commonly referred to as a "NoSQL" database. The data is stored as independent documents that allow for flexibility and easier integration with applications.

Documents, or records as they are referred to in MongoDB, contain only information about themselves, and are stored in groups called collections. Each document consists of Key:Value pairs and is stored as BSON, or "Binary JSON", which makes them easy to work with when using a language like JavaScript. 

## Node.js

Node.js is a back-end runtime environment that allows you to run JavaScript on the server, instead of only in the browser. 

This is a far cry from where JavaScript started; as a simple scripting language to make web pages dynamic. Since 2009, Node.js has become a very popular and useful tool for developers.

One of the great things about Node.js is the Node Package Manager, or npm. This allows for developers to download and utilize thousands of open-source libraries and packages.

## Express JS

Express is one of these packages, and it is a framework that helps developers build web applications. It has modules that help with serving files, routing, parsing, data retrieval and more. 

## React

React is a JavaScript library for front-end development. It was developed by Jordan Walke at Facebook in the early 2010s. It didn't take long for the library to gain traction among developers, and today it is used by Netflix, AirBnB, Discord, WhatsApp among many others. 

Rract is a component-based architecture. This means the front-end user experience is a collection of individual components that can be repurposed or resused. For example, if you have browsed Netflix, each movie you browse through can be thought of as a "movie" component, and this can have inside of it a "summary" component, or a "genre" component. Breaking up the design into smaller pieces makes each one more simple and quick to edit or manipulate. 

Another aspect that makes React useful is that each of these components can be updated from the server without refreshing the entire page. This reduces network traffic and offers a more seamless experience.

# Popularity

The following from the [2020 Stack Overflow User Survery](https://insights.stackoverflow.com/survey/2020#most-popular-technologies) shows that React has become slightly more popular than Angular recently. 

![Screenshot from 2021-10-10 20-13-17](https://user-images.githubusercontent.com/65310255/136730338-d7bb55de-c32a-46c8-95b6-e9091a9ebba6.png)

The next graphic shows that Node.js is one of the most popular tools among developers as well, so it is probably safe to say that the MERN stack is among the most popular stacks in the last year or so.

![Screenshot from 2021-10-10 20-13-50](https://user-images.githubusercontent.com/65310255/136730348-13cdd5a8-00db-41a2-bce1-563b39e3ae34.png)

# Pros and Cons 
One of the great advantages of using MERN is that it is open-source. All documentation is available to developers and there is a wide online community of folks using the technology, so finding solutions to problems that arise will be easier than in other cases. 

Another advantage of using the MERN stack is that every line of code is written in one language, that being JavaScript. Even the documents of MongoDB are written in a format based on JSON (JavaScript Object Notation). This makes it simple to switch between server-side and client-side coding, without having to change syntax or styling. 

One disadvantage of using MERN is that react is just a library of code, not a complete framework like Angular or something like Django (for Python). This requires the inclusion of other third-party libraries which can add up and create dependency issues as projects grow in scale.

Related to scale, and for similar reasons, MERN is not ideal for large projects and is best suited for single-page applications.

# Uses

Some of the major real-world example of MERN implementation are brands like UberEats, Facebook/Instagram and Walmart. 

# Works Cited
* [MERN Stack from GeeksForGeeks](https://www.geeksforgeeks.org/mern-stack/)
* [What is MERN Stack?](https://medium.com/@blockchain_simplified/what-is-mern-stack-9c867dbad302)
* [About MongoDB](https://www.mongodb.com/company)
* [MongoDB Introduction](https://blockchainsimplified.com/blog/mongodb-introduction/)
* [A brief history of Node.js](https://nodejs.dev/learn/a-brief-history-of-nodejs)
* [Understanding Component-Based Architecture](https://medium.com/@dan.shapiro1210/understanding-component-based-architecture-3ff48ec0c238)
* [Why Choose MERN Stack](https://medium.com/aeologic/why-choose-mern-stack-323b4d95e4ea)