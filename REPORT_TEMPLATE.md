# Assignment #3 Report

## Student Information

- Full Name: Aruzhan Bekbolat
- Group: DJ-2503
- Assignment: Advanced CSS (Flexbox and Grid)
- Project Link: Add your GitHub repository or GitHub Pages link here

## Objective

The purpose of this assignment was to practice advanced CSS layout techniques with Flexbox and
CSS Grid. During this work, I learned how to align elements in one direction with Flexbox, create
two-dimensional page layouts with Grid, and combine both methods in one responsive web page.

## Project Overview

For this assignment, I created a simple multi-section webpage that includes:

- a navigation bar built with Flexbox
- a row of three cards with equal height
- a page layout using CSS Grid areas
- a gallery of nine images with hover captions
- a portfolio section that combines Flexbox and Grid

The project was created in a simple way so that each requirement can be clearly seen and explained
during the defense.

## Part 1. Flexbox

### Task 0. Navigation Bar

I created a navigation bar with a logo on the left and links on the right. I used
`display: flex`, `justify-content: space-between`, and `align-items: center` to place the elements
on one horizontal line and center them vertically.

Screenshot:
- Add screenshot of the navigation bar on the page
- Add screenshot of the CSS for `.demo-navbar`

### Task 1. Card Row

I created three cards with an image, title, text, and button. The cards are placed in one row
using Flexbox. I used `gap` for spacing, `align-items: stretch` for equal height, and a hover
effect with `transform` and `box-shadow`.

Screenshot:
- Add screenshot of the card row
- Add screenshot of the CSS for `.cards-row` and `.info-card`

## Part 2. Grid System

### Task 2. Page Layout with Grid Areas

I created a layout with a header, sidebar, main content, and footer. I used
`display: grid`, `grid-template-columns`, `grid-template-rows`, and `grid-template-areas` to place
each section in the correct position.

Screenshot:
- Add screenshot of the grid areas layout
- Add screenshot of the CSS for `.grid-areas-demo`

### Task 3. Image Gallery

I created an image gallery with nine images. The gallery container uses CSS Grid with
`grid-template-columns: repeat(3, 1fr)` and `gap` for spacing. I also added a hover effect that
shows a caption over each image.

Screenshot:
- Add screenshot of the full gallery
- Add screenshot of one image while the caption is visible on hover

## Part 3. Combining Flexbox and Grid

### Task 4. Portfolio Page

I created a portfolio layout with a header, projects section, sidebar, and footer. The portfolio
header uses Flexbox for navigation, the full layout uses CSS Grid, and the project cards use
Flexbox again to organize the image and text content.

Screenshot:
- Add screenshot of the full portfolio section
- Add screenshot of the CSS for `.portfolio-layout` and `.project-card`

## Lecture Concepts Used

In this project, I used the same concepts that were explained in the lecture slides:

- Flexbox is used for one-dimensional layouts
- `justify-content` controls spacing on the main axis
- `align-items` controls alignment on the cross axis
- CSS Grid is used for rows and columns together
- `repeat(3, 1fr)` creates equal-width grid columns
- `grid-template-areas` makes page structure easier to read
- `gap` creates consistent spacing in both Flexbox and Grid layouts

## Work Process

First, I reviewed the assignment requirements and the lecture material about Flexbox and Grid.
After that, I planned the page structure based on the five tasks. I built the navigation and card
row with Flexbox first because they are one-dimensional layouts. Then I created the grid area
layout and image gallery with CSS Grid. Finally, I made the portfolio section by combining Grid for
the page structure and Flexbox inside smaller elements like the header and project cards.

During the work, I checked spacing, image paths, alignment, and responsive behavior. I also kept
the design simple so that the code is easy to understand as a beginner student.

## Challenges and Solutions

- Challenge: Understanding the difference between Flexbox and Grid.
  Solution: I used Flexbox for rows and content alignment, and Grid for larger page sections and
  the gallery.

- Challenge: Making cards the same height.
  Solution: I used Flexbox on the card container and also made each card a column flex container.

- Challenge: Placing page sections correctly.
  Solution: I used named grid areas so the structure was easier to control and explain.

- Challenge: Making the page work on smaller screens.
  Solution: I added media queries so the layout changes to one column on tablets and phones.

## Summary

This assignment helped me understand how to build modern layouts without floats or frameworks. I
practiced the main Flexbox properties for alignment and spacing, and I used CSS Grid for more
complex layouts with rows and columns. I also learned how to combine both methods in one project.

As a result, I created a responsive webpage that includes all required tasks from the assignment
and uses the lecture concepts in a clear and practical way.

## Final Checklist Before Submission

- Add your full name and group
- Insert your final project link
- Add screenshots for every task
- Export this report to `.doc` format if required
- Submit both the report and the GitHub project link
