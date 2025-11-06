Description
A single-page Vue.js application that demonstrates REST API integration for managing posts. Built with Vue 3 Composition API and native Fetch API.

Features
Load Posts: Fetches 100 posts from JSONPlaceholder API via GET request

Create Post: Sends new posts via POST request

Dynamic Update: Newly created posts are immediately added to the list without reloading

Form Validation: Required field validation

Loading States: Visual indicators for API operations

Implementation Details
Single File Architecture: Entire application in one HTML file

Vue 3 Composition API: Modern Vue.js approach

Native Fetch: No external HTTP libraries required

JSONPlaceholder API: Fake REST API for testing

Quick Start
Download index.html

Open in any modern browser

No build process or dependencies required

API Endpoints Used
GET https://jsonplaceholder.typicode.com/posts

POST https://jsonplaceholder.typicode.com/posts

Technical Stack
Vue.js 3 (CDN)

Fetch API

CSS3

HTML5

Project Structure
The project contains only one file:

index.html - Complete Vue application with styles and logic

Note: JSONPlaceholder doesn't persist data - created posts exist only locally during session.
