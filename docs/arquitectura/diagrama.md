# Diagrama del Sistema

El problema de documentar l'arquitectura d'una empresa en un lloc web sol ser el disseny dels gràfics (Fer servir programes com Microsoft Visio, Exportar com a imatge PNG transparent...).  
Quan hi ha un sol canvi cal modificar el fitxer del programa original de dibuix i refer la imatge. Dóna pal, i mai s'actualitzen.

Amb l'extensió **Mermaid** que t'acabo de configurar, podem dibuixar diagrames i fluxos directament processant text dins del fitxer Markdown. S'autogenera per a tu sense cap eina de disseny addicional, i fins i tot obeeix al Mode Clar/Fosc.

## Topologia Inicial

```mermaid
graph TD
    A[Client Web Empresa] -->|HTTP/REST| B(API Gateway)
    A2[App Mòbil AndTelecom] -->|HTTP/REST| B
    B --> C{Servei d'Autenticació}
    C -->|Token Valid| D[Microservei Facturació i Billing]
    C -->|Token Valid| E[Microservei Dades Clients]
    C -->|Invàlid| F[Refús per Error 401]
    D --> G[(BBDD d'Informació - PostgreSQL)]
    E --> G
```

!!! abstract "Informació del Diagrama"
    Obre el fitxer `docs/arquitectura/diagrama.md`. Modifica una lletra en el bloc de text del graf que veureu i veuràs com el motor de renderització vectorial canvia directament aquest portal gairebé l'instant.
