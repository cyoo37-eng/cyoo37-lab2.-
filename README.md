# Chae Won's Wiki Website

This is my personal wiki website created for GEOG 328 Lab 2 at the University of Washington. The website converts my Lab 1 markdown wiki page into a fully functional, responsive website.

## About This Project

This website showcases information about me, my education background in Geography Data Science, my interests and hobbies, and how to contact me. It features a responsive navigation bar and multiple customized styles to create an engaging user experience.

## Features

- **Responsive Navigation Bar**: Mobile-friendly navigation with hamburger menu
- **Multiple Pages**: Home, About Me, Interests, and Contact pages
- **Customized Styles**:
  1. Info Cards - Visual cards for displaying education interests
  2. Stats Counter - Animated statistics counter
  3. Accordion - Collapsible sections for useful resources
  4. Activity Cards - Numbered cards for favorite activities
  5. Information Table - Organized table displaying hobbies
- **Multimedia Elements**: Images with captions
- **Smooth Animations**: Fade-in effects and smooth scrolling
- **Clean File Structure**: Organized folders for CSS, JavaScript, and images

## File Structure

```
[repository-name]
    │   index.html
    │   about.html
    │   interests.html
    │   contact.html
    │   README.md
    ├─css
    │       main.css
    ├─img
    │       molly-tea.jpg
    └─js
            main.js
```

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- Responsive Design
- CSS Grid & Flexbox

## Color Scheme

- Primary Color: #2c5f8d (Blue)
- Secondary Color: #3d7cb5 (Light Blue)
- Accent Color: #f39c12 (Orange)

## How to Use

1. Clone this repository to your local machine
2. Open `index.html` in your web browser
3. Navigate through the different pages using the navigation bar
4. Try resizing your browser window to see the responsive design in action

## GitHub Pages Deployment

This website is deployed using GitHub Pages and can be accessed at:
```
http://[your-github-username].github.io/[repository-name]/index.html
```

### Steps to Enable GitHub Pages:

1. Go to your repository on GitHub
2. Click on "Settings"
3. Scroll down to "Pages" section
4. Under "Source", select the main branch
5. Click "Save"
6. Your site will be published at the URL shown

## Customization Tips

### Changing Navigation Colors
In `css/main.css`, look for the navigation section (around line 20) and modify:
- `.navbar` - Main navigation background color
- `.nav-link:hover` - Hover state color
- `.nav-link.active` - Active page color

### Adjusting Responsive Breakpoint
In `css/main.css`, find the `@media screen and (max-width: 850px)` rule and adjust the `850px` value to change when the mobile menu appears.

### Adding More Pages
1. Create a new HTML file (e.g., `new-page.html`)
2. Copy the structure from an existing page
3. Add a new navigation link in all HTML files
4. Update the active class accordingly

## Contact

**Email**: cyoo37@uw.edu

**University**: University of Washington

**Program**: Geography Data Science

## Acknowledgments

- Created for GEOG 328 Web GIS Course
- Lab 2: Building Responsive Websites
- University of Washington Geography Department

---

*Last updated: October 2025*
