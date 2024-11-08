# Code Style and Readability (Naming Convention)
## Camel Case

We will use standardized camelCase for identifier names

### Guidelines for Camel Case

#### 1. **Variables and Function Names**
- Use Camel Case for naming variables and functions.
- Start with a lowercase letter, and capitalize each subsequent word.
- Event-handling functions should be prefixed with `on`, followed by the event they handle.

**Examples:**
```javascript
let userName = "John Doe";
function calculateTotalAmount() {
    // function logic
}
function onClick() {
    // handle click event
}
```
#### 2. **Spaces around operators**
- Always put spaces around operators ( = + - * / ), and after commas:

**Examples:**
```javascript
let x = x + 1;
const myArray = ["apple", "banana", "pineapple"];
```

#### 3. **Code Indentation**
- Always use `tab` or 2 spaces for indentation of code blocks (indent using spaces in VSCode, which is default):

**Examples:**
```javascript
function onSubmit() {
    //4 spaces
}
```

# IDE

We decided to develop using the industry standard VS-Code environment as it offers great versatility when it comes to extensions, plugins and version control integration.

# Directory Structure

Our project directory is organized in 2 main sections each representing the two main services that make up our application. They are split into front-end and back-end. The back-end also includes the database code since it is logical to associate those services together.

<img width="207" alt="Screenshot 2024-11-06 at 10 18 53 PM" src="https://github.com/user-attachments/assets/ec49424f-8703-47da-98d8-7eed101be242">

For the front-end we utilize the React frameworks directory structure organization which places pages in a folder of their own and also separates page components from everything else as well. This improves modularity as we can simply reference any component on any page we would like. Finally, we have a separate folder for all of our friend-end testing using JEST. 

<img width="213" alt="Screenshot 2024-11-06 at 10 19 58 PM" src="https://github.com/user-attachments/assets/14425334-0466-4131-b71a-e4d715235271">

# Design Patterns

We are designing a RESTful web application. We plan on employing all the requirements of the RESTful design pattern when it comes to the implementation of our backend API. This will allow us to properly process and handle any incoming and outgoing requests from our servers. The requests will be formatted according to standard conventions (GET, POST, DELETE) with headers and any parameters we require. We will also be implementing RESTful Authentication where we pass the access control to the token bearer in order to authenticate specific requests to resources. 

# Security Strategy

Currently we are implementing a protected route strategy. We also plan on enforcing security through the use of Auth0 with JSON Web Tokens (JWT). When a user makes a request to a protected route it will pass control to the bearer to authenticate via a token that was assigned when the user securely logged into our system and was confirmed trustworthy. 

# Logging Infrastructure

For our logging infrastructure we will be using Google Analytics as it provides detailed insights into user behaviour, is easy to integrate, and offers custom events tracking. It also has great documentation for any custom metrics we wish to track and great visualization tools for those metrics. 

Another possible exploration would be using Heap which is a promising user logging tool. Considerations involving pricing and actual utility for our specific use case will be analyzed in the future. 

# Error Handling

We will use the Sentry platform for the error handling infrastructure of our application. Sentry is a easy to use tool that maximizes efficiency when it comes to logging, analyzing and tracing errors back to the source. Sentry is also a useful tool when it comes to general purpose logging and monitoring the performance of your application. Finally Sentry has extensive documentation on how to integrate their tool within a project seamlessly.

Additional benefits include alerts, tracing errors to the suspect commit that caused them, error analytics, breadcrumbs, session replays and much more.

# Performance Considerations

Sentry tracks common application performance metrics such as throughput, latency, page loading time, memory usage and leaks. It also allows you to triage underperforming services by offering analytics and any possible related errors linked to poor performance.
 
# Code Coverage
!!!!!Fill in when we have written more jest tests and we can run final coverage!!!!!
