De tests

1. Performance en UX Ik meet met Speedlify (Lighthouse). Elke pagina meet ik 10 keer per framework, omdat de scores steeds een beetje verschillen. Ik schrijf op: Performance, Accessibility, Best Practices, SEO, LCP, CLS en TBT. Daarna kijk ik naar het gemiddelde.

2. Schaalbaarheid Ik gebruik Apache Benchmark (ab) om te kijken hoeveel bezoekers de site aankan. Ik test met 10, 50 en 100 gelijktijdige bezoekers. Ik kijk naar hoeveel requests per seconde het aankan, hoe snel de reactie is en of er requests mislukken. Ik test alleen mijn eigen sites.

3. DX (developer experience) Ik kijk hoe fijn het is om mee te werken. Ik tel het aantal packages (weinig is beter), de grootte van node_modules en de lines of code. Ik visualiseer de packages met npm.anvaka.com. Ook noteer ik hoe lang installeren en builden duurt.

4. DRY Ik kijk hoe makkelijk ik herbruikbare components kan maken, bijvoorbeeld een card, header en footer. Hoeveel code moet ik herhalen, en in hoeveel bestanden moet ik iets aanpassen voor één wijziging?

5. Browsers Ik test met Playwright of beide apps goed werken in Chromium, Firefox en WebKit.

6. SEO Ik kijk naar de Lighthouse SEO-score en of de HTML er al staat zonder JavaScript (bekijk de paginabron). Ik check ook title, meta description en headings.

7. Bruikbaarheid Ik schrijf op welk framework het best past bij welk soort project (informatiesite, blog, webshop, app met accounts) en waarom.

8. Community en documentatie Ik vergelijk GitHub stars, laatste release, npm downloads en hoe goed de docs zijn. Ook noteer ik hoe snel ik zelf een oplossing vond als ik vastliep.