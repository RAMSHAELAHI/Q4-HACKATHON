# Development Plan: Physical AI Book in Docusaurus

## 1. Objective
To establish a clear development roadmap for building the "Physical AI Book" using Docusaurus, covering project setup, content development, and file structure best practices, aligning with the project constitution and specification.

## 2. Technical Context
- **Book Specification:** The detailed structure, content guidelines, and Docusaurus-specific requirements are outlined in `specs/physical-ai-book/spec.md`.
- **Project Constitution:** The overarching vision, core principles (Hands-on Learning, Clarity and Accessibility, Community and Collaboration), success criteria, constraints (Target Audience: beginners to intermediate, Tech Stack: Docusaurus), stakeholders, and brand voice are defined in `.specify/memory/constitution.md`.

## 3. Constitution Check
- **Hands-on Learning:** The plan will prioritize setting up Docusaurus for easy integration of code examples and hands-on projects.
- **Clarity and Accessibility:** The Docusaurus setup will aim for a clean, readable interface. Content development phases will include review for clarity.
- **Community and Collaboration:** Docusaurus features like commenting or contribution guidelines can be considered in the setup.
- **Target Audience:** The Docusaurus configuration will be user-friendly for the target audience.
- **Docusaurus Tech Stack:** The plan is entirely based on Docusaurus.

## 4. Docusaurus Setup

### 4.1. Project Initialization
- **Step 1: Install Docusaurus CLI:**
  ```bash
  npm install -g @docusaurus/cli
  ```
- **Step 2: Initialize a new Docusaurus project:**
  ```bash
  npx docusaurus init physical-ai-book classic
  ```
  - This will create a new directory `physical-ai-book` with a basic Docusaurus project structure.

### 4.2. Basic Configuration (`docusaurus.config.js`)
- **Step 1: Update Project Metadata:**
  - `title`: "Physical AI Book"
  - `tagline`: "Your Hands-on Guide to Building Intelligent Physical Systems"
  - `url`: `https://your-domain.com` (replace with actual deployment URL)
  - `baseUrl`: `/
- **Step 2: Configure Navbar:**
  - Add links for Home, Chapters, etc.
- **Step 3: Configure Footer:**
  - Add relevant links (e.g., GitHub repo, community forum).
- **Step 4: Configure Docs Plugin:**
  - Ensure `routeBasePath: '/'` for a single-version book directly at the root.
  - Set `sidebarPath: require.resolve('./sidebars.js')`.

### 4.3. Sidebar Configuration (`sidebars.js`)
- **Step 1: Implement Chapter and Lesson Structure:**
  - Use the example provided in `specs/physical-ai-book/spec.md` for `sidebars.js` to create categories for each chapter and list individual lessons within them.
  - Ensure `id`s in `sidebars.js` match the `id`s in the markdown frontmatter.

## 5. Content Development Phases

### 5.1. Phase 1: Outline and Draft
- **Task 1.1: Detailed Chapter Outlines:** Expand on the high-level chapter themes from `spec.md` to create detailed outlines for each of the three chapters.
- **Task 1.2: Lesson Drafting (Iterative):**
  - For each of the 18 lessons (3 chapters * 6 lessons), draft content following the "Standardized Lesson Format" from `spec.md` (Introduction, Key Concepts, Examples/Hands-on Activities, Summary, Optional Exercises/References).
  - Prioritize "Hands-on Activities" as per the constitution.
  - Use markdown frontmatter as specified in `spec.md`.

### 5.2. Phase 2: Technical Review and Refinement
- **Task 2.1: Technical Accuracy Review:** Subject each lesson to a technical review by experts to ensure accuracy of concepts, code examples, and project instructions.
- **Task 2.2: Clarity and Accessibility Review:** Review content for clarity, conciseness, and accessibility, ensuring it meets the "Clarity and Accessibility" principle for beginners to intermediate learners.
- **Task 2.3: Hands-on Project Testing:** Thoroughly test all code examples and hands-on activities to confirm they are functional and achieve stated outcomes.

### 5.3. Phase 3: Editing, Proofreading, and Finalization
- **Task 3.1: Copyediting and Proofreading:** Perform a comprehensive copyedit and proofread of all content to correct grammar, spelling, and stylistic inconsistencies.
- **Task 3.2: Docusaurus Integration QA:** Verify that all markdown files are correctly rendered in Docusaurus, frontmatter is properly parsed, and sidebar navigation functions as expected.
- **Task 3.3: Final Approval:** Obtain final approval on all content and Docusaurus configuration before publishing.

## 6. File Structure (within Docusaurus project)

### 6.1. Root Level
```
physical-ai-book/
├── docusaurus.config.js
├── sidebars.js
├── src/ # Custom components, CSS, etc.
├── static/ # Static assets (images, files)
└── docs/ # All book content
```

### 6.2. Docs Directory
- The `docs` directory will house all the markdown files for the book's chapters and lessons, following the structure detailed in `specs/physical-ai-book/spec.md`.
```
docs/
├── chapter1/
│   ├── lesson1.1.md
│   ├── lesson1.2.md
│   └── ...
│   └── lesson1.6.md
├── chapter2/
│   ├── lesson2.1.md
│   └── ...
│   └── lesson2.6.md
└── chapter3/
    ├── lesson3.1.md
    └── ...
    └── lesson3.6.md
```

## 7. Next Steps
- Present this development plan to the user for review and approval.
- Upon approval, proceed with task creation and implementation.
