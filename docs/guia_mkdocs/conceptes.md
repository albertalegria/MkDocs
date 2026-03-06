# Què és MkDocs i què és Docs-as-Code?

Benvingut a la guia teòrica sobre la documentació tècnica moderna. En aquesta pàgina s'expliquen els conceptes centrals sobre per què s'ha escollit **MkDocs** com a plataforma i què significa el terme **Docs-as-Code**.

---

## Què és MkDocs?

**MkDocs** és un generador de llocs web estàtics (`Static Site Generator`) dissenyat específicament per construir documentació per a projectes web, de programari o infraestructures.

En lloc de dependre d'eines ofimàtiques (Word), gestors massius (SharePoint) o Wikis encreuades on l'estil es descontrola, amb MkDocs:
- L'autor escriu en pur i simple text **Markdown** (`.md`).
- El sistema llegeix aquests fitxers plens de text pla i de cop genera una **estructura HTML/CSS navegable i responsiva** (s'adapta a mòbils i tauletes).
- Proporciona un **cercador** instantani per defecte on qualsevol membre pot trobar informació en mil·lisegons.

### Beneficis Pels Equips Tècnics
1. **Fricció Zero**: Els desenvolupadors odien obrir eines externes i donar format a documents. Amb MkDocs escriuen Markdown directament al seu editor de codi (IDE) preferit.
2. **Desplegament Gratuït i Ràpid**: El resultat de la compilació són fitxers totalment estàtics. Es poden allotjar on sigui sense necessitat de base de dades ni servidors complexos (NGINX, S3 AWS, GitHub Pages, GitLab Pages).
3. **Control Total del Format**: Com que tot es basa en fitxers estructurats i un tema global (com `Material for MkDocs`), tothom té exactament el mateix nivell visual i tipografia corporativa. Ningú fa la lletra "més gran" per equivocació.

---

## Què és la Filosofia "Docs-as-Code"?

*Docs-as-Code* (Documentació com a Codi) és el concepte de paràmetre de referència sota el qual programes com MkDocs tenen sentit. Significa que **la documentació es tracta amb els mateixos processos, eines i rigor amb què l'equip tracta el codi font real**.

Què implica això a la pràctica per a un equip?

- **Mateix Repositori**: La carpeta `docs/` i el codi del microservei viuen i respiren junts en el mateix repositori de *Git*.
- **Control de Versions**: Com que és text pla, es poden veure les diferències (_diffs_) històriques exactes. Podem saber què es deia de l'API fa dos anys i qui va canviar la documentació per darrera vegada.
- **Pull Requests (PR)**: Quan un desenvolupador canvia un punt de l'API d'Andorra Telecom, **a la mateixa PR té l'obligació de modificar el Markdown corresponent**. 
  Un revisor rebutjarà la PR si el codi funciona bé però el Markdown no ha estat actualitzat. Així, **la documentació MAI es desactualitza** respecte al codi pujat.
- **Automatització (CI/CD)**: Els servidors d'integració contínua, en detectar que una PR és aprovada o s'integra a la branca principal, fan ells mateixos la validació i procés de generació de la documentació nova al portal web empresarial sense cap operació humana.

La filosofia *Docs-as-Code* uneix equips i augmenta tant la velocitat de desenvolupament com la fiabilitat als ulls del nou membre (l'*onboarding* de junors passa a ser una benedicció).
