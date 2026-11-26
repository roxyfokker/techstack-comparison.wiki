1. performance 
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

<img width="1582" height="153" alt="image" src="https://github.com/user-attachments/assets/cc8b5340-2f23-489e-8d14-cae4e30121db" />
