# VerveScape - OSU8AUR

**Empowering the OSU Community, One Connection at a Time.**

![VerveScape Hero Image](https://via.placeholder.com/1200x400/007bff/ffffff?text=VerveScape+-+Dynamic+Community+Platform)
*Imagine a vibrant digital space where the diverse threads of the Ohio State University community converge, where ideas spark, collaborations flourish, and every member finds their voice. Welcome to VerveScape.*

---

## Table of Contents

*   [1. About the Project](#1-about-the-project)
    *   [1.1 Vision and Mission](#11-vision-and-mission)
    *   [1.2 Why VerveScape?](#12-why-vervescape)
    *   [1.3 Key Differentiators](#13-key-differentiators)
    *   [1.4 Target Audience](#14-target-audience)
*   [2. Key Features](#2-key-features)
    *   [2.1 User Management & Personalization](#21-user-management--personalization)
    *   [2.2 Dynamic Content Creation & Sharing](#22-dynamic-content-creation--sharing)
    *   [2.3 Community & Collaboration Tools](#23-community--collaboration-tools)
    *   [2.4 Search & Discovery](#24-search--discovery)
    *   [2.5 Real-time Engagement](#25-real-time-engagement)
    *   [2.6 Administration & Moderation](#26-administration--moderation)
    *   [2.7 Accessibility & Responsiveness](#27-accessibility--responsiveness)
*   [3. Demo & Screenshots](#3-demo--screenshots)
*   [4. Technology Stack](#4-technology-stack)
    *   [4.1 Core Technologies](#41-core-technologies)
    *   [4.2 Key Gems & Libraries](#42-key-gems--libraries)
    *   [4.3 Deployment & Infrastructure](#43-deployment--infrastructure)
*   [5. Installation Guide](#5-installation-guide)
    *   [5.1 Prerequisites](#51-prerequisites)
    *   [5.2 Getting Started (Local Development)](#52-getting-started-local-development)
    *   [5.3 Environment Variables](#53-environment-variables)
    *   [5.4 Running Tests](#54-running-tests)
    *   [5.5 Troubleshooting Common Issues](#55-troubleshooting-common-issues)
*   [6. Usage Guide](#6-usage-guide)
    *   [6.1 Navigating VerveScape](#61-navigating-vervescape)
    *   [6.2 Creating Content](#62-creating-content)
    *   [6.3 Interacting with the Community](#63-interacting-with-the-community)
    *   [6.4 Admin Panel Overview](#64-admin-panel-overview)
*   [7. Contributing](#7-contributing)
    *   [7.1 How to Contribute](#71-how-to-contribute)
    *   [7.2 Contribution Guidelines](#72-contribution-guidelines)
    *   [7.3 Code of Conduct](#73-code-of-conduct)
    *   [7.4 Reporting Bugs & Feature Requests](#74-reporting-bugs--feature-requests)
*   [8. Roadmap & Future Enhancements](#8-roadmap--future-enhancements)
*   [9. License](#9-license)
*   [10. Acknowledgements](#10-acknowledgements)
*   [11. Contact](#11-contact)

---

## 1. About the Project

### 1.1 Vision and Mission

VerveScape - OSU8AUR is an ambitious Ruby on Rails web application designed to serve as the premier digital hub for the Ohio State University community. Our vision is to cultivate an interconnected, vibrant, and resource-rich environment where students, faculty, alumni, and staff can seamlessly connect, share knowledge, collaborate on projects, and discover opportunities.

Our mission is to:
*   **Foster Community:** Break down silos between departments, colleges, and student organizations.
*   **Amplify Voices:** Provide a platform for every member to share insights, achievements, and questions.
*   **Streamline Resources:** Centralize access to crucial information, events, and academic support.
*   **Ignite Collaboration:** Enable effortless formation of study groups, project teams, and research partnerships.
*   **Enhance Engagement:** Offer intuitive tools that encourage active participation and interaction.

### 1.2 Why VerveScape?

In a sprawling university like Ohio State, communication can often be fragmented across various platforms, emails, and isolated portals. Students struggle to find relevant groups or collaborators for their capstone projects. Faculty seek interdisciplinary partners without a clear channel. Alumni wish to mentor current students but lack a dedicated bridge. VerveScape addresses these critical pain points by:

*   **Consolidating Information:** A single, intuitive platform for university news, events, academic resources, and community discussions.
*   **Enhancing Discoverability:** Powerful search and recommendation engines to connect individuals with relevant content, groups, and opportunities.
*   **Personalized Experience:** Tailoring content and notifications based on user profiles, interests, and academic affiliations.
*   **Modern User Experience:** Leveraging the power of Ruby on Rails with modern front-end practices to deliver a fast, responsive, and aesthetically pleasing interface.

VerveScape isn't just another platform; it's the digital heartbeat of the OSU community, designed to pulse with the energy and aspirations of its members.

### 1.3 Key Differentiators

*   **OSU-Centric Design:** Built from the ground up with the specific needs, culture, and structure of Ohio State University in mind.
*   **Robust & Scalable Architecture:** Developed with Ruby on Rails best practices, ensuring reliability and readiness for growth as the community expands.
*   **Rich Content Ecosystem:** Support for diverse content types – articles, discussion forums, events, classifieds, and project showcases – all within an integrated environment.
*   **Emphasis on Accessibility:** Designed to be usable by all members of the community, adhering to web accessibility standards.
*   **Community-Driven Development:** Future enhancements and features will be heavily influenced by user feedback and community needs.

### 1.4 Target Audience

VerveScape is built for the entire Ohio State University ecosystem:

*   **Students:** Undergraduate, graduate, and doctoral students looking for academic support, social groups, project partners, event information, and career resources.
*   **Faculty & Researchers:** Professors and researchers seeking collaborators, sharing research updates, announcing seminars, and mentoring students.
*   **Staff & Administrators:** University personnel facilitating communication, organizing events, sharing important announcements, and managing resources.
*   **Alumni:** Graduates interested in staying connected, networking, mentoring current students, and participating in university life.

---

## 2. Key Features

VerveScape is packed with a comprehensive suite of features designed to maximize engagement and utility for its diverse user base.

### 2.1 User Management & Personalization

*   **Secure Authentication & Authorization (Devise):** Robust user registration, login, password recovery, and role-based access control (Student, Faculty, Staff, Admin).
*   **Rich User Profiles:** Customizable profiles displaying academic affiliation, interests, skills, contact information, profile picture (Active Storage), and a personal bio.
*   **Profile Editing & Privacy Settings:** Users have granular control over what information is publicly visible.
*   **Follow/Unfollow Functionality:** Users can follow other users to receive updates on their activities.
*   **User Dashboard:** A personalized landing page displaying relevant news, updates from followed users/groups, upcoming events, and quick links.

### 2.2 Dynamic Content Creation & Sharing

*   **Article & Blog Posting (Action Text):** Users can create rich-text articles, announcements, or blog posts with integrated image uploads and formatting.
*   **Discussion Forums:** Categorized forums for various topics, departments, or student organizations, allowing for threaded conversations.
*   **Event Management:** Create, promote, and manage university events with RSVP functionality, calendar integration, and location details.
*   **Project Showcase:** A dedicated section for students and faculty to showcase their projects, research, and portfolio items, facilitating collaboration requests.
*   **Resource Library:** Curated collection of academic resources, templates, guides, and important university links, categorized for easy access.
*   **Media Uploads (Active Storage):** Support for uploading images, documents, and potentially video clips directly within content.

### 2.3 Community & Collaboration Tools

*   **Groups & Communities:** Users can create or join groups based on academic programs, interests, clubs, or research areas. Group-specific content, discussions, and events.
*   **Commenting & Liking:** Interactive elements on all content types to encourage discussion and feedback.
*   **Direct Messaging (Action Cable):** Real-time private chat functionality between users.
*   **Mentorship Program Integration:** (Future) A system to connect current students with alumni or faculty mentors based on shared interests or career paths.
*   **Polls & Surveys:** Tools for creating simple polls or surveys to gather community feedback.

### 2.4 Search & Discovery

*   **Comprehensive Search (PgSearch):** Powerful search functionality across all content types (users, articles, events, groups, discussions, resources) with advanced filtering options.
*   **Trending & Recommended Content:** Algorithms to highlight popular posts, trending discussions, and content personalized to user interests.
*   **Tagging & Categorization:** Extensive use of tags and categories to improve content organization and discoverability.

### 2.5 Real-time Engagement

*   **Real-time Notifications (Action Cable):** Instant notifications for new comments, likes, direct messages, group updates, and event reminders.
*   **Live Updates:** Some dynamic components, like discussion threads, might update in real-time without page refreshes.

### 2.6 Administration & Moderation

*   **Admin Dashboard:** A dedicated interface for administrators to manage users, content, groups, and site settings.
*   **Content Moderation:** Tools for reviewing, approving, editing, or deleting inappropriate content.
*   **User Management:** Ability to suspend, ban, or modify user roles.
*   **Reporting System:** Users can report inappropriate content or behavior, with admin tools to review and act on reports.
*   **Analytics & Insights:** Basic metrics on user activity, popular content, and site traffic.

### 2.7 Accessibility & Responsiveness

*   **WCAG 2.1 AA Compliance:** Designed with accessibility in mind, ensuring a usable experience for individuals with disabilities.
*   **Responsive Design (Tailwind CSS):** Optimized for seamless viewing and interaction across various devices and screen sizes (desktops, tablets, mobile phones).

---

## 3. Demo & Screenshots

While a live demo link isn't available in this static README, here's where you would typically find it, along with illustrative screenshots showcasing VerveScape's intuitive interface and powerful features:

*   **Live Demo:** [https://vervescape-osu8aur.herokuapp.com](https://vervescape-osu8aur.herokuapp.com) (Placeholder link for future deployment)
*   **Demo Video:** [Link to a YouTube/Vimeo walkthrough video] (Placeholder for future video)

---
**Screenshot Gallery:**

| Landing Page | User Dashboard | Article View |
| :------------------------------------------------------: | :------------------------------------------------------: | :------------------------------------------------------: |
| ![Landing Page](https://via.placeholder.com/400x250/007bff/ffffff?text=Landing+Page) | ![User Dashboard](https://via.placeholder.com/400x250/007bff/ffffff?text=User+Dashboard) | ![Article View](https://via.placeholder.com/400x250/007bff/ffffff?text=Article+View) |

| Event Details | Group Page | Admin Panel |
| :------------------------------------------------------: | :------------------------------------------------------: | :------------------------------------------------------: |
| ![Event Details](https://via.placeholder.com/400x250/007bff/ffffff?text=Event+Details) | ![Group Page](https://via.placeholder.com/400x250/007bff/ffffff?text=Group+Page) | ![Admin Panel](https://via.placeholder.com/400x250/007bff/ffffff?text=Admin+Panel) |

---

## 4. Technology Stack

VerveScape is built on a robust, modern, and highly scalable technology stack, leveraging the power and conventions of Ruby on Rails.

### 4.1 Core Technologies

*   **Ruby:** `3.2.2` (The elegant and developer-friendly language powering the backend.)
*   **Ruby on Rails:** `7.0.8` (The full-stack web application framework that emphasizes convention over configuration, enabling rapid development.)
*   **Database:** `PostgreSQL 14.x` (A powerful, open-source object-relational database system known for its reliability and feature robustness.)
*   **Frontend:**
    *   **HTML5:** The semantic markup language for structuring web content.
    *   **CSS3 (with Tailwind CSS):** A utility-first CSS framework for rapidly building custom designs without leaving your HTML. This ensures a consistent, responsive, and maintainable styling system.
    *   **JavaScript (Stimulus.js):** A modest JavaScript framework by Basecamp, designed to complement Rails by adding just enough interactivity to your HTML.
    *   **Yarn:** A fast, reliable, and secure dependency manager for JavaScript.
*   **Web Server:** `Puma` (A fast, concurrent, and high-performance HTTP 1.1 server for Ruby/Rack applications.)
*   **Background Jobs:** `Sidekiq` (For processing long-running tasks asynchronously, such as sending emails, processing image uploads, or generating reports, ensuring a responsive user experience.)
*   **Caching:** `Redis` (Used by Sidekiq for job queues and potentially for application-level caching to improve performance.)

### 4.2 Key Gems & Libraries

*   **`devise`:** Flexible authentication solution for Rails, handling user registration, login, and password management.
*   **`active_storage`:** Rails' built-in solution for handling file uploads, connecting to cloud storage services like AWS S3 or Google Cloud Storage (local for development).
*   **`action_text`:** Rails' rich text content editor, enabling users to write visually appealing articles and posts with ease.
*   **`pg_search`:** A powerful gem for full-text search capabilities using PostgreSQL, allowing users to find content across various models efficiently.
*   **`sidekiq`:** An efficient background processing framework for Ruby, integrated with Redis, for handling tasks outside of the request-response cycle.
*   **`friendly_id`:** Creates human-readable and SEO-friendly URLs (slugs) for resources like articles and groups.
*   **`simple_form`:** Simplifies the process of creating and rendering forms in Rails applications, making form building faster and more robust.
*   **`bullet`:** Helps identify N+1 queries and unused eager loading during development, optimizing database performance.
*   **`rubocop`:** A Ruby static code analyzer and code formatter, ensuring consistent code style and adherence to best practices.
*   **`rspec-rails`:** The leading testing framework for Ruby on Rails, facilitating robust unit, integration, and feature testing.
*   **`capybara`:** For writing acceptance tests that simulate user interaction with the web application.
*   **`factory_bot_rails`:** A library for setting up Ruby objects as test data.
*   **`faker`:** A gem for generating realistic-looking fake data for testing and development.
*   **`dotenv-rails`:** Manages environment variables in development and test environments, keeping sensitive information out of the codebase.

### 4.3 Deployment & Infrastructure

*   **Cloud Platform:** `Heroku` (For seamless deployment and scaling of the Rails application, with integrated add-ons for PostgreSQL and Redis.)
*   **CI/CD:** `GitHub Actions` (Automated workflows for running tests, linting, and potentially deploying to staging environments on every push.)
*   **Cloud Storage:** `AWS S3` (Configured for Active Storage in production to reliably store user-uploaded files and media.)

---

## 5. Installation Guide

This guide will walk you through setting up VerveScape for local development.

### 5.1 Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version `3.2.2` or newer. We recommend using `rbenv` or `RVM` for managing Ruby versions.
    ```bash
    # Using rbenv
    rbenv install 3.2.2
    rbenv global 3.2.2
    ```
*   **Bundler:** The Ruby gem dependency manager.
    ```bash
    gem install bundler
    ```
*   **Ruby on Rails:** Version `7.0.x`.
    ```bash
    gem install rails -v 7.0.8
    ```
*   **PostgreSQL:** Version `14.x`.
    *   **macOS (Homebrew):** `brew install postgresql`
    *   **Ubuntu/Debian:** `sudo apt-get install postgresql libpq-dev`
    *   **Windows:** Download installer from [PostgreSQL website](https://www.postgresql.org/download/windows/)
*   **Node.js:** Version `18.x` or newer. Required for JavaScript compilation (ESBuild).
    *   **macOS (Homebrew):** `brew install node`
    *   **Ubuntu/Debian:** `curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash - && sudo apt-get install -y nodejs`
*   **Yarn:** Version `1.x` or newer. JavaScript package manager.
    *   **macOS (Homebrew):** `brew install yarn`
    *   **Ubuntu/Debian:** `npm install --global yarn` (after Node.js)

### 5.2 Getting Started (Local Development)

Follow these steps to get VerveScape up and running on your local machine:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/OSU8AUR/vervescape.git
    cd vervescape
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```
    *If you encounter issues, ensure your Ruby version matches `3.2.2` and run `gem install pg` separately if you have trouble with the `pg` gem.*

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    ```

4.  **Database Setup:**
    *   **Create a PostgreSQL User (if you don't have one):**
        By default, Rails expects a database user with the same name as your current system user, with no password. If this isn't configured, you might need to create one:
        ```bash
        # Open PostgreSQL console
        psql postgres
        # In psql:
        CREATE USER <YOUR_SYSTEM_USERNAME> WITH PASSWORD '';
        ALTER USER <YOUR_SYSTEM_USERNAME> WITH SUPERUSER; # Or grant specific permissions
        \q
        ```
    *   **Create Databases:**
        ```bash
        rails db:create
        ```
    *   **Run Migrations:**
        ```bash
        rails db:migrate
        ```
    *   **Seed the Database (Optional, but recommended for demo data):**
        ```bash
        rails db:seed
        ```
        This will populate your database with some initial users (including an admin), articles, events, and groups to help you explore the application immediately. Check `db/seeds.rb` for details on generated data and default admin credentials.

5.  **Environment Variables:**
    See the [Environment Variables](#53-environment-variables) section below. You'll need to create a `.env` file.

6.  **Start the Rails Server:**
    ```bash
    rails server
    ```
    This will start the application on `http://localhost:3000`.

7.  **Start Sidekiq (for background jobs):**
    Open a *new terminal tab/window* in the project directory and run:
    ```bash
    bundle exec sidekiq
    ```
    Sidekiq is essential for processing tasks like email notifications, image processing via Active Storage, and other async operations. The Sidekiq web UI can be accessed at `http://localhost:3000/sidekiq`.

8.  **Access VerveScape:**
    Open your web browser and navigate to `http://localhost:3000`.
    You should see the VerveScape homepage. If you ran `rails db:seed`, you can log in with the provided admin credentials (check the console output from `db:seed` or `db/seeds.rb`).

### 5.3 Environment Variables

VerveScape uses `dotenv-rails` to manage environment variables locally. Create a file named `.env` in the root directory of your project (it's in `.gitignore` to prevent it from being committed).

At a minimum, you might need to configure:

```dotenv
# .env example
DATABASE_URL=postgres://localhost/<YOUR_APP_NAME>_development
RAILS_MASTER_KEY=<YOUR_RAILS_MASTER_KEY> # Found in config/master.key
SECRET_KEY_BASE=<YOUR_RAILS_SECRET_KEY_BASE> # Generate with `rails secret` if not present in master.key
HOST_NAME=localhost:3000 # Your application's host for Action Mailer URLs

# Optional: For production-like storage in development
# AWS_ACCESS_KEY_ID=YOUR_AWS_ACCESS_KEY_ID
# AWS_SECRET_ACCESS_KEY=YOUR_AWS_SECRET_ACCESS_KEY
# AWS_REGION=your-aws-region
# AWS_S3_BUCKET=your-s3-bucket-name

# Email settings for Action Mailer (e.g., using Mailtrap for testing)
MAILTRAP_USERNAME=your_mailtrap_username
MAILTRAP_PASSWORD=your_mailtrap_password
```

For `RAILS_MASTER_KEY`, you can find it in `config/master.key`. For `SECRET_KEY_BASE`, Rails 7 generally uses `master.key` to derive it, but if you need a separate one (e.g., for specific environment), you can generate one with `rails secret`.

### 5.4 Running Tests

VerveScape uses RSpec for robust testing.

1.  **Prepare the Test Database:**
    ```bash
    rails db:create RAILS_ENV=test
    rails db:migrate RAILS_ENV=test
    ```

2.  **Run All Tests:**
    ```bash
    bundle exec rspec
    ```

3.  **Run Specific Test Files:**
    ```bash
    bundle exec rspec spec/models/user_spec.rb
    ```

4.  **Run Tests with Coverage Report:**
    *   Ensure `simplecov` is configured (it's usually in `spec/spec_helper.rb`).
    *   Run tests as usual; a `coverage/` directory will be generated with an HTML report.

### 5.5 Troubleshooting Common Issues

*   **`database "vervescape_development" does not exist`**:
    *   Make sure PostgreSQL is running.
    *   Run `rails db:create`.
*   **`Webpacker::Manifest::MissingEntryError` or similar JavaScript compilation errors**:
    *   Ensure Node.js and Yarn are correctly installed.
    *   Run `yarn install`.
    *   If using Rails 7 with ESBuild, ensure it's properly configured. `rails assets:precompile` might help for production-like environments, but usually not needed for development.
*   **`You don't have JavaScript runtime configured.`**:
    *   Install Node.js as per the prerequisites.
*   **`Could not find gem 'pg'`**:
    *   Ensure `libpq-dev` (or `postgresql-devel` on Fedora/CentOS) is installed on your system.
    *   Try `gem install pg -- --with-pg-config=/path/to/pg_config` if `pg_config` isn't in your PATH.
*   **`ActiveStorage::IntegrityError` or issues with uploads**:
    *   Check your `config/storage.yml` and ensure your `config/environments/development.rb` is pointing to the correct storage service (usually `:local` for development).
    *   Ensure Active Storage migrations have run (`rails db:migrate`).
*   **Missing styles or JavaScript on the frontend**:
    *   For Rails 7, `propshaft` or `sprockets` usually handle assets. Ensure `rails server` is running and any frontend build processes (like `yarn build`) are active if you're using a separate build step.

---

## 6. Usage Guide

Welcome to VerveScape! This section outlines how to navigate and interact with the platform.

### 6.1 Navigating VerveScape

Upon logging in, you'll land on your personalized dashboard.

*   **Dashboard:** Your central hub for recent activities, notifications, upcoming events, and quick links to frequently visited sections.
*   **Navigation Bar:** Located at the top, it provides quick access to:
    *   **Home:** Back to your dashboard.
    *   **Explore:** Discover new articles, groups, events, and projects.
    *   **Groups:** Browse and join various community groups.
    *   **Events:** View upcoming university events and RSVP.
    *   **Resources:** Access a curated library of academic and university resources.
    *   **Profile Icon:** Access your profile, settings, and logout.
*   **Search Bar:** Prominently displayed for quick access to all content types.

### 6.2 Creating Content

VerveScape empowers you to share your knowledge and engage with the community.

*   **Creating an Article/Post:**
    1.  Click the "Create New" button (or similar icon) usually found on the dashboard or "Explore" page.
    2.  Select "Article" or "Post."
    3.  Use the rich-text editor (powered by Action Text) to compose your content, add images, and format text.
    4.  Add relevant tags and select a category.
    5.  Review and publish!
*   **Adding an Event:**
    1.  Navigate to the "Events" section.
    2.  Click "Create New Event."
    3.  Fill in event details: title, description, date, time, location, and an optional image.
    4.  Set privacy settings (e.g., public, private to group).
    5.  Publish to let the community know!
*   **Starting a Discussion:**
    1.  Go to the "Groups" or "Explore" section.
    2.  Find a relevant discussion forum or group.
    3.  Click "Start New Topic" or "New Discussion."
    4.  Enter your topic and initial message.

### 6.3 Interacting with the Community

Engagement is at the heart of VerveScape.

*   **Commenting & Liking:** Found at the bottom of articles, events, and discussion posts. Share your thoughts or show appreciation.
*   **Following Users:** Visit a user's profile and click "Follow" to receive updates on their public activities.
*   **Joining Groups:** Browse the "Groups" section, explore groups by interest or department, and click "Join Group." Some groups might require admin approval.
*   **Direct Messaging:** Click on a user's profile or avatar and select "Message" to start a private conversation.
*   **RSVPing to Events:** On an event details page, click "RSVP" to indicate your attendance and receive reminders.

### 6.4 Admin Panel Overview

For users with administrator privileges, the Admin Panel offers comprehensive control over the platform. Access it via `http://localhost:3000/admin`.

*   **User Management:** View, edit, suspend, or delete user accounts. Change user roles.
*   **Content Management:** Review, edit, or delete articles, events, and discussion topics. Manage tags and categories.
*   **Group Management:** Oversee existing groups, manage group members, and moderate group content.
*   **Reporting:** Review and act on user-reported content or profiles.
*   **Site Settings:** Configure global application settings (e.g., welcome messages, default privacy).

*(Note: The exact path and features of the Admin Panel may vary based on the chosen admin gem or custom implementation, e.g., `ActiveAdmin` or `RailsAdmin`.)*

---

## 7. Contributing

We warmly welcome contributions to VerveScape! Whether you're fixing a bug, implementing a new feature, improving documentation, or suggesting enhancements, your input is invaluable.

### 7.1 How to Contribute

1.  **Fork the Repository:** Start by forking the `vervescape` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine.
    ```bash
    git clone https://github.com/<YOUR_GITHUB_USERNAME>/vervescape.git
    cd vervescape
    ```
3.  **Create a New Branch:** Always work on a new branch, named descriptively.
    ```bash
    git checkout -b feature/your-awesome-feature
    # or
    git checkout -b bugfix/resolve-issue-xyz
    ```
4.  **Make Your Changes:** Implement your feature or fix the bug.
5.  **Write Tests:** Ensure your changes are covered by tests. New features require new tests, and bug fixes should include a test that reproduces the bug and passes with the fix.
6.  **Run Tests:** Before committing, run all tests to ensure nothing is broken.
    ```bash
    bundle exec rspec
    ```
7.  **Lint Your Code:** Ensure your code adheres to our style guidelines.
    ```bash
    bundle exec rubocop -A # -A auto-corrects offenses where possible
    ```
8.  **Commit Your Changes:** Write clear, concise commit messages.
    ```bash
    git commit -m "feat: Add user profile editing functionality"
    # or
    git commit -m "fix: Resolve N+1 query on article index"
    ```
9.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-awesome-feature
    ```
10. **Create a Pull Request:** Go to the original `vervescape` repository on GitHub and create a new Pull Request from your forked branch to our `main` branch. Provide a detailed description of your changes, referencing any relevant issues.

### 7.2 Contribution Guidelines

*   **Follow Ruby on Rails Conventions:** Adhere to standard Rails practices.
*   **Code Style:** We enforce `RuboCop` for Ruby code style. Please run `rubocop -A` before committing.
*   **Testing:** All new features and bug fixes must include corresponding tests.
*   **Documentation:** Update README.md, add inline comments, or update other documentation as needed for your changes.
*   **Descriptive Pull Requests:** Clearly describe the problem your PR solves and how it solves it. Include screenshots for UI changes.
*   **Single Responsibility:** Keep your PRs focused on a single feature or bug fix to make reviews easier.

### 7.3 Code of Conduct

We are committed to providing a welcoming and inclusive environment for everyone. Please review and adhere to our [Code of Conduct](CODE_OF_CONDUCT.md) (or specify one briefly here: treat all participants with respect and courtesy, no harassment or discrimination).

### 7.4 Reporting Bugs & Feature Requests

*   **Bugs:** If you find a bug, please open an issue on our GitHub Issues page. Provide as much detail as possible, including steps to reproduce, expected behavior, and your environment.
*   **Feature Requests:** Have an idea for a new feature? Open an issue with the label `feature-request`. Describe the feature, its potential benefits, and any design considerations.

---

## 8. Roadmap & Future Enhancements

VerveScape is a living project, continuously evolving to meet the needs of the OSU community. Here's a glimpse into our future plans:

**Version 1.0 (Current/Near Future):**
*   Robust User Authentication & Profile Management.
*   Dynamic Article/Blog Posting with Rich Text Editor.
*   Community Discussion Forums.
*   Event Creation and Management with RSVP.
*   Basic Search Functionality.
*   Real-time Notifications.
*   Admin Panel for Moderation and User Management.
*   Responsive UI with Tailwind CSS.

**Version 1.1 (Short-term Goals):**
*   **Project Showcase Module:** Dedicated section for students/faculty to highlight projects.
*   **Direct Messaging (DM):** Private, real-time chat between users.
*   **Enhanced Search & Filtering:** More advanced search options, faceted search.
*   **User Analytics for Admins:** Deeper insights into user engagement and popular content.
*   **Accessibility Audit & Improvements:** Continuous effort to achieve higher WCAG compliance.

**Version 1.2+ (Long-term Vision):**
*   **Mentorship Program:** Connecting students with alumni/faculty for guidance.
*   **Resource Management System:** A more sophisticated system for managing academic resources, course materials, and library links.
*   **Gamification Elements:** Badges, leaderboards, or points for active participation.
*   **API for External Integrations:** Allowing other OSU systems to integrate with VerveScape.
*   **Localized Content:** Support for multiple languages (if applicable for international students).
*   **Mobile Application:** Native iOS/Android apps for an even more seamless experience.
*   **AI-driven Content Recommendations:** More intelligent personalization of the dashboard and discovery feeds.

We encourage the community to provide feedback and contribute to shaping VerveScape's future!

---

## 9. License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this software, subject to the conditions outlined in the license. For more details, see the `LICENSE.md` file in the root of the repository.

---

## 10. Acknowledgements

We extend our sincere gratitude to:

*   The **Ohio State University** for inspiring this project and providing a vibrant community to serve.
*   The entire **Ruby on Rails community** for creating and maintaining such a powerful and enjoyable framework.
*   **Basecamp** for Action Text and Stimulus.js, which greatly enhanced the user experience and developer productivity.
*   All the maintainers of the various **open-source gems and libraries** that make VerveScape possible. Your contributions are invaluable!
*   Our dedicated team of **developers and designers** (OSU8AUR team members) who poured their passion and expertise into building VerveScape.
*   **Future contributors** – your efforts will help VerveScape grow and thrive!

---

## 11. Contact

Have questions, suggestions, or just want to connect? We'd love to hear from you!

*   **Project Maintainers:** [List names, e.g., Jane Doe, John Smith]
*   **Email:** [contact@vervescape-osu.com](mailto:contact@vervescape-osu.com) (Placeholder)
*   **GitHub Issues:** [https://github.com/OSU8AUR/vervescape/issues](https://github.com/OSU8AUR/vervescape/issues) (For bug reports and feature requests)
*   **Project Website:** [https://vervescape-osu.com](https://vervescape-osu.com) (Placeholder for future site)

Thank you for your interest in VerveScape - OSU8AUR. We're excited to build and grow this community platform together!