## **CSR** - Client Side Rendering = Website gets single js file that then gets converted into HTML for rendering | requires the browser to download, parse, and execute JavaScript

## **SSR** - Server Side Rendering = Website renders the js file and sends a single string of HTML file | useful for Contentful Paint and SEO visibility

### **Hydration** - The process where client-side JavaScript attaches to existing, server-rendered HTML to make it interactive. The server sends HTML, and the client JavaScript matches this structure to make it interactive.

### SSR in SEO
1. Search engine crawlers can easily read and index the fully rendered HTML content provided by SSR.

2. SSR ensures that dynamic content is visible to bots that may not execute JavaScript effectively.

3. Improved SEO rankings result from faster load × and better content accessibility for crawlers.

4. Social media platforms can generate rich previews (Open Graph tags) from the pre-rendered HTML.

5. Users on slow networks or older devices benefit from seeing content before the JavaScript loads.

### **PWA** - Progressive Web Apps: It combines the best of web application and mobile app to give a smoother using HTML and CSS. They are discoverable via search engines and is directly installable through browser.

## Core Pillars of PWA - 
1. Reliability
2. Speed - PWAs provide a fast, responsive
experience with smooth animations
and interactions.
3. Engagement - Users can install the app on their
home screen and receive push
notifications.
4. Installability
5. Re - Engageability - Push notifications allow the app to
bring users back to the content.

**Web Manifesto -** A Web App Manifest is a JSON file that defines the app's identity and behavior. It specifies the app name, icons, start URL, and display mode for installation. The manifest allows the browser to prompt the user to add the app to their home screen.

**Service Worker -** A Service Worker is a JavaScript file running in the background separate from the web page. It acts as a programmable network proxy to intercept and handle network requests. It enables offline functionality by serving cached resources when the network is unavailable. It requires HTTPS to ensure secure communication between the browser and the worker. Service Workers are registered in the root component or a dedicated utility file. Service Workers enable offline functionality by intercepting network requests and serving cached data.


**Caching Strategies:**
1. Cache-first strategy serves cached content immediately, updating the cache in the background
2. Network-first strategy attempts the network request, falling back to cache if it fails.
3. Stale-while-revalidate serves cached content immediately while updating the cache in parallel.
4. Network-only strategy ignores the cache and always fetches from the server.
5. Choosing the right strategy depends on whether the data is static or dynamic.

**Jest -** Jest provides the testing framework with built-in assertion libraries and mocking capabilities. React Testing Library renders components and queries the DOM as a real user. Jest handles asynchronous operations and timers to simulate real world application delays.

**Cross Site Script (XSS) -** XSS attacks inject malicious scripts into web pages viewed by other users. React automatically escapes string values to prevent direct XSS by default. Sanitization libraries like DOMPurify are required for rendering raw HTML content.Attackers steal session tokens to impersonate users via injected script tags. 

**Cross-Site Request Forgery (CSRF) -** CSRF forces a logged-in user to execute unwanted actions on a trusted site. SameSite cookies attributes prevent browsers from sending cookies on cross-site requests.

1. Never interpolate user input directly into SQL or NoSQL query strings.
2. Use parameterized queries to separate code logic from data inputs.
3. Validate all incoming data types before processing or rendering in components.
4. Escape special characters in user inputs to prevent injection attacks.
5. Implement strict input validation schemas using libraries like Yup or Zod.

**Content Security Policy-** It restricts sources from which scripts can be loaded. Configure CSP headers to allow only trusted domains for execution.

### Third-Party Library Security Assessment
1. Audit all npm dependencies for known vulnerabilities before installation.
2. Keep all React libraries updated to patch security flaws immediately.
3. Minimize the number of dependencies to reduce the attack surface area.
4. Review source code of critical libraries for hidden malicious logic.
5. Use tools like npm audit to detect and resolve security issues.

### Context API is a built-in feature in React that lets you share data across your entire component tree without manually passing props down through every intermediate level.