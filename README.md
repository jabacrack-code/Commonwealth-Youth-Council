# Commonwealth Youth Council - Project Summary

## Project Overview

This project is a commemorative website celebrating the one-year anniversary of the current Commonwealth Youth Council (CYC) executives. The primary goal was to design and build a professional, visually engaging web page to showcase the achievements of the executives over the past year.

The live demo is deployed on Netlify and can be viewed here: [https://commonwealthyouthcouncilanniversary.netlify.app/](https://commonwealthyouthcouncilanniversary.netlify.app/)

## Core Technologies

*   **Content Management System (CMS):** WordPress
*   **Page Builder:** Elementor
*   **Theme:** Tenweb Website Builder Theme
*   **Performance Optimization:** TenWeb Speed Optimizer
*   **Deployment:** Static Site Generation & Netlify Hosting

## Development Workflow

### 1. Platform & Tooling Selection

WordPress was chosen as the primary platform due to its flexibility and powerful content management capabilities. The **Elementor** page builder was selected to allow for rapid, visual development and fine-grained control over the page design without needing to write extensive custom code. The **Tenweb Website Builder Theme** was used as a lightweight, Elementor-compatible base.

### 2. Design and Content Implementation

The anniversary page was built using Elementor's drag-and-drop interface. The design was guided by the CYC's official branding, incorporating a professional blue and white color palette and modern, sans-serif typography.

The page was structured with the following key sections to create a compelling narrative:

*   **Headline Banner:** A prominent hero section titled "Celebrating a Year of Impact" to immediately introduce the purpose of the page.
*   **Key Achievements Section:** This section uses animated counters to present key metrics in a visually engaging way, such as "Young Leaders Empowered" and "Increase in Youth Participation."
*   **Our Vision for Tomorrow:** A forward-looking section to communicate the council's future goals and maintain momentum.
*   **Image Sections:** High-quality images were integrated to complement the text and make the page more dynamic.

### 3. Performance Optimization

To ensure a fast and smooth user experience, the **TenWeb Speed Optimizer** plugin was utilized. This tool helped with image optimization, lazy loading, and minification of CSS and JavaScript assets, which is critical for retaining user engagement.

### 4. Static Site Generation and Deployment

Rather than a traditional WordPress hosting setup, a static site approach was chosen for enhanced security, performance, and simplified hosting.

1.  The complete WordPress site was developed in a local or private environment.
2.  Once finalized, a static site generation plugin (e.g., Simply Static) was used to convert the entire dynamic WordPress site into static HTML, CSS, and JavaScript files.
3.  These static files, which are now present in this repository, were then deployed to **Netlify**, a modern hosting platform for static websites. This workflow provides excellent performance and reliability at a low cost.

## Project Structure

This repository contains the **static output** of the WordPress project. It does not contain the original WordPress source files (like `wp-config.php`, theme PHP files, or the SQL database). The contents are the generated web-ready assets that are served directly by Netlify.