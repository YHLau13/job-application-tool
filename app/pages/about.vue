<template>
  <div class="page-content">
    <h1>About This Demo</h1>

    <p>This is a demonstration website showcasing modern web development practices.</p>

    <h2>Technology Stack</h2>

    <ul>
      <li><strong>Nuxt.js 4</strong> - The Vue.js framework for production</li>
      <li><strong>Vue 3</strong> - Progressive JavaScript framework</li>
      <li><strong>TypeScript</strong> - Type-safe JavaScript</li>
    </ul>

    <h2>Purpose</h2>

    <p>This demo website serves as a template for creating beautiful, modern web applications with:</p>

    <ul>
      <li>Clean, maintainable code structure</li>
      <li>Responsive design principles</li>
      <li>Component-based architecture</li>
      <li>Vue component capabilities</li>
    </ul>

    <h2>Features Demonstrated</h2>

    <ol>
      <li><strong>Navigation</strong> - Smooth page transitions and active link highlighting</li>
      <li><strong>Layout System</strong> - Consistent header and footer across pages</li>
      <li><strong>Component Rendering</strong> - Vue components with props and slots</li>
      <li><strong>Styling</strong> - Modern CSS with gradients, shadows, and animations</li>
    </ol>

    <h2>Customization</h2>

    <p>Feel free to customize this demo to fit your needs:</p>

    <ul>
      <li>Modify Vue components in the <code>app/pages/</code> directory</li>
      <li>Update styles in <code>app/app.vue</code> and component files</li>
      <li>Add new pages by creating Vue files in <code>app/pages/</code></li>
      <li>Create new components in <code>app/components/</code></li>
    </ul>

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
