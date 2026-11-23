# De tests

## 1. Performance en UX

Ik meet met Speedlify (Lighthouse). Elke pagina meet ik 10 keer per framework, omdat de scores steeds een beetje kunnen verschillen. Ik noteer de volgende resultaten:

- Performance
- Accessibility
- Best Practices
- SEO
- LCP
- CLS
- TBT

Daarna bereken ik het gemiddelde per framework om de resultaten te vergelijken.

## 2. Schaalbaarheid

Ik gebruik Apache Benchmark (`ab`) om te testen hoeveel bezoekers de website aankan. Ik test met 10, 50 en 100 gelijktijdige bezoekers. Ik kijk naar:

- Requests per seconde.
- Gemiddelde reactietijd.
- Aantal mislukte requests.

Ik test uitsluitend mijn eigen websites.

## 3. DX (Developer Experience)

Ik onderzoek hoe prettig en eenvoudig het is om met de frameworks te werken. Ik vergelijk:

- Het aantal packages (minder is beter).
- De grootte van `node_modules`.
- Het aantal regels code (LOC).
- Installatietijd.
- Buildtijd.

Daarnaast visualiseer ik de gebruikte packages via [[npm.anvaka.com](https://npm.anvaka.com/)](https://npm.anvaka.com/).

## 4. DRY (Don't Repeat Yourself)

Ik onderzoek hoe eenvoudig het is om herbruikbare onderdelen te maken, zoals een card, header en footer.

Ik let hierbij op:
- Hoeveel code moet ik herhalen?
- Hoe eenvoudig kan ik componenten hergebruiken?
- In hoeveel bestanden moet ik iets aanpassen voor één wijziging?

## 5. Browsercompatibiliteit

Ik gebruik Playwright om te testen of beide websites goed werken in de volgende browsers:

- Chromium
- Firefox
- WebKit

Ik controleer of de pagina's correct worden weergegeven en of de belangrijkste functionaliteiten werken.

## 6. SEO

Ik onderzoek hoe goed de frameworks