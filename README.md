# Building-EduReach-Agentic-College-Chatbot
An agentic AI college chatbot that helps students explore courses, admissions, campus information, and academic support through natural, conversational interactions.

# EduReach Agentic College Chatbot

An agentic AI chatbot designed to help students find college-related information, including courses, admissions, campus facilities, and academic support.

## Features

- Conversational interface for student queries
- College and course information lookup
- Admission guidance and FAQs
- Agentic workflow for handling multi-step requests
- Extensible backend for integrating college data sources

## Getting Started

1. Clone the repository
2. Install the required dependencies
3. Configure environment variables
4. Run the application locally

## Project Structure

The repository will contain the chatbot application, agent logic, data sources, and documentation.

## Contributing

Contributions are welcome. Please open an issue or submit a pull request for improvements.

## License

Add a license before sharing this project publicly.


Landing Page (Hero Section)
    |
About Section -> Achievements -> Courses -> Quotes
    |
Popular Mentors <- SIGNUP POPUP auto-appears here (visitors only)
    |
Below Mentors:
  Logged-in -> Student Life, Events, Counselor CTA, Hiring Stats, Footer
  Visitor   -> "Want to See More?" teaser -> Sign Up to Unlock

  +------------------------------------------+
|       EduReach — Agentic College Chatbot  |
|                                           |
|  AI Chat Agent                            |
|     -> Searches college knowledge base    |
|     -> Generates accurate answers         |
|     -> Powered by Google Gemini           |
|                                           |
|  AI Voice Agent                           |
|     -> Makes outbound calls to students   |
|     -> Natural conversation about college |
|                                           |
|  ALL in one MERN stack application        |
|  with TypeScript                          |
+------------------------------------------+

+--------------------------------------+
|          FRONTEND (React + TS)        |
|                                       |
|  What users see:                      |
|  - Homepage with college info         |
|  - Login / Signup pages               |
|  - Signup popup (visitors)            |
|  - Chat + Call features (Part 2)      |
+-----------------+---------------------+
                  | Axios (HTTP requests)
+-----------------v---------------------+
|          BACKEND (Express.js + TS)     |
|                                        |
|  APIs:                                 |
|  - Auth   -> /api/auth                 |
|  - Chat   -> /api/chat (Part 2)       |
|  - Calls  -> /api/calls (Part 2)      |
+--------+------------------------------+
         |
+--------v--------+
| MongoDB Atlas    |
|                  |
| - users          |
+------------------+

edureach-platform/
|
+-- client/                              <- React Frontend
|   +-- src/
|   |   +-- App.tsx                      <- Router setup
|   |   +-- main.tsx                     <- Entry point
|   |   +-- index.css                    <- Tailwind styles
|   |   +-- data/
|   |   |   +-- content.ts              <- ALL static content
|   |   +-- components/
|   |   |   +-- Navbar.tsx
|   |   |   +-- Footer.tsx
|   |   |   +-- HeroSection.tsx
|   |   |   +-- AboutSection.tsx
|   |   |   +-- AchievementsSection.tsx
|   |   |   +-- CoursesSection.tsx
|   |   |   +-- QuotesSection.tsx
|   |   |   +-- MentorsSection.tsx       <- scroll trigger for popup
|   |   |   +-- StudentLifeSection.tsx   <- logged-in only
|   |   |   +-- EventsGallery.tsx        <- logged-in only
|   |   |   +-- CounselorCTA.tsx         <- logged-in only
|   |   |   +-- HiringStatsSection.tsx   <- logged-in only
|   |   |   +-- SignupPopup.tsx
|   |   |   +-- CallPopup.tsx            <- Placeholder (Part 2)
|   |   +-- pages/
|   |   |   +-- HomePage.tsx
|   |   |   +-- LoginPage.tsx
|   |   |   +-- SignupPage.tsx
|   |   +-- context/
|   |   |   +-- AuthContext.tsx
|   |   +-- services/
|   |       +-- api.ts                   <- Axios instance
|   |       +-- auth.service.ts
|   +-- package.json
|
+-- server/                              <- Express.js Backend
|   +-- src/
|   |   +-- app.ts                       <- Express config
|   |   +-- server.ts                    <- Entry point
|   |   +-- config/
|   |   |   +-- database.config.ts
|   |   +-- models/
|   |   |   +-- user.model.ts
|   |   +-- routes/
|   |   |   +-- auth.routes.ts
|   |   +-- controllers/
|   |   |   +-- auth.controller.ts
|   |   +-- middleware/
|   |   |   +-- auth.middleware.ts
|   |   |   +-- error-handler.middleware.ts
|   |   +-- utils/
|   |       +-- jwt.util.ts
|   |       +-- password.util.ts
|   +-- .env
|   +-- package.json



