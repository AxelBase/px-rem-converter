<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';
    
    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;
    
    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }
    
    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="sticky-top header-wrapper">
    <nav class="container custom-navbar d-flex justify-content-between align-items-center py-2 px-4 mt-3">
        <div class="d-flex align-items-center gap-3">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img me-2" />
                <span class="brand-name">AxelBase</span>
            </a>
 
            <div class="position-relative ms-2" use:clickOutside on:click_outside={closeDropdown}>
                <button class="bmac-trigger" on:click={toggleDropdown}>
                    <i class="bi bi-cup-hot-fill me-1"></i> Buy me a coffee
                </button>
 
                {#if isDropdownOpen}
                    <div class="bmac-dropdown" transition:fly={{ y: -10, duration: 300 }}>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank">
                            <span class="amount">$3</span> Friendly Support
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank">
                            <span class="amount">$5</span> Great Help
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank">
                            <span class="amount">$10</span> Amazing Work
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" class="divider">
                            Custom Amount
                        </a>
                        <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase" class="crypto">
                            <i class="bi bi-currency-bitcoin me-1"></i> Buy via Bitcoin
                        </a>
                    </div>
                {/if}
            </div>
        </div>
 
        <ul class="d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
            <li><a class="nav-link-custom" href="{base}/">Home</a></li>
            <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
            <li><a class="nav-link-custom" href="{base}/#how-to-use">How to use</a></li>
            <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
            <li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
        </ul>
    </nav>
</header>
 
<main>
    <slot />
</main>
 
<footer class="footer-wrapper">
    <div class="container custom-footer d-flex flex-column flex-md-row justify-content-between align-items-center py-2 px-4 mb-3">
        <p class="m-0">© {currentYear} AxelBase PX to REM Converter</p>
        <div class="d-flex gap-4">
            <a href="{base}/privacy" class="footer-link">Privacy</a>
            <a href="{base}/terms" class="footer-link">Terms</a>
        </div>
    </div>
</footer>
 
<style>
    /* Custom Header Wrapper to allow absolute centering & padding */
    .header-wrapper {
        z-index: 1050;
        display: flex;
        justify-content: center;
        width: 100%;
        background: transparent;
    }

    .custom-navbar {
        background: rgba(255, 255, 255, 0.8);
        backdrop-filter: blur(15px);
        -webkit-backdrop-filter: blur(15px);
        border: 2px solid var(--glass-border);
        border-radius: 50px; /* Bubbly shape */
        box-shadow: 0 10px 30px rgba(236, 124, 38, 0.08);
        width: 95%;
        max-width: 1200px;
        transition: all 0.3s ease;
    }
    
    .logo-img { 
        height: 32px; 
        transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); 
    }
    .logo-img:hover { transform: rotate(20deg) scale(1.1); }
    
    .brand-name {
        color: var(--brand-orange);
        font-weight: 700;
        font-size: 1.3rem;
        letter-spacing: -0.5px;
    }
 
    .bmac-trigger {
        background: var(--brand-orange);
        color: white;
        border: none;
        padding: 8px 18px;
        border-radius: 50px;
        font-size: 0.85rem;
        font-weight: 600;
        display: inline-flex;
        align-items: center;
        transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    .bmac-trigger:hover {
        transform: scale(1.05) translateY(-2px);
        box-shadow: 0 5px 15px rgba(236, 124, 38, 0.3);
        background: var(--brand-orange-hover);
    }
 
    .bmac-dropdown {
        position: absolute;
        top: 130%;
        left: 0;
        width: 240px;
        background: white;
        border-radius: 1.5rem; /* Rounder edges */
        box-shadow: 0 15px 35px rgba(0,0,0,0.1);
        border: 2px solid var(--glass-border);
        overflow: hidden;
        z-index: 1100;
    }
 
    .bmac-dropdown a {
        display: block;
        padding: 12px 20px;
        color: #444;
        text-decoration: none !important;
        font-size: 0.9rem;
        transition: background 0.2s, color 0.2s;
    }
    .bmac-dropdown a:hover { 
        background: var(--brand-orange-light);
        color: var(--brand-orange); 
    }
    .bmac-dropdown .amount { font-weight: 700; color: var(--brand-orange); margin-right: 8px; }
    
    .bmac-dropdown .divider { 
        border-top: 1px solid #f1f1f1; 
        text-align: center; 
        font-weight: 600; 
        color: #555;
    }
    .bmac-dropdown .crypto { 
        background: #fafafa; 
        text-align: center; 
        font-weight: 600; 
        font-size: 0.85rem; 
        color: #666;
    }
    .bmac-dropdown .crypto:hover {
        background: #f1f1f1;
        color: #111;
    }
 
    .nav-link-custom {
        color: #4b5563;
        text-decoration: none !important;
        font-weight: 600;
        font-size: 0.95rem;
        transition: color 0.2s ease, transform 0.2s ease;
        display: inline-block;
    }
    .nav-link-custom:hover { 
        color: var(--brand-orange);
        transform: translateY(-1px);
    }
 
    /* Custom Footer Wrapper to float it at the bottom */
    .footer-wrapper {
        position: relative;
        bottom: 0;
        left: 0;
        width: 100%;
        display: flex;
        justify-content: center;
        z-index: 1050;
        background: transparent;
        pointer-events: none; /* Allows user to scroll or click things behind the wrapper empty space */
    }

    .custom-footer {
        background: rgba(255, 255, 255, 0.85);
        backdrop-filter: blur(15px);
        -webkit-backdrop-filter: blur(15px);
        border: 2px solid var(--glass-border);
        border-radius: 50px; /* Bubbly shape */
        width: 100%;
        font-size: 0.85rem;
        color: #666;
        box-shadow: 0 -5px 25px rgba(0, 0, 0, 0.03), 0 10px 20px rgba(236, 124, 38, 0.05);
        pointer-events: auto; /* Re-enables clicks for footer contents */
        position: relative;
    }
    
    .footer-link { 
        color: #666; 
        text-decoration: none !important; 
        font-weight: 600;
        transition: color 0.2s ease; 
    }
    .footer-link:hover { color: var(--brand-orange); }
</style>