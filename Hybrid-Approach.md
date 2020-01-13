For task tracking and current status see [GitHub Project](https://github.com/intershop/intershop-pwa/projects/2).

# Motivation

## What is the hybrid approach?

In short it means running Angular and classic storefront in parallel and switching between both storefronts seamlessly.

For example a customer can start shopping in the new Angular PWA and when he starts checking out, the functionality of the classic storefront takes over. After completing the checkout the customer can continue shopping in the Angular storefront.

## Why do we need this feature?

As the Intershop PWA is a relatively new project of Intershop, not all features are yet supported compared to the classic Responsive Starter Store. Especially advanced B2B features will require more development time as REST APIs are required and sometimes not yet available. This way projects could use the available features of the PWA and add additional functionality of the classic storefront in parallel.

Also, migration projects could consider moving available functionality to the Angular storefront and leaving highly customized features in the realm of ISML and Pipelines. Migrations to the PWA can be started as small projects and incrementally be expanded as more and more functionality is moved to Angular code.

# Status Quo

## Current Deployment of Angular Storefront

Our current deployment works like this:

![Current Deployment](Hybrid-Approach-Current-Deployment.svg)

1. The Browser requests the page by URL from the nginx. (If cached, the response is returned immediately, go to 6)

2. If the requested page is not cached, the SSR process is triggered. The node express.js server runs Angular Universal.

3. Angular Universal fillst the requested page with content retrieved via ICM REST API.

4. The response is delivered to nginx, where it is also cached.

5. The response is delivered to the browser.

6. The Angular Client Application is started up in the browser.

7. Once booted up, additional REST Calls are directed straight to the ICM and the PWA acts as a single-page application. No further HTML pages are requested.

## Current deployment of Responsive Starter Store

The Responsive Starter Store acts like a typical JSP-Server. Complete pages are retrieved from the server almost every time. This means that the server roundtrip is executed and it can be redirected by a forward proxy quite easily.

# Requirements

## Functional

Given the following example:
The shopping experience should be handled by the PWA and MyAccount functionality should be handled by the ICM. Sessions are synchronized and remembered between the two systems (no further login required).

1. It should be possible to redirect from PWA to ICM.
  
   i.e. User is shopping and navigates into MyAccount section.

2. It should be possible to redirect from ICM to PWA.
  
   i.e. User is in MyAccount section and clicks on a product link on order.

3. Initial link to MyAccount should land at ICM.

   i.e. User bookmarked link to MyAccount and navigates directly to it.

4. Initial link to Product should land at PWA.

   i.e. User bookmarked link to product on order in MyAccount and navigates directly to it.

## Non-Functional

- It should be easily maintainable.

# Discussion of Possible Solution

## Prerequisites

### Is it possible to break out of the PWA and redirect to a different URL?

Yes, be using `href` links on the HTML template. It is also possible to do it programmatically with [`Location.assign()`](https://developer.mozilla.org/en-US/docs/Web/API/Location/assign).

### How would one decide to PWA or ICM depending on the URL?

This should be doable by a switch in any reverse proxy of our current deployment. We have:

- nginx (via static configuration)
- express.js (via framework with nodejs)

## Architecture

![Possible Solution](Hybrid-Approach-Possible-Solution.svg)
