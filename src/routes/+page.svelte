<script>
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    let px = '';
    let rem = '';
    let base1 = '16';

    function updateFromPx() {
        if (px === '' || isNaN(Number(px)) || Number(base1) <= 0) { rem = ''; return; }
        const value = Number(px) / Number(base1);
        rem = Number(value.toFixed(6)).toString();
    }

    function updateFromRem() {
        if (rem === '' || isNaN(Number(rem)) || Number(base1) <= 0) { px = ''; return; }
        const value = Number(rem) * Number(base1);
        px = Number(value.toFixed(6)).toString();
    }

    function updateFrombase1() {
        if (base1 === '' || isNaN(Number(base1)) || Number(base1) <= 0) return;
        if (px !== '' && !isNaN(Number(px))) {
            const value = Number(px) / Number(base1);
            rem = Number(value.toFixed(6)).toString();
        } else if (rem !== '' && !isNaN(Number(rem))) {
            const value = Number(rem) * Number(base1);
            px = Number(value.toFixed(6)).toString();
        }
    }
</script>

<svelte:head>
	<title>PX to REM Converter - Accurate Live Bidirectional Unit Converter</title>
	<meta name="description" content="Free online PX to REM Converter with live bidirectional updates, 6-decimal precision, and customizable base font size. Fast, private, and 100% client-side." />
	<meta name="keywords" content="px to rem, rem to px, px rem converter, css unit converter, base font size, responsive typography, accessibility" />
	
	<meta property="og:title" content="PX to REM Converter - Accurate Live Bidirectional Unit Converter" />
	<meta property="og:description" content="Free online PX to REM Converter with live bidirectional updates, 6-decimal precision, and customizable base font size. Fast, private, and 100% client-side." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<section id="converter" class="py-5" in:fly={{ y: 20, duration: 800 }}>
    <div class="container">
        <div class="text-center mb-5">
            <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-orange)">
                PX ↔ REM Converter
            </h1>
            <p class="text-muted mx-auto" style="max-width: 600px;">
                Fast, professional, and client-side only. Convert your web units instantly with 6-decimal precision.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-12 col-md-8 col-lg-5">
                <div class="glass-card p-4 p-md-5">
                    
                    <div class="mb-4 text-center">
                        <label for="base1-input" class="form-label fw-bold small text-uppercase text-muted">Base Font Size (PX)</label>
                        <input id="base1-input" type="number" class="bubbly-input" bind:value={base1} on:input={updateFrombase1} step="0.01" min="1" />
                    </div>

                    <div class="mb-3">
                        <label for="px-input" class="form-label fw-bold small text-uppercase text-muted">Pixels (PX)</label>
                        <div class="input-wrapper">
                            <input id="px-input" type="number" class="bubbly-input large" placeholder="0" bind:value={px} on:input={updateFromPx} />
                        </div>
                    </div>

                    <div class="text-center my-4">
                        <div class="swap-icon">⇅</div>
                    </div>

                    <div class="mb-4">
                        <label for="rem-input" class="form-label fw-bold small text-uppercase text-muted">Root EM (REM)</label>
                        <div class="input-wrapper">
                            <input id="rem-input" type="number" class="bubbly-input large" placeholder="0" bind:value={rem} on:input={updateFromRem} />
                        </div>
                    </div>

                    <div class="info-tag text-center">
                        1 REM = {base1 || '16'}px
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="about" class="py-5 bg-white">
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-lg-10">
                <h2 class="fw-bold text-center mb-5" style="color: var(--brand-orange);">About the PX to REM Converter</h2>
                
                <div class="glass-card p-4 mb-5 border-0" style="background: var(--brand-orange-light);">
                    <p class="lead mb-0 text-dark" style="font-weight: 500;">The PX to REM Converter is a lightweight, privacy-first web utility designed specifically for front-end developers and designers who need fast and extremely accurate conversions between pixel (px) and rem CSS units.</p>
                </div>

                <div class="row g-4 mb-5">
                    <div class="col-md-6">
                        <div class="h-100 p-4 border rounded-4 bg-light">
                            <div class="d-flex align-items-center mb-3">
                                <div class="swap-icon me-3"><i class="bi bi-shield-check"></i></div>
                                <h4 class="fw-bold mb-0" style="font-size: 1.1rem; color: #222;">Privacy-First</h4>
                            </div>
                            <p class="text-muted small mb-0">Unlike traditional converters that rely on server processing or complex setups, this tool runs entirely in your browser. Every calculation happens locally on your device, ensuring complete data privacy and instant performance. There is no tracking, no analytics, and no data ever leaves your computer.</p>
                        </div>
                    </div>
                    <div class="col-md-6">
                        <div class="h-100 p-4 border rounded-4 bg-light">
                            <div class="d-flex align-items-center mb-3">
                                <div class="swap-icon me-3"><i class="bi bi-person-check"></i></div>
                                <h4 class="fw-bold mb-0" style="font-size: 1.1rem; color: #222;">Accessibility Ready</h4>
                            </div>
                            <p class="text-muted small mb-0">Built to support modern responsive web design and accessibility best practices, the converter addresses one of the most common challenges in CSS development: translating fixed pixel values into scalable rem units. Rem units are relative to the root font size, allowing interfaces to adapt gracefully when users adjust their browser font settings. This makes designs more inclusive and compliant with accessibility standards such as WCAG.</p>
                        </div>
                    </div>
                </div>

                <div class="px-3">
                    <p class="mb-4">The tool features true live bidirectional conversion. As you type in the PX field, the REM value updates instantly. Type in the REM field, and the PX value appears immediately. You can also customize the base font size (default is 16px, the standard in most browsers) and see both fields recalculate on the fly. All calculations use native JavaScript Number arithmetic with up to six decimal places of precision, preventing rounding errors that could affect visual consistency.</p>
                    
                    <p class="mb-4">Whether you are converting legacy pixel-based designs, building a new component library, or fine-tuning typography scales, this converter saves time and reduces mental overhead. It supports fractional values accurately, handles edge cases gracefully, and provides immediate visual feedback — making it an essential part of any modern CSS workflow.</p>
                    
                    <p class="mb-4">The converter aligns with current web standards and best practices for responsive typography. By encouraging the use of rem units, it helps developers create interfaces that scale naturally across devices and respect individual user preferences for text size. This approach leads to cleaner, more maintainable code and better overall user experiences.</p>
                </div>
                
                <div class="text-center mt-5 py-3 border-top">
                    <p class="mb-0 fs-5"><strong style="color: var(--brand-orange);">Fast. Accurate. Private.</strong> That is the core promise of the PX to REM Converter.</p>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="how-to-use" class="py-5" style="background: #fffcf9;">
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-lg-10">
                <h2 class="fw-bold text-center mb-4" style="color: var(--brand-orange);">How to Use the PX to REM Converter</h2>
                
                <p class="text-center lead text-muted mb-5">Using the PX to REM Converter is straightforward and requires no setup. The interface is clean and focused, allowing you to start converting immediately.</p>
                
                <div class="row g-4 mb-5">
                    <div class="col-md-4">
                        <div class="p-4 bg-white rounded-4 border h-100 text-center">
                            <span class="badge rounded-pill px-3 py-2 mb-3" style="background: var(--brand-orange-light); color: var(--brand-orange);">Step 1</span>
                            <h3 class="fw-bold h6 mb-3">Set Your Base Font Size</h3>
                            <p class="text-muted small mb-0">Begin by entering the base font size in pixels. Most projects use the browser default of 16px, but you can change this value at any time. The converter supports decimal values for maximum flexibility. Changing the base instantly recalculates any existing PX or REM values in the fields.</p>
                        </div>
                    </div>
                    
                    <div class="col-md-4">
                        <div class="p-4 bg-white rounded-4 border h-100 text-center">
                            <span class="badge rounded-pill px-3 py-2 mb-3" style="background: var(--brand-orange-light); color: var(--brand-orange);">Step 2</span>
                            <h3 class="fw-bold h6 mb-3">Enter Your Value</h3>
                            <p class="text-muted small mb-0">Type a number into either the Pixels (px) field or the Root EM (rem) field. As soon as you start typing, the opposite field updates in real time. This live bidirectional conversion means you can work in whichever direction is more convenient for your current task.</p>
                        </div>
                    </div>
                    
                    <div class="col-md-4">
                        <div class="p-4 bg-white rounded-4 border h-100 text-center">
                            <span class="badge rounded-pill px-3 py-2 mb-3" style="background: var(--brand-orange-light); color: var(--brand-orange);">Step 3</span>
                            <h3 class="fw-bold h6 mb-3">Review and Copy</h3>
                            <p class="text-muted small mb-0">The result appears with up to six decimal places for high precision. You can copy the value directly from the input field and paste it into your CSS. Because the tool is client-side, you can use it offline once the page has loaded.</p>
                        </div>
                    </div>
                </div>
                
                <div class="px-3">
                    <p class="mb-4">For best results, keep the converter open in a separate tab while writing CSS. Adjust pixel values from design mockups and instantly see the corresponding rem equivalents. Experiment with different base sizes to understand how your design will behave for users who prefer larger or smaller text.</p>
                    
                    <p class="mb-4">The converter handles empty fields and invalid inputs gracefully by clearing the opposite field, keeping the interface clean. You can switch freely between PX and REM input without losing accuracy or having to reset anything.</p>
                    
                    <p class="mb-4">Many users find it helpful to convert entire sets of values at once — headings, body text, spacing, and component sizes — to maintain visual rhythm across their projects. The instant feedback encourages rapid iteration and helps develop an intuitive understanding of relative units.</p>
                </div>
                
                <p class="text-center mt-5 fs-5"><strong style="color: var(--brand-orange);">Start converting now — no registration, no installation, no data collection.</strong></p>
            </div>
        </div>
    </div>
</section>

<section id="faq" class="py-5 bg-white">
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-lg-10">
                <h2 class="fw-bold text-center mb-5" style="color: var(--brand-orange);">Frequently Asked Questions</h2>
                
                <div class="accordion custom-accordion" id="faqAccordion">
                   
                    <div class="accordion-item mb-3 border-0">
                        <h3 class="accordion-header">
                            <button class="accordion-button rounded-3" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">Why should I use rem instead of px?</button>
                        </h3>
                        <div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
                            <div class="accordion-body bg-light rounded-bottom-3">Rem units are relative to the root font size, making them accessible and scalable. Unlike fixed pixels, rem respects user font preferences and improves responsive design. This converter makes switching to rem effortless.</div>
                        </div>
                    </div>
                    
                    <div class="accordion-item mb-3 border-0">
                        <h3 class="accordion-header">
                            <button class="accordion-button collapsed rounded-3" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">How accurate are the conversions?</button>
                        </h3>
                        <div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                            <div class="accordion-body bg-light rounded-bottom-3">All calculations use native JavaScript Number with IEEE 754 double-precision. Results are shown with up to six decimal places, ensuring high precision without premature rounding.</div>
                        </div>
                    </div>
                    
                    <div class="accordion-item mb-3 border-0">
                        <h3 class="accordion-header">
                            <button class="accordion-button collapsed rounded-3" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">Is my data private?</button>
                        </h3>
                        <div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                            <div class="accordion-body bg-light rounded-bottom-3">Yes. The tool is 100% client-side and stateless. No data is sent to any server, no tracking occurs, and nothing is stored permanently.</div>
                        </div>
                    </div>
                    
                    <div class="accordion-item mb-3 border-0">
                        <h3 class="accordion-header">
                            <button class="accordion-button collapsed rounded-3" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">Can I change the base font size?</button>
                        </h3>
                        <div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                            <div class="accordion-body bg-light rounded-bottom-3">Absolutely. Enter any base value (default is 16px). The converter recalculates both fields instantly whenever you change the base.</div>
                        </div>
                    </div>
                    
                    <div class="accordion-item mb-3 border-0">
                        <h3 class="accordion-header">
                            <button class="accordion-button collapsed rounded-3" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">Does it work offline?</button>
                        </h3>
                        <div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                            <div class="accordion-body bg-light rounded-bottom-3">Yes. Once the page loads, the converter works completely offline because all logic runs in your browser.</div>
                        </div>
                    </div>
                    
                </div>
                
                <p class="text-center mt-5 text-muted">For more detailed guides on responsive typography, base font size strategies, and common rem pitfalls, explore our <a href="{base}/blog" class="text-decoration-underline" style="color: var(--brand-orange);">Blog section</a>.</p>
            </div>
        </div>
    </div>
</section>

<style>
    .bubbly-input {
        width: 100%;
        border: 2px solid #eee;
        border-radius: 1rem;
        padding: 0.8rem 1rem;
        text-align: center;
        font-weight: 600;
        transition: all 0.3s ease;
        outline: none;
    }
    .bubbly-input:focus {
        border-color: var(--brand-orange);
        box-shadow: 0 0 0 4px var(--brand-orange-light);
    }
    .bubbly-input.large {
        font-size: 1.5rem;
        padding: 1rem;
    }

    .swap-icon {
        width: 45px;
        height: 45px;
        background: var(--brand-orange-light);
        color: var(--brand-orange);
        border-radius: 50%;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        font-size: 1.25rem;
        font-weight: bold;
    }

    .info-tag {
        background: #f8f9fa;
        padding: 8px;
        border-radius: 50px;
        font-size: 0.8rem;
        font-weight: 600;
        color: #999;
    }

    /* Custom Accordion Styles for Orange Theme */
    .custom-accordion .accordion-button {
        font-weight: 600;
        color: #333;
        background: #fffcf9;
        border: 1px solid #eee;
        box-shadow: none;
    }
    
    .custom-accordion .accordion-button:not(.collapsed) {
        color: var(--brand-orange);
        background: var(--brand-orange-light);
        border-color: var(--glass-border);
    }
    
    .custom-accordion .accordion-button:focus {
        box-shadow: 0 0 0 4px var(--brand-orange-light);
        border-color: var(--brand-orange);
    }
    
    .custom-accordion .accordion-button::after {
        filter: sepia(100%) hue-rotate(330deg) saturate(300%); /* Turns default arrow orange */
    }

    .custom-accordion .accordion-body {
        line-height: 1.7;
        color: #555;
        border: 1px solid #eee;
        border-top: 0;
    }
</style>