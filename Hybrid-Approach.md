# Hybrid Approach

For task tracking and current status see [GitHub Project](https://github.com/intershop/intershop-pwa/projects/2).

## Motivation

### What is the hybrid approach?

In short it means running Angular and classic storefront in parallel and switching between both storefronts seamlessly.

For example a customer can start shopping in the new Angular PWA and when he starts checking out, the functionality of the classic storefront takes over. After completing the checkout the customer can continue shopping in the Angular storefront.

### Why do we need this feature?

As the Intershop PWA is a relatively new project of Intershop, not all features are yet supported compared to the classic Responsive Starter Store. Especially advanced B2B features will require more development time as REST APIs are required and sometimes not yet available. This way projects could use the available features of the PWA and add additional functionality of the classic storefront in parallel.

Also, migration projects could consider moving available functionality to the Angular storefront and leaving highly customized features in the realm of ISML and Pipelines. Migrations to the PWA can be started as small projects and incrementally be expanded as more and more functionality is moved to Angular code.
