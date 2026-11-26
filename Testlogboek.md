# 1. performance 

om de performance te testen heb ik een framework-meeting repo gemaakt waarin ik met speedlify een test uitvoer 10x per framework brnach 
daar heb ik dit stukje code / test voor gebruikt
export default {
	runs: 10,
	screenshots: "none",
	formFactor: "mobile",
	freshnessHours: 0,
	staleAfterHours: 48,
	batchSize: null,
	historyLimit: 120,
	retryErrorsAfterHours: 6,
	failureBackoff: true,
	redirectConfirmations: 3,

	groups: {
		frameworks: {
			name: "Frameworks",
			enabled: true,
			description: "Techstack-onderzoek: SvelteKit en 11ty.",
			sites: [
				{ name: "SvelteKit", url: "https://techstack-svelte-8nswdlssb-roxy-19f1.vercel.app/" },
				{ name: "11ty", url: "https://techstack-11ty-git-11ty-roxy-19f1.vercel.app/" },
			],
		},
	},
};

daar kwma dit uit 
<img width="1585" height="378" alt="image" src="https://github.com/user-attachments/assets/1d772677-65a1-425f-8fab-301b99f0c424" />

<img width="1582" height="153" alt="image" src="https://github.com/user-attachments/assets/cc8b5340-2f23-489e-8d14-cae4e30121db" />

## Performance & UX (Speedlify / Lighthouse)

**Methode:** Speedlify, mobile, 10 runs per site. Gemeten op 26-11-2026.

| Metriek | SvelteKit | 11ty | Hugo | React/Next |
|---|---|---|---|---|
| Performance | 100 | 100 | | |
| Accessibility | 94 | 97 | | |
| Best Practices | 96 | 92 | | |
| SEO | 58 | 54 | | |
| LCP | 922 ms | 906 ms | | |
| CLS | 0,038 | 0,004 | | |
| TBT | 0 ms | 0 ms | | |
| Weight | 230 kB | 185 kB | | |
| Requests | 26 | 28 | | |
| Lighthouse | 13.6.0 | 13.6.0 | | |

### Opmerkingen

- SEO-scores zijn gemeten op Vercel-previewlinks (met `noindex`) en dus niet betrouwbaar voor de vergelijking.


# anvaka 
ik heb de verschillende frameworks in anvaka gezet om te kijken naar de hoeveelheid dependencies ze hebben daar kwamen e volgende plaatjes uit 
<img width="500" height="200" alt="Screenshot 2026-11-24 at 23-23-57 Visualization of npm dependencies" src="https://github.com/user-attachments/assets/d967e2db-0d28-4dd6-a8bb-cfbd3f8abb28" />

<img width="500" height="200" alt="Screenshot 2026-11-24 at 23-24-26 Visualization of npm dependencies" src="https://github.com/user-attachments/assets/7246a12e-ba68-48d7-9e48-66e935c26ba1" />

<img width="500" height="200" alt="Screenshot 2026-11-24 at 23-24-48 Visualization of npm dependencies" src="https://github.com/user-attachments/assets/4142ee50-3054-4ff6-8f3b-86dc07590e37" />

<img width="500" height="200" alt="Screenshot 2026-11-24 at 23-25-13 Visualization of npm dependencies" src="https://github.com/user-attachments/assets/b8f688e9-c4b8-4e18-9652-900acdab2a14" />

naar de map in terminal : 
cd 
npm install 
npm ls --all --parseable | Measure-Object
npm ls --all --parseable --omit=dev | Measure-Object

als ik in de terminal het aantal npm dependencies laat tellen per framework kom ik op 
next - 361 waarvan in productie meegaan 24
svelte - 256 waarvan in productie meegaan 9
11ty - 143 aarvan in productie meegaan 142
hugo - 4 waarvan in productie meegaan 4

# Grootte van de node module 
`(Get-ChildItem node_modules -Recurse -File | Measure-Object -Property Length -Sum).Sum / 1MB`

svelte  - 274,848453521729 MB
11ty - 65,7305097579956 MB
hugo - 4,86532974243164 MB
next - 425,691053390503 MB

# Browserondersteuning 

svelte https://svelte.dev/docs/svelte/browser-support
<img width="777" height="474" alt="image" src="https://github.com/user-attachments/assets/c2faa518-9157-4b7b-90b4-beec54234ce0" />
<img width="766" height="255" alt="image" src="https://github.com/user-attachments/assets/19b15a1d-35fe-4dcd-b76b-003a068e8114" />

11ty https://www.11ty.dev/docs/single-page-applications/
If they can view HTML, they can view an Eleventy site.

next https://nextjs.org/docs/architecture/supported-browsers
Next.js supports modern browsers with zero configuration.

    Chrome 111+
    Edge 111+
    Firefox 111+
    Safari 16.4+

# schaalbaarheid
https://www.youtube.com/watch?v=dfjX7fKSP7o
getest met 10 users


# SEO
https://www.seobility.net/en/seocheck/check/?url=https%3A%2F%2Ftechstack-svelte-8nswdlssb-roxy-19f1.vercel.app%2F&mode=standard

<img width="1212" height="316" alt="image" src="https://github.com/user-attachments/assets/8b53def8-049b-45fc-ae58-3e0034a24013" />

