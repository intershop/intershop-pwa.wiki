<!--
kb_guide
kb_pwa
kb_everyone
kb_sync_latest_only
-->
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

