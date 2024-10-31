In Phase 4 of this project, we undertook a significant overhaul of both the backend and frontend to enhance maintainability, scalability, and performance. This document outlines the key improvements, new features, and technical changes made during this phase.

# 1. Backend Transformation: From Flask to Node.js
The previous backend was implemented in Flask framework, resulting in complexity and code duplication across multiple modules. We have now transitioned the entire backend to Node.js. Below are the key benefits of this migration:

Benefits of Moving to Node.js
Unified Language: Both the frontend (React/JavaScript) and backend now use JavaScript, streamlining development and allowing for code reuse.
Asynchronous Non-blocking I/O: Node.js supports asynchronous programming, improving performance by handling multiple requests concurrently.
Extensive Package Ecosystem: Leveraged npm (Node Package Manager) for faster development with access to numerous libraries and modules.
Reduced Overhead: Node.js eliminates the need for heavyweight frameworks like Django, offering a leaner setup that is easier to maintain.
Revised Backend Architecture: MVC model
The original backend consisted of over 800 lines of tightly coupled code, making it difficult to debug and extend. The codebase has now been modularized into Model-View-Controller (MVC) microservices architecture.

Separation of Concerns: Each component (Models, Controllers, Views) has a distinct role, promoting clean code and maintainability.
Independent Microservices: Business logic is divided into modules that communicate via APIs, allowing for easier debugging and future expansion.
API Gateway: Centralized routing for all route handlers, improving security and simplifying external communication.
This refactoring also improved the backend-frontend integration. We updated outdated package dependencies across both layers to eliminate compatibility issues that previously caused communication failures between the two.

# 2. New Feature: Recruiter Dashboard
A key addition in Phase 4 is the Recruiter Dashboard. This feature allows recruiters to filter and fetch candidate profiles that match job descriptions using search parameters.

Technical Details

Search Functionality:

Uses MongoDB Aggregation Pipelines to perform complex searches on candidate profiles (e.g., filtering by skills, experience, location).
Secure access through JWT-based authentication.
Role-based authorization ensures that only users with recruiter privileges can access this feature.
UI/UX: Built using React.js with intuitive filters and quick profile previews for a seamless recruiter experience.


# 3. Chrome Extension: Smart Application Helper
We also developed a Chrome Extension to assist users in filling out job applications efficiently. This extension saves users' job-related information and helps filling applications to reduce repetitive tasks.

How the Chrome Extension Works

Content Script: Injects JavaScript into the JTracker. Uses localstorage to access data and look out for changes in some input fields Sends data to the background service worker

Service Worker: Runs in the background and handles communication between the extension popup, content scripts, and backend. Manages events like receiving updates from the content script and relays them to the popup.

Storage: User information is saved locally using Chrome's storage API Provides a convenient UI for users to edit and manage their stored data via the extension popup. This extension improves the user experience by streamlining job applications and reducing manual effort, making it a practical companion for active job seekers.

# 4. Web Scraping for Daily Job Recommendations
To keep users informed about the latest job openings, we implemented a web scraping module that provides daily job recommendations.

Technical Details Scraping Strategy:

The scraping runs on a scheduled cron job to fetch new listings daily. It uses publicly available APIs and github repositories to fetch accurate data related to internship postings

Summary
In Phase 4, we successfully transformed the job tracker application into a more maintainable, scalable, and feature-rich platform. The migration to Node.js, restructuring of the backend into a microservices-based MVC architecture, and the addition of new functionalities such as the Recruiter Dashboard and Chrome Extension have significantly enhanced both developer and user experiences. Our daily job recommendations feature ensures users are always up to date with the latest opportunities.

These improvements lay the foundation for future growth, making the platform well-suited for continuous enhancement and scaling as new requirements arise.