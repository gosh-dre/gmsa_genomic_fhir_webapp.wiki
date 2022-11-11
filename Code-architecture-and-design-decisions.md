This page will first describe the overall architecture of the React application. Then we will explain our design decisions for some of the core features of the app.

# 1. Architecture

## Code entrypoint

All custom react typescript code exists within the `/src` directory and the entry point for the application is `index.tsx` where our main `App` component is rendered.

`App.tsx` declares the main routing for the app. This tells the application how and when to render the top-level pages and components. Inspecting the imports declared in `App.tsx` will reveal the overall project structure, components, and sub-components.

---

## Core project folder structure

This codebase follows a typical folder structure for a React project. A main `pages` folder contains the core files that represent pages you can navigate to in the running app. These main pages are built from individual React component files in the `components` folder. A number of other utility files and folders offer various bits of functionality in support of the main pages and components.

```
src
├── code_systems
├── components
├── fhir
├── pages
└── utils
```

| Component    | Purpose                                                                                                           |
| ------------ | ----------------------------------------------------------------------------------------------------------------- |
| code_systems | Functions to interact with interoperability coding systems, and statically defined sets of codes that can be used |
| components   | Contains React components that are the individual building blocks that form the main application                  |
| fhir         | Functions that interact with the FHIR API resources and endpoints                                                 |
| pages        | Main React parent components that represent pages you can navigate to in the running app                          |
| utils        | Utility files that offer other functionality                                                                      |

---

## Pages

Pages you can navigate to in the running app exist as React files within the `/pages` folder. Within each page file you will find the entrypoint for that page rendered as a React component. Inspecting these page components will reveal a number of subcomponents that make up the overall structure and logic of each page.

The core pages that make up the application:

```
src
├── code_systems
├── components
├── fhir
├── pages
│   ├── NewReport.tsx
│   └── Results.tsx
└── utils
```

| Page          | Purpose                                                                                   |
| ------------- | ----------------------------------------------------------------------------------------- |
| NewReport.tsx | Renders the main form component where users enter patient data and submit to the fhir api |
| Results.tsx   | A table that suggests the necessity for cascade testing                                   |

---

## Components

Components are what make up the individual building blocks of each core page. They tell each page what content to render (the structure) and how to render it (the logic).

Each core component folder contains a number of individual component files. This keeps each file lean and gives each one a specific purpose.

```
src
├── code_systems
├── components
│   ├── fhir
│   ├── layout
│   ├── reports
│   ├── results-list
│   └── UI
├── fhir
├── pages
└── utils
```

| Component folder | Purpose                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| fhir             | Contains a fhir Authoriser and React context for providing auth status across the entire application |
| layout           | Provides a consistent general layout and set of styles that persist across the entire application    |
| reports          | Components for the main form entry page where users input patient data and submit to the fhir api    |
| results-list     | Components for the main table page that suggests the necessity for cascade testing                   |
| UI               | General UI components (buttons, modals, drop-downs etc.)                                             |

---

# 2. Design decisions
