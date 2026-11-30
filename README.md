# Sample Portfolio

A personal portfolio landing page built with HTML and CSS to highlight practice projects and link out to their repositories, complete with custom preview images in `images/`.

## What Is Happening in This Project
- **`index.html`**: Structures a fixed top navigation bar (`#about`, `#projects`, `#contact`), an intro section (`#about`), a 2-column project grid (`#projects`) linking to separate practice repositories, a contact/social bar (`#contact`) with Font Awesome icons, and a footer.
- **`styles.css`**: Styles the fixed navigation bar, hero/section styling, 2-column `.projects-container` grid, card hover lift (`.project-tile:hover`), contact links, and footer layout.
- **`images/`**: Stores custom preview images (`gazeti.png`, `piano.png`, `cat.png`, `price.png`) paired with project cards for *A sample Magazine*, *A Piano*, *Cat Painting*, and *Subscription Page*.

## What I'm Practicing
- Structuring multi-section landing pages and linking project cards to individual GitHub repositories
- Using CSS Grid (`grid-template-columns: repeat(2, 1fr)`) for project cards and Flexbox for navigation, contact links, and the footer
- Creating visual polish with custom card assets, hover transitions (`transform: translateY(-4px)`), and Font Awesome icons
- Adjusting layout properties over time (such as the note in `styles.css` changing navbar width from `100vw` to `100%`)

## What I Learned
- Custom preview images (`gazeti.png`, `piano.png`, `cat.png`, `price.png`) make a portfolio grid immediately recognizable at a glance compared to generic placeholders.
- A few things to keep an eye on as I refine this project: `#about` and `#projects` currently use `width: 100vw` (unlike `nav` which was updated to `width: 100%`), `#projects` has a fixed `height: 1100px`, `.project-tile` has `width: 250px` inside a `repeat(2, 1fr)` grid, and the third contact link has class `.twitter` while linking to Instagram (`_heismaina_`).

## Progress & Next Steps
- Built the portfolio page, added custom images under `images/`, and linked the featured repositories (`initial commit`, `60e106b`).
- Next: Add this `README.md`, set the repository **About** description and topics, and refine layout sizing/classes on a future pass.
