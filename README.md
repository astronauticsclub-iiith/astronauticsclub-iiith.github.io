# Astronautics Club Website

The website is hosted at [https://clubs.iiit.ac.in/astronautics](https://clubs.iiit.ac.in/astronautics). This is the code repository for website of Astronautics Club, IIIT Hyderabad. We have open-sourced our codebase for people to use this repo or components of it for building your own projects.

We track all issues and feature requests using GitHub Issues. If you have any suggestions, feel free to open issues or submit pull requests.

## 🛠️ Tech Stack

### _Development_

- **NextJs** - React framework which allows to write Frontend and Backend together.
- **TypeScript** - JavaScript with type safety
- **Tailwind CSS** - CSS framework
- **MongoDB & Moongose** - For storing data and interfacing with the database

### _Deployment_

- **Nginx** - Reverse proxy and file aliasing
- **PM2** - Process manager for Node.js applications
- **Docker** - Containerization

We support both local deployment (PM2) and Docker-based deployment for ease of use. While Docker is not used in the current website hosting setup due to limited server configuration, it is provided for convenience.

## Pages

- **Landing Page**: Hero section with shooting star effect, club collage and introduction, featured blogs and a few easter eggs.
- **Blogs**: Blog listing page with search, and category filters.
- **Gallery**: Photo gallery with pagination, search and filtering.
- **Team**: Club members' profiles with designations, avatars, and bios. Also a constellation-themed teams page in Whimsy mode.
- **Events**: Events timeline with search and filtering.
- **About Us**: Club mission and vision, FAQs, and contact details plus a cool gravitational lens effect in Whimsy mode.
- **Login**: CAS authentication for club members.
- **Admin Dashboard (Internal)**: Comprehensive admin panel for club coordinator, managing events, gallery, inventory and club members.
- **Blogs writer (Internal)**: Markdown-based blog system with LaTeX support, alignment, image resizing and an approval workflow.

## Contribution Guidelines

If you are interested in contributing to this project, please read our [🤝-contributing](CONTRIBUTING.md) for setup guide, details on our codebase, and the process for submitting pull requests.

## 👥 Maintainers

- **Mayank Goel** - [@Mayank447](https://github.com/Mayank447)
- **Mohit Singh** - [@unignoramus11](https://github.com/unignoramus11)
- **Satkar Juneja** - [@satkarjuneja](https://github.com/satkarjuneja)


## Acknowledgments

- Open source libraries and frameworks used.
- IIIT Hyderabad for providing us server space for hosting the club website
- All contributors and club members for their feedback and support during development.
