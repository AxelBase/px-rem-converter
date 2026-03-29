<script lang="ts">
  import { base } from '$app/paths';
  import { fade, fly } from 'svelte/transition';
 
  const posts = [
    {
      href: '/blog/posts/post1',
      title: 'Why Switch from PX to REM Units',
      description: 'Understand the accessibility and scalability advantages of using rem over fixed pixel values in modern web design.',
      icon: 'bi-rulers'
    },
    {
      href: '/blog/posts/post2',
      title: 'Live Bidirectional Conversion',
      description: 'Explore the real-time mechanics behind instant PX to REM and REM to PX updates as you type.',
      icon: 'bi-arrow-left-right'
    },
    {
      href: '/blog/posts/post3',
      title: 'Mastering Base Font Size',
      description: 'Learn how adjusting the root font size affects conversions and why 16px remains the reliable default.',
      icon: 'bi-type'
    },
    {
      href: '/blog/posts/post4',
      title: 'Floating-Point Precision',
      description: 'Discover why six-decimal-place accuracy matters and how native JavaScript Number ensures reliable results.',
      icon: 'bi-percent'
    },
    {
      href: '/blog/posts/post5',
      title: 'Responsive Typography Tips',
      description: 'Practical tips for converting font sizes, spacing, and layout values to create fluid interfaces.',
      icon: 'bi-phone'
    },
    {
      href: '/blog/posts/post6',
      title: 'Avoid Common REM Pitfalls',
      description: 'Avoid mistakes in handling fractional values, browser defaults, and maintaining consistent scaling.',
      icon: 'bi-exclamation-triangle'
    },
    {
      href: '/blog/posts/post7',
      title: 'Workflow Best Practices',
      description: 'Integrate precise unit conversion into your daily CSS process for better maintainability.',
      icon: 'bi-gear-wide-connected'
    }
  ];
</script>
 
<svelte:head>
  <title>Blog | PX to REM Converter Insights</title>
  <meta name="description" content="Practical guides and technical explanations on using the PX to REM Converter." />
</svelte:head>
 
<div class="blog-wrapper">
  <div class="container py-5 blog-index">
    
    <header class="blog-header text-center mb-5" in:fade={{ duration: 800 }}>
      <div class="badge rounded-pill px-3 py-2 mb-3 shadow-sm text-uppercase tracking-wider">
        Engineering Blog
      </div>
      <h1 class="display-4 fw-bold mb-3 gradient-text">
        <i class="bi bi-journal-richtext me-2"></i>PX to REM Insights
      </h1>
      <p class="subtitle lead mx-auto text-secondary">
        Technical deep-dives into modern typography, accessibility standards, and the math behind our bidirectional converter.
      </p>
    </header>
 
    <div class="posts-grid">
      {#each posts as post, i}
        <div in:fly={{ y: 20, delay: i * 100, duration: 600 }}>
          <a href="{base}{post.href}" class="card post-card glass-card h-100">
            <div class="card-body p-4 d-flex flex-column">
              
              <div class="icon-box mb-3">
                <i class="bi {post.icon}"></i>
              </div>
              
              <h2 class="post-title h5 fw-bold">{post.title}</h2>
              <p class="post-description flex-grow-1">{post.description}</p>
              
              <div class="read-more mt-auto">
                <span>Read Article</span>
                <i class="bi bi-arrow-right-short ms-1"></i>
              </div>
              
            </div>
          </a>
        </div>
      {/each}
    </div>
    
  </div>
</div>
 
<style>
  .blog-wrapper {
    min-height: 100vh;
    font-family: 'Poppins', sans-serif;
  }
 
  .blog-header .badge {
    background: var(--brand-orange-light);
    font-size: 0.75rem;
    letter-spacing: 1px;
    color: var(--brand-orange);
    border: 1px solid var(--glass-border) !important;
  }

  .gradient-text {
    background: linear-gradient(135deg, var(--brand-orange) 0%, #a64c09 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .subtitle {
    max-width: 680px;
    color: #555 !important;
    font-size: 1.1rem;
  }
 
  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }
 
  /* Enhancing your global .glass-card slightly for this grid */
  .post-card {
    text-decoration: none !important;
    display: flex;
    flex-direction: column;
  }
 
  .icon-box {
    width: 48px;
    height: 48px;
    background: var(--brand-orange-light);
    color: var(--brand-orange);
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 12px;
    font-size: 1.35rem;
    transition: all 0.3s ease;
  }
 
  /* Hover effects strictly isolated to the card's child elements */
  .post-card:hover .icon-box {
    background: var(--brand-orange);
    color: white;
    transform: rotate(-5deg) scale(1.05);
  }
 
  .post-title {
    color: #222;
    line-height: 1.4;
    margin-bottom: 0.5rem;
    transition: color 0.3s ease;
  }

  .post-card:hover .post-title {
    color: var(--brand-orange-hover);
  }
 
  .post-description {
    font-size: 0.95rem;
    color: #666;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }
 
  .read-more {
    font-weight: 600;
    font-size: 0.9rem;
    color: var(--brand-orange);
    display: flex;
    align-items: center;
    gap: 2px;
    transition: all 0.3s ease;
  }

  .bi-arrow-right-short {
    font-size: 1.25rem;
    transition: transform 0.3s ease;
  }
 
  .post-card:hover .bi-arrow-right-short {
    transform: translateX(4px);
  }
</style>