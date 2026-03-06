# Guia Pràctica: Pas a Pas

En aquesta guia cobrirem els fonaments tècnics per a un nou programador que s'integri al projecte de documentació corporativa i com aplicar tot l'esquema d'entorn virtual, execució i desplegament.

---

## 1. Instal·lació inicial en local

Per assegurar que la biblioteca de Python no s'entremescla amb l'ordinador del desenvolupador, la millor pràctica en Linux/Mac és generar un Entorn Virtual (Virtual Environment o `venv`).

```bash
# 1. Anar a la carpeta del projecte
cd projecte_api_client

# 2. Crear entorn virtual anomenat "venv"
python3 -m venv venv

# 3. Activar l'entorn (Si demanes la terminal, l'has de refer a cada nova sessió)
source venv/bin/activate

# 4. Instal·lar MkDocs i el Tema Material (El recomanat)
pip install mkdocs mkdocs-material

# 5. Crear l'estructura base si el projecte és nou a partir de zero
mkdocs new .
```

Aquesta última comanda crearà el fitxer mestre de configuració `mkdocs.yml` i la carpeta `docs` on viuran els markdowns.

---

## 2. Desenvolupament i 'Live Reload'

Mentre el desenvolupador està picant codi per Andorra Telecom i creant la seva funcionalitat, també crearà els Markdowns. Per veure què escriu en temps real a la seva pantalla:

```bash
# Activa el Live Reload intern
mkdocs serve
```

Aquest servidor detecta canvis del disc dur (*watching*) i aixeca una web en `http://127.0.0.1:8000`. Qualsevol modificació en el fitxer `.md` actualitzarà la finestra de Chrome immediatament sense que l'programador hagi d'executar més comandes.

---

## 3. Tipus de Contingut (Extensions)

El format MarkDown, gràcies a l'aplicació del tema de *Material*, no es restringeix a títols i llistes. Pot contindre components UI avançats per enriquir guies tècniques, per exemple:

### A. Blocs de codi amb botó "Copy"
L'adició clàssica per ensenyar a desenvolupadors de tercers on copiar JSON o codi predefinit. La sintaxi és la convencional utilitzant tres accents oberts.

```json
{
  "client_id": "EXAMPLE",
  "status": "active"
}
```

### B. Pestanyes Intercanviables (Tabs)
Molt útil per a **APIs** per definir un mateix *endpoint* però mostrar-lo invocat en múltiples llenguatges de programació:

=== "Linux (cURL)"
    ```bash
    curl -X GET http://exemple.com
    ```
=== "Javascript"
    ```js
    fetch('http://exemple.com');
    ```

### C. Alertas (Admonitions)
Donen focus informatiu de diferents nivells als lectors (Avisos de tokens, successos o apunts teòrics).

!!! tip "Recordatori CI/CD"
    Recorda fer push sempre amb la sintaxi revisada per no trencar la pipeline de construcció del main.

!!! failure "Alerta de Seguretat"
    Si dexeu credencials aquí es donarà d'alerta.

### D. Diagrames amb Mermaid
Escriu text lògic i rep el gràfic generat per a una visió d'ecosistema directament renderitzat com un gràfic SVG. Perfecte per diagrames de seqüència, diagrames ER, diagrames de caixes, classe o casos d'ús i topologies de xarxa. S'integren fàcilment amb els colors.

---

## 4. Desplegament de Producció a través de CI/CD

Com explicàvem als *conceptes*, el desplegament en producció d'una gran empresa passa per la **automatització** de codi (*pipeline*).

Ningú s'ha de posar a servir Python en producció mai. Com a referència, al final de la pipeline del servidor d'integració (com GitLab CI/CD o GitHub Actions), s'executarà el clàssic build:

```bash
pip install mkdocs mkdocs-material

# Construeix un lloc HTML estàtic sense dependència a memòria activa
mkdocs build
```

Això crearà la carpeta `site/`. L'últim pas del robot serà agafar *literalment i cruament* tot el que hi ha dins la carpeta `site/` (Fitxers `.html`, `.css` i `.js`) i copiar-ho a un directori exposat a l'exterior a un servidor web convencional Apache o NGINX, a un S3 Bucket llançat per Amazon CloudFront, o qualsevol solució anàloga. És in-hackejable i tan ràpid com la CDN!
