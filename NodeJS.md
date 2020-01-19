# NodeJS
At the time of writing, our class has progressed further into the use of NodeJS. The article in the reading, therefor, served mainly to cement my high-level understanding of what it _is_ more than how to install and use it. 
## The V8 Engine
My current understanding of NodeJS is that it is a customized version of the Google V8 Engine. What is the V8 Engine? It is a shell developed for Chrome (and a few other browsers) that allows JS to be compiled directly into machine code. This enables programmers to run JS in browsers. We take this for granted, I'd say.
## Node
So! Node, then, is a customized, modded, and embellished version of V8. By adding some tools that are operating-system oriented, Node now had the ability to run directly on the computer, instead of in the browser. From here, we are able to build all kinds of great JS programs inside it. So, in once sentence, NodeJS is a shell that compiles JS into native machine code in an operating-system environment. When we type: 

`node server.js`

We are telling the computer to execute Node, and pass in the server.js file as an argument. Node compiles the server.js into machine code that can run natively in the operating system. Cool!

# Express
Now that we understand what Node is, what is Express? Express is nothing more than a JS library. It gives us tools to set up a server and parse and create raw HTTP requests. By using Express to write our JS and running it within the Node runtime, we are able to set up a small server on our local machine! pretty cool

# API
**Application Programming Interface**.   What is that? An API a mode of inter-computer communications that humans have developed. It is more of an *idea* than a *thing*. 
## The contract
the concept of an API becomes more clear when we first understand the contract. The contract I am referring to here is the agreement on exactly how we will format our data within our computized system. How could you possibly send someone a letter if you hadn't first agreed on how to add punctuation? Similar to how we are taught (in west) how to format a paragraph, (with the thesis as the first sentence, ideas in the middle, and connectors at the end), an element of a computer system needs to communicate in a way that the next element will *expect and understand*. 

In practice, a *contract* is an agreement between front-end and back-end devs on which information will be available when certain requests are made, the formatting of the requests and the subsequent responses, and what permissions are required for certain responses. The *mechanism* by which the contract is executed is the API. 
* Will we use JSON formatting? 
* Will we transfer in the body of a request?
* Maybe in the Query? 
* What will the data objects look like? 

## API
The API is the execution of the idea of a contract. As backend devs, we design an *interface* for the front-end devs to interact with. As front-end devs, we develop apps that make requests in the right format and to the right endpoints! 


