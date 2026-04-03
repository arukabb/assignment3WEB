# Assignment #3 Defense Notes

## Short Introduction

My project is a webpage for Assignment 3 about advanced CSS. In this work, I used Flexbox for the
navigation bar, the card row, and the content inside project cards. I used CSS Grid for the page
layout with named areas, for the image gallery, and for the portfolio section structure.

## How To Start Your Defense

You can begin with this:

> For Assignment 3, I created a webpage that demonstrates Flexbox and CSS Grid. First, I made a
> navigation bar and a row of cards with Flexbox. Then I built a page layout with grid areas and a
> gallery of nine images with CSS Grid. Finally, I combined both methods in a portfolio page.

## Important Things To Mention

- Flexbox is best for one-dimensional layout, which means a row or a column.
- CSS Grid is best for two-dimensional layout, which means rows and columns together.
- `justify-content` aligns items on the main axis.
- `align-items` aligns items on the cross axis.
- `gap` creates space between items.
- `grid-template-columns` defines the number and size of columns.
- `grid-template-rows` defines the rows.
- `grid-template-areas` helps place page sections by name.
- `repeat(3, 1fr)` creates three equal columns.
- Hover effects improve interaction and make the design look more modern.

## Likely Questions And Answers

### 1. What is Flexbox?

Flexbox is a CSS layout model used for arranging elements in one direction, either in a row or in a
column.

### 2. What is CSS Grid?

CSS Grid is a layout model used for arranging elements in rows and columns at the same time.

### 3. What is the difference between Flexbox and Grid?

Flexbox is mainly for one-dimensional layout, while Grid is for two-dimensional layout.

### 4. Why did you use Flexbox in the navigation bar?

I used Flexbox because I needed to place the logo and navigation links in one horizontal line and
align them neatly.

### 5. Which Flexbox properties did you use in the navigation?

I used `display: flex`, `justify-content: space-between`, `align-items: center`, and `gap`.

### 6. How did you make the cards equal height?

I used a Flexbox container for the cards and made each card a flex column so the content stretches
more evenly.

### 7. Why did you use Grid for the page layout?

I used Grid because the layout has different sections like header, sidebar, main content, and
footer, and Grid is better for this type of structure.

### 8. What is `grid-template-areas`?

It is a CSS property that lets me assign names to parts of the grid layout, such as `header`,
`sidebar`, `main`, and `footer`.

### 9. Why did you use `repeat(3, 1fr)` in the gallery?

I used it to create three equal-width columns in a short and clean way.

### 10. How did you add the gallery hover effect?

I used a caption that is hidden at first with `opacity: 0`, and then it becomes visible on hover.

### 11. How did you combine Flexbox and Grid in the portfolio section?

I used Grid for the whole portfolio structure, and inside the header and project cards I used
Flexbox for alignment.

### 12. What makes your page responsive?

I added media queries so the layout changes on smaller screens. For example, some multi-column
sections become one column on phones.

## Very Short Backup Answers

- Flexbox: one direction
- Grid: rows and columns
- `justify-content`: main axis
- `align-items`: cross axis
- `gap`: spacing between items
- `1fr`: one fraction of available space
- `grid-template-areas`: named layout areas
- media query: changes layout for different screen sizes

## If Teacher Asks About Your Design

You can say:

> I used a simple warm color palette and clear card sections so the tasks are easy to see and the
> page looks organized. I wanted the layout to be clean, simple, and easy to explain.

## If Teacher Asks What Was Hard

You can say:

> The most difficult part was understanding when to use Flexbox and when to use Grid. I solved it
> by remembering that Flexbox is better for one direction, and Grid is better for full page layouts
> and galleries.

## Final Reminder

During the defense:

- speak slowly
- explain each task in order
- point to the real examples on your page
- mention the CSS properties you used
- keep your explanation simple and clear
