<!--
kb_guide
kb_pwa
kb_everyone
kb_sync_latest_only
-->
## General Questions

### What Is the Intershop PWA and What Are Its Components?
The Intershop Progressive Web App is a REST API based storefront client built on top of the Intershop Commerce Management server version 7.10. This means that the communication between the Angular-based storefront and the Intershop Commerce Management works exclusively via REST.

The PWA itself consists of templates, components and services. Templates contain the HTML that is rendered for the browser and display the user interface. Services implement the business functionality using TypeScript. Components are mostly small, independent bridges between the templates and services. They prepare data for display in templates and collect input from the user to interact with the services. Multiple components and their respective templates are assembled to pages.

Please visit [Software Architecture](https://github.com/intershop/intershop-pwa/blob/develop/docs/concepts/software-architecture.md) for further details.

### Which Changes Are/Were Made in Which Version of the PWA?
The Intershop Progressive Web App is under continuous development. To get an overview over major changes that are applied in each version, please visit [PWA Migrations](https://github.com/intershop/intershop-pwa/blob/develop/docs/guides/migrations.md).

### How to Migrate to a Newer Version of the PWA?
To get an overview of PWA migration, please visit [Support Article - PWA Migration Guide](https://confluence.intershop.de/display/ENFDEVDOC/Overview+-+Intershop+Progressive+Web+App+Feature+Lists).

### What to Do If a Bug Occurs in the PWA?
First of all, please check the Intershop Progressive Web App Feature List [Overview - Intershop Progressive Web App Feature Lists](https://confluence.intershop.de/pages/viewpage.action?pageId=181155504). If this does not help, please contact the Intershop support by opening a ticket for the bug.

### What Are the System Requirements For the Intershop Progressive Web App?
The system requirements for multiple different versions of the Intershop Progressive Web App can be found at [Overview - Intershop Progressive Web App System Requirements](https://confluence.intershop.de/display/ENFDEVDOC/Overview+-+Intershop+Progressive+Web+App+System+Requirements).

### Which Payment Methods and Connectors Are Supported in the PWA?
The PWA supports the Concardis-Payment-Connector.

All payment methods that do not rely on their own user interface, such as PayPal, should work. However, for credit cards, further customization to the project are necessary.

Please visit [Public Release note - Concardis Service Connector 1](https://confluence.intershop.de/display/ENFDEVDOC/Public+Release+Note++-++Concardis+Service+Connector+1) and [Overview - Intershop Progressive Web App System Requirements](https://confluence.intershop.de/display/ENFDEVDOC/Overview+-+Intershop+Progressive+Web+App+System+Requirements) for further details on the available payment methods in the PWA.

### How to Setup the PWA on a Local Machine?
For a detailed overview of the steps to set up the Intershop Progressive Web App on a local machine, please visit [Guide - Intershop Progressive Web App - Getting Started](https://github.com/intershop/intershop-pwa/blob/develop/docs/guides/getting-started.md).

### Is it Possible to Contribute to the Intershop Progressive Web App?
Yes, any kind of contribution is appreciated. Please visit [Guide - Intershop Progressive Web App - Contributing to the Intershop Progressive Web](https://github.com/intershop/intershop-pwa/blob/develop/CONTRIBUTING.md) App for further details.

### How is the Intershop PWA Project Structured?
To get a detailed overview of the Intershop Progressive Web App structure, please visit [Concept - Intershop Progressive Web App - Project Structure](https://github.com/intershop/intershop-pwa/blob/develop/docs/concepts/project-structure.md).

---

### Why is the selected language lost after a page refresh?

The Intershop PWA is currently not representing language or locale information in its path or routing information. This will lead to loosing this information on page refresh and the fallback to the default language.

The basic idea for the PWAs language representation are different domains for the different languages, e.g. _www.mybrand.com_ for English and _www.mybrand.de_ or _de.mybrand.com_ for the German version. With Multi-Site Handling (see [Multi Channel Context Routing](./Multi-Channel-Context-Routing.md)) this is then either handled with different PWA deployments with different default languages or with one PWA deployment that is initialized with different languages by the nginx based on the incoming domain.

### Why is the preferred language of a user, that can be configured in ICM, not considered in the PWA?

Handling the preferred language of a user is currently not implemented in the PWA.

While setting a preferred language on the registration page and changing the preferred language in the profile would work handling the language switching itself on login had some problems especially with the checkout login (internal issue ISREST-891). For this reason and for further considerations of the preferred language handling in language specific Multi-Site installations this functionality was not finished yet.

An alternative idea for the PWA is setting the shop language based on the browsers language settings (see #104).

### Why are compared products lost after a page refresh?

The PWA is intended to run as a Single Page Application without any additional page load or page refresh after the initial page load. In this scenario the compared products information is saved in the PWAs state management. Since this state management information is not persisted by default it gets lost with any page refresh. While other data will be re-fetched from the ICM server via REST API, the compared products are only saved on the client side and therefore lost.

The browsers Local Storage could be a place to persist this information and re-fetch it after a page reload (e.g. via meta reducer localStorageSaveMeta). But this is currently not implemented.
