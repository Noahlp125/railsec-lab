# RailSec Lab

Demo interactiva de ciberseguridad ferroviaria: una línea con centro de control, enclavamiento, señales y tren en 3D isométrico, sobre la que se simulan ataques y se ve qué controles los frenan.

**Ver la demo:** https://noahlp125.github.io/railsec-lab/

## Qué muestra

- **Simular ataques:** tres escenarios (Modbus desde la red de oficinas, acceso remoto de un proveedor y escaneo de red) con segmentación, MFA e IDS que se activan por separado.
- **Lo que aporto:** cómo aplicaría al ferrocarril lo que hago en ciberseguridad IT/OT.
- **Explorar la línea:** cada elemento de la infraestructura, con sus riesgos y medidas.
- Arquitectura por zonas y conductos, matriz de riesgos y correspondencia entre NIS2, ISO/IEC 27001 e IEC 62443 / CLC/TS 50701.
- Reglas de ejemplo para nftables, Suricata y Wazuh.

## Tecnología

Un único `index.html` con HTML, CSS y JavaScript, sin dependencias. La escena 3D es SVG con proyección axonométrica.

> Es una demo educativa: la topología, los escenarios y las reglas son ilustrativos y no describen ninguna infraestructura real.

## Autora

Ainhoa López Perelló · [LinkedIn](https://www.linkedin.com/in/ainhoa-l%C3%B3pez-perell%C3%B3-2351b72ba) · [GitHub](https://github.com/Noahlp125)
