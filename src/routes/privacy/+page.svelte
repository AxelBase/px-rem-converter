<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | PX to REM Converter</title>
	<meta name="description" content="Learn how the PX to REM Converter protects your privacy with a completely client-side, no-data-collection approach." />
	<meta property="og:title" content="Privacy Policy | PX to REM Converter" />
	<meta property="og:description" content="Learn how the PX to REM Converter protects your privacy with a completely client-side, no-data-collection approach." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: March 29, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>PX to REM Converter</strong>, a simple and accurate client-side web utility. This Privacy Policy explains our practices regarding any information related to your use of the tool. We are strongly committed to protecting your privacy and operate on a strict <strong>privacy-first principle</strong>.</p>

		<p>Because the entire application runs directly in your browser with no server involvement, <strong>we do not collect, store, or process any personal data or user content</strong>. All conversions happen locally on your device.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>The PX to REM Converter is designed to function without gathering any information. We do not collect:</p>
		<ul>
			<li><strong>Personal Identifiable Information (PII)</strong> such as names, email addresses, or any contact details.</li>
			<li><strong>Usage Data</strong> including IP addresses, browser type, device information, or location data.</li>
			<li><strong>Input Data</strong> — any pixel or rem values you enter are processed only in your browser and are never transmitted anywhere.</li>
			<li><strong>Analytics or Tracking Data</strong> — we do not use cookies, Google Analytics, tracking pixels, or any monitoring tools.</li>
		</ul>
		<p>All calculations and interface interactions remain entirely <strong>client-side</strong>. Your data never leaves your device.</p>

		<h2>3. How the Tool Works</h2>
		<p>When you use the converter:</p>
		<ul>
			<li>You enter values in the PX or REM fields and optionally adjust the base font size.</li>
			<li>All conversions are performed instantly using JavaScript running in your browser.</li>
			<li>No data is sent over the internet to any server or third party.</li>
			<li>The tool is completely <strong>stateless</strong> — no persistent storage is used beyond your current browser session.</li>
		</ul>
		<p>This architecture ensures maximum privacy and makes the tool suitable even for sensitive or professional design work.</p>

		<h2>4. Third-Party Services</h2>
		<p>We do not integrate any third-party services that could collect data. The site uses Bootstrap via CDN for styling only. These external resources do not track users or access your conversion inputs.</p>

		<h2>5. Cookies and Tracking Technologies</h2>
		<p>The PX to REM Converter <strong>does not use cookies</strong> or any tracking technologies. Your session remains fully private and stateless.</p>

		<h2>6. Data Security</h2>
		<p>Since we collect no data, there is nothing for us to secure on our side. We recommend following general best practices:</p>
		<ul>
			<li>Use a modern, updated web browser.</li>
			<li>Avoid entering sensitive information if you are on a shared or public device.</li>
			<li>Clear your browser data when finished on public computers.</li>
		</ul>

		<h2>7. Children’s Privacy</h2>
		<p>Our tool is intended for general users and is not directed at children under the age of 13. We do not knowingly collect any information from children.</p>

		<h2>8. International Users</h2>
		<p>Because no personal data is collected, the tool complies by default with major privacy regulations including <strong>GDPR</strong>, <strong>CCPA</strong>, and similar laws worldwide.</p>

		<h2>9. Changes to This Privacy Policy</h2>
		<p>We may occasionally update this Privacy Policy. Any changes will be posted on this page with a new effective date. Continued use of the tool after changes constitutes acceptance of the updated policy.</p>

		<h2>10. Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, please feel free to reach out via the contact information provided on the site.</p>

		<p class="italic-note">This Privacy Policy reflects our strong commitment to <strong>zero data collection</strong>. By using the PX to REM Converter, you acknowledge and agree to these practices.</p>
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