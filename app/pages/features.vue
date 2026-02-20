<template>
  <div class="page-content">
    <h1>Features</h1>

    <p>Discover the powerful features of this demo website.</p>

    <h2>Core Features</h2>

    <h3>🎯 Easy Navigation</h3>

    <p>Smooth page transitions and intuitive navigation make browsing a pleasure. The header navigation adapts to show your current location.</p>

    <h3>📱 Fully Responsive</h3>

    <p>The website looks great on all devices - from mobile phones to large desktop screens. The layout automatically adjusts to provide the best experience.</p>

    <h3>⚡ Fast Performance</h3>

    <p>Built with Nuxt.js, this site delivers optimal performance with:</p>
    <ul>
      <li>Server-side rendering</li>
      <li>Automatic code splitting</li>
      <li>Optimized asset loading</li>
    </ul>

    <h3>🎨 Beautiful Design</h3>

    <p>Modern UI elements including:</p>
    <ul>
      <li>Gradient backgrounds</li>
      <li>Smooth animations</li>
      <li>Card-based layouts</li>
      <li>Clean typography</li>
    </ul>

    <h2>Interactive Components</h2>

    <h3>Counter Component</h3>

    <p>Try the interactive counter - it demonstrates Vue reactivity:</p>

    <Counter />

    <h3>Alert Component</h3>

    <p>Customizable alert messages with different colors:</p>

    <Alert color="blue">
      This is a blue alert!
    </Alert>

    <Alert color="green">
      This is a green alert!
    </Alert>

    <Alert color="orange">
      This is an orange alert!
    </Alert>

    <h2>Content Management</h2>

    <p>All content is managed through Vue components, making it easy to:</p>
    <ul>
      <li>Add new pages</li>
      <li>Update existing content</li>
      <li>Embed Vue components</li>
      <li>Maintain consistency</li>
    </ul>

    <h2>Getting Started</h2>

    <p>Ready to customize? Here's what you can do:</p>

    <ol>
      <li><strong>Edit Content</strong> - Modify Vue files in the <code>app/pages/</code> directory</li>
      <li><strong>Add Pages</strong> - Create new <code>.vue</code> files for additional pages</li>
      <li><strong>Customize Styles</strong> - Update CSS in <code>app/app.vue</code> or component files</li>
      <li><strong>Add Components</strong> - Create new Vue components in <code>app/components/</code></li>
    </ol>

    <p>
      <NuxtLink to="/">← Back to Home</NuxtLink>
    </p>
  </div>
</template>

<style scoped>
.page-content {
  max-width: 800px;
  margin: 0 auto;
}
</style>
