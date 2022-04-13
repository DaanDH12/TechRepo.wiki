# Component

De component die ik ga maken voor mijn matching app is het aanpassen van je naam en/of email, dit heeft te maken met het updaten van de database gegevens. Het is dus de bedoeling dat er gegevens uit de database worden gevonden die geupdate kunnen worden. 

## Progressive enhancement

Ik ga progressive enhancement toevoegen aan mijn javascript door bijvoorbeeld een rode omlijning toe te voegen aan de invoervelden als een gebruiker zijn email of wachtwoord niet heeft ingevuld. Dit ga ik doen via javascript, zodat je als je alleen de javascript van de front-end uit zet. Alleen deze functie niet werkt en het inloggen/registreren nog wel! Zo bereik ik progressive enhancement en crasht mijn matching applicatie niet. 

![](https://i.postimg.cc/q77CTjTg/techrepo-herokuapp-com-i-Phone-6-7-8.png)

Ik heb bij mijn progressive enhancement gebruik gemaakt van classes die worden toegevoegd zodra er gezien wordt dat de velden niet zijn ingevuld als je op inloggen klikt. Ik begin dus met het checken of er iets staat als de gebruiker op inloggen klikt. Als dit het geval is, is er geen probleem en wordt er ingelogd, maar als er niks staat krijgt de gebruiker een rode error waarin wordt aangegeven dat de gebruiker iets moet invullen. Normaal gesproken kan je dit ook via HTML doen door een **Required** neer te zetten in de form, maar het kan dus ook via Javascript. Ik heb deze code samengevoegd in een bestand die check.js heet. Als laatste heb ik deze gekoppeld aan mijn HTML.

Voila! Als je nu de front-end Javascript uitzet zal alleen de check.js niet meer werken, maar de rest van de site functioneert nog!
In het kopje hieronder wordt nog 1 keer stap voor stap uitgelegd wat ik precies heb gedaan en welke code wat uitvoert!

## Hoe werkt het?

1. Eerst haal ik het juist formulier op met behulp van de querySelector

```javascript 

const check = document.querySelector("form");

``` 

2. Vervolgens zorg ik ervoor dat alle input's en een label met een error ID worden opgehaald.

```javascript 

check.addEventListener("submit", (event) => {
    event.preventDefault();
    const inputs = event.target.querySelectorAll("input");
    const errorLabel = event.target.querySelector("label#error");

``` 

3. Daarna zorg ik ervoor dat de error melding verschijnt door middel van het toevoegen van een class (classList.add, als (if) er niks is ingevuld in de input velden.

```javascript 

    if (!inputs[0].value || !inputs[1].value) {
        errorLabel.classList.add("errormelding");
        errorLabel.innerHTML = "Voer alle velden in!";
        inputs.forEach(element => {
            element.classList.add("foute-input");
        });

``` 

4. Anders (else) wordt het toegestaan om de submit knop te gebruiken en door te gaan (event.target).

```javascript 

    } else {
        event.target.submit();
    }
});

``` 


