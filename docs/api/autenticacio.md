# Autenticació de l'API

Totes les crides a l'API externa d'Andorra Telecom requereixen un token d'autenticació tipus **Bearer**.

!!! warning "Seguretat Crítica"
    No pugis mai el teu `ACCESS_TOKEN` en un repositori públic de codi, ni als teus arxius locals que pugen a Git. Fes servir sempre variables d'entorn o serveis del vault de la companyia.

## Obtenir un token

Pots sol·licitar un token enviant les teves credencials a l'endpoint de login. A continuació tens exemples en diferents llenguatges de com cridar a l'API per obtenir aquest codi. 

Prova de canviar el llenguatge a les pestanyes inferiors:

=== "cURL (Terminal)"
    ```bash
    curl -X POST https://api.andorratelecom.ad/v1/auth \
         -H "Content-Type: application/json" \
         -d '{"client_id": "ALBER_DEV", "secret": "XXXXX"}'
    ```

=== "Python (Requests)"
    ```python
    import requests

    url = "https://api.andorratelecom.ad/v1/auth"
    payload = {
        "client_id": "ALBERT_DEV",
        "secret": "XXXXX"
    }
    
    response = requests.post(url, json=payload)
    if response.status_code == 200:
        print("Token rebut:", response.json()['token'])
    else:
        print("Error al connectar")
    ```

=== "Javascript (Fetch API)"
    ```javascript
    const getTelecomToken = async () => {
        const response = await fetch("https://api.andorratelecom.ad/v1/auth", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                client_id: "ALBERT_DEV",
                secret: "XXXXX"
            })
        });
        const data = await response.json();
        console.log(data);
    };
    ```

!!! note "Caducitat del token"
    El token generat té una vida útil màxima de **60 minuts**. Un cop superat el temps de límit pre-emès per l'API, retornarà un codi HTTP `401 Unauthorized` i n'hauràs de demanar un de nou de forma transparent.
