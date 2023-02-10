# Schemer – A tool for Fiction writers
## Project Description
Build a website that helps authors of Fiction novels organize their plots, characters, and settings. 

![image](https://user-images.githubusercontent.com/77473043/212197406-0bc0688d-2268-442e-b0f2-0cf36e222ef4.png)

A quick mockup for the visual learners in the audience.

## Project Requirements

### Overall Requirements

#### General
- Hitting the URL from the browser returns the website

#### The story
- User has a story, made up of a dynamic number of chapters. 
- Chapters can be named and have a short description. 
- A chapter contains text that can be edited and saved.
- A chapter contains a list of entities that are mentioned within the chapter. These entities will be displayed alongside the text editor for quick reference.

#### Entity Categories
- There are categories of entities (characters, settings, concepts, etc.) 
- We supply the required categories of “characters” and “settings”. User can add or delete their own categories. Dynamic number of categories (2+)

#### Entities / Bios
- User has a collection of entities (characters, settings, concepts, etc.) 
- An entity has 
    - Name (Luke Skywalker, Death Star, etc.)
    - Image
    - Short description (sentence or two). This is what shows up in the mini bio.
    - Long description (paragraphs). Detailed backstory, motivations, etc. Up to the user what to put here
    - Entity Category (Character, Setting, Concept, Theme, etc.)
    - Aliases (“Albus”, “Dumbledore”, “headmaster”, “old sorcerer”).
- The entire Bio/Wiki on an entity can be viewed and edited from the entity’s “Full Bio” page.
- Users can see the list of all their entities on the initial “Bios” page. Clicking on a specific entity navigates to their full bio page.
- Users can edit, add, or delete entities.

#### Account / Login
- Anyone can create an account
- User can log in and log out once they have registered
- User can create one story (for now)

### Pages
- Login/Register page
- Home / Text Editor Page
- Left sidebar
    - Display Chapters
    - Option to add or delete chapters (verification on deleting chapters with text)
- Text Editor (center)
    - Button to save text changes (auto save would be cool, but let’s do manual save first)
- Right sidebar
    - Column of relevant entities for that chapter
    - Selected short- bio with link to full bio
    - Maybe the selected short- bio slides in from the side when a short bio is selected?
- Bios Page
    - At first, list all Entities by Category with their short descriptions
    - When entity is selected, full Bio page is brought up
    - Full Bio page has input fields for name, image, and descriptions.
    - Save changes button.

### Demonstration 1 Features:
- Login / New User
- Front- end of the website works with dummy data that does not persist after refreshing
- Creating text for the story
- Creating entities (characters, settings…)
- Minimal UX designs implemented

### Demonstration 2 Features:
- Hook up front end and back end
- User data persists
- Entities can be created, edited, deleted
- Quick links from mini- bios to bio pages work
- Full UX design implemented

### Demonstration 3
- All interactions between client and server are functional
- Login/logout
- Edit text of the story
- Edit entities
- Backend successfully returns entity list relevant per chapter

### More Features
- We can work on these once we finish the MVP. We will not work on these until the MVP features are complete, but we should consider scaling to these as we develop.
- Quick dictionary / thesaurus
- Entity analysis (how often do they appear in the text)
- Timeline
- Paged text editor (FE)
