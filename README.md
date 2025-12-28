# E-maily

Cvičení na práci s e-mailovými adresami v JavaScriptu.

Formát e-mailu: `jmeno.prijmeni@domena`.

## Zadání

- Získat e-mail od uživatele.
- Najít pozici znaku `@`.
- Pomocí `slice()` rozdělit e-mail na uživatelské jméno a doménu.
- Uložit data do objektu a vypsat do stránky.

## Výsledek

```js
const parsedEmail = {
  userName: 'jmeno.prijmeni',
  domain: 'domena',
};
