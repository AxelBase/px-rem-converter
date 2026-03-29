<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | PX to REM Converter</title>
	<meta name="description" content="Read the Terms and Conditions for using the PX to REM Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | PX to REM Converter" />
	<meta property="og:description" content="Read the Terms and Conditions for using the PX to REM Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: March 29, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>PX to REM Converter</strong>. These Terms and Conditions govern your use of this free, client-side web utility. By accessing or using the tool, you agree to be bound by these terms. If you do not agree, please do not use the converter.</p>

		<h2>2. Description of Service</h2>
		<p>The PX to REM Converter is a lightweight, static web application that provides <strong>live bidirectional conversion</strong> between pixel (px) and rem units with high precision. All functionality runs entirely in your browser. The tool includes a configurable base font size and instant updates as you type.</p>

		<h2>3. Acceptable Use</h2>
		<p>You may use the PX to REM Converter for personal, educational, and commercial web design purposes. You agree not to:</p>
		<ul>
			<li>Attempt to reverse engineer, modify, or redistribute the tool’s source code beyond what is permitted by its open license.</li>
			<li>Use the tool for any unlawful or harmful purpose.</li>
			<li>Interfere with the proper functioning of the application.</li>
		</ul>

		<h2>4. Intellectual Property</h2>
		<p>The design, layout, and branding of the PX to REM Converter are the property of the developer. The underlying conversion logic is provided as a free utility. You are welcome to use the tool and may inspect the client-side code, but you may not claim ownership of the application itself.</p>

		<h2>5. Accuracy and Reliability</h2>
		<p>We strive to provide <strong>extremely accurate conversions</strong> using native JavaScript arithmetic with up to six decimal places. However, the tool is provided <strong>“as is”</strong> without any warranties. Results should be verified in your own development environment, as browser behavior and CSS rendering can vary slightly.</p>

		<h2>6. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, or consequential damages arising from your use of the PX to REM Converter. This includes any issues related to design decisions based on converted values.</p>

		<h2>7. No Data Collection</h2>
		<p>As detailed in our <strong>Privacy Policy</strong>, the tool collects no personal data. All operations are performed locally in your browser. This reinforces our commitment to user privacy.</p>

		<h2>8. Modifications to the Service</h2>
		<p>We reserve the right to modify, update, or discontinue the tool at any time without prior notice. Continued use after changes constitutes acceptance of the updated terms.</p>

		<h2>9. Governing Law</h2>
		<p>These Terms and Conditions are governed by the laws of the jurisdiction in which the developer resides. Any disputes shall be resolved in the appropriate courts of that jurisdiction.</p>

		<h2>10. Contact</h2>
		<p>If you have questions about these Terms and Conditions, please contact us through the channels provided on the website.</p>

		<p class="italic-note">By using the <strong>PX to REM Converter</strong>, you acknowledge that you have read, understood, and agreed to these Terms and Conditions.</p>
	</article>
</div>

<style>
	.post-layout {
		max-width: 800px;
		padding-top: 2rem;
		padding-bottom: 4rem;
	}

	.breadcrumbs {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
		font-size: 0.9rem;
		color: var(--text-secondary);
	}
	.breadcrumbs a {
		color: var(--accent-secondary);
	}
	.breadcrumbs a:hover {
		text-decoration: underline;
	}
	.breadcrumbs p {
		margin: 0;
	}

	.prose {
		line-height: 1.8;
	}

	.prose .post-meta {
		color: var(--text-secondary);
		font-size: 0.9rem;
		margin-bottom: 2rem;
		border-bottom: 1px solid var(--border-color);
		padding-bottom: 1rem;
	}

	.prose h1, .prose h2 {
		color: var(--brand-teal);
	}

	.prose h1 {
		font-size: 2.5rem;
		margin-bottom: 0.5rem;
	}

	.prose h2 {
		margin-top: 2.5rem;
		border-bottom: 1px solid var(--secondary-bg);
		padding-bottom: 0.5rem;
	}

	.prose p {
		color: var(--text-primary);
	}

	.prose ul {
		list-style-type: '→ ';
		padding-left: 1.5rem;
		color: var(--text-primary);
	}
	.prose ul li {
		padding-left: 0.5rem;
		margin-bottom: 0.5rem;
	}

	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>