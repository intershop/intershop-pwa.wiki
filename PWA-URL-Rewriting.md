see also:
- Spike [#11](https://github.com/intershop/intershop-pwa/pull/11)
- Feature Request [#33](https://github.com/intershop/intershop-pwa/issues/33)
- Working PR [#110](https://github.com/intershop/intershop-pwa/pull/110)

## New Routes

- http://jxdhoffmann.dhcp.j.ad.intershop.net:5400/Computer/Notebooks-und-PCs/Notebooks/Microsoft-Surface-Laptop-sku201807204-01-catComputers.1835.151
- http://jxdhoffmann.dhcp.j.ad.intershop.net:5400/Cameras/Action-Cameras-catCameras-Camcorders.832

German:
- http://jxdhoffmann.dhcp.j.ad.intershop.net:5400/Computer/Eingabegeraete/Tastaturen/Dataflex-Mini-Tastatur-USB-US-International-905-sku4784530-catComputers.191.194

## TODO
- [ ] filter out URL params for matching http://jxdhoffmann.dhcp.j.ad.intershop.net:5400/sku201807204-01;lang=de_DE

## Open Questions

- Apply new scheme to PWA? With compatibility layer?
- CMS content routes (Home Page) are still hard-coded to old scheme
- include variation in URL, i.e. http://jxdhoffmann.dhcp.j.ad.intershop.net:5400/Computer/Notebooks-und-PCs/Notebooks/Microsoft-Surface-Laptop-Platin-256GB-sku201807204-01-catComputers.1835.151
- truncate category ID and always use defaultCategory on product?
- reset current URL to canonical if they don't match? i.e. http://jxdhoffmann.dhcp.j.ad.intershop.net:5400/sku201807204-01
- TODO: umlauts have to be transformed!
- also transform other routes?
  - /home -> /Startseite (any route)
  - /page/page.aboutus -> /Ueber-Uns (CMS pages)
- encode required path information to some URL friendly format? i.e. http://jxdhoffmann.dhcp.j.ad.intershop.net:5400/something/irrelevant-sku4784530-catComputers.191.194 -> http://jxdhoffmann.dhcp.j.ad.intershop.net:5400/something/irrelevant/product/c2t1NDc4NDUzMC1jYXRDb21wdXRlcnMuMTkxLjE5NA==