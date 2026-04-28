Submission Write-Up — Dynamic Multi-Category Catalog
Tools & Technologies Used
LayerTechnologyWhyUI FrameworkReact 18Component-based architecture, reusable UIState ManagementRedux Toolkit (RTK)Centralized state for filtering, search, navigationBuild ToolVite 5Fast dev server, optimized production buildsStylingCSS Modules + CSS VariablesScoped styles, no class name conflictsDeploymentVercelZero-config hosting for Vite/React appsVersion ControlGit + GitHubSource control and deployment trigger

Time Taken
Total: ~3 hours

Architecture & Redux slice design — 20 mins
Component structure & Redux wiring — 40 mins
UI design, animations, responsive layout — 90 mins
Testing, edge cases, deployment — 30 mins


Approach & Implementation Idea
State-driven navigation — Instead of using React Router, I used Redux state to handle page transitions. When selectedItem is null, the Home page renders. When a user clicks a card, selectedItem is set in the store and the Detail page renders. This keeps the app simple with no URL routing overhead.
Dynamic rendering — The Detail page never hardcodes any field names. It simply iterates over item.itemprops[] and renders every label-value pair it finds. This means the same component works correctly for Cars (RPM, Engine), Phones (Battery, Screen Size), or any future category added to the JSON.
Redux selectors — All filtering logic (by category + search query) lives in catalogSlice.js as memoized selectors (selectFilteredItems, selectItemsByCategory). Components stay clean and just read from the store.
Design — Dark editorial theme with per-category accent colors (orange for Cars, yellow for Bikes, cyan for Phones, purple for Computers) to help users visually distinguish categories at a glance.
npm install
npm run dev
