🐝 Hive

Modern Dark-Themed Full-Stack Web Messaging & Social Platform

Fast, sleek, and interactive web messaging featuring Direct Chats, Dynamic Group Management, PHP Backend Integration, and Live Network Speed Telemetry.

📖 About The Project

Hive is a full-stack web messaging and social application crafted with PHP, HTML, CSS, and Vanilla JavaScript. Designed around a sleek Midnight Dark (#09090B) and Amber Gold (#FFB800) aesthetic, Hive delivers an intuitive, responsive communication experience without heavy framework overhead.

Whether chatting one-on-one, collaborating inside custom groups, or managing user profiles, Hive pairs clean UI/UX principles with server-side PHP logic and interactive client-side features—including a dynamic network speed monitor that visually drives the Hive brand icon's rotation speed in real time.

🎥 Demo Video

Note: Check out the full walkthrough demo on LinkedIn or add your local demo recording link/preview here to see Hive's messaging, group modals, and live network speed indicator in action!

✨ Key Features

💬 Direct & Group Messaging:

Seamless switching between private 1-on-1 conversations and multi-member group chats.

Real-time message rendering (send()) powered by PHP backend endpoints and dynamic JavaScript DOM updates.

👥 Dynamic Group Management (group.html / group.js):

Create custom groups on the fly (newGroup() / createGroup()).

Interactive member management modal (memberPop()) allowing you to view, add (addMember()), or remove members with instant member-count updates (updateMemberCountDisplay()).

Circular user avatars and intuitive action controls.

⚙️ PHP Backend Integration:

Server-side request handling, user session management, and persistent data storage.

Seamless communication between client-side JavaScript and PHP scripts.

📡 Live Network Speed Indicator (MB/s):

Real-time connection speed monitoring displayed in signature Amber Gold next to the Hive brand header.

Dynamic Brand Animation: The rotation speed of the Hive icon dynamically scales up or down based on your current network speed.

👤 User Profile Customization (profile.html):

Dedicated profile management view with instant avatar/profile picture updates while maintaining persistent user identity.

Symmetrical, modern card-based layout.

🎨 High-Contrast Dark UI:

Carefully tuned dark palette (#09090B background with #FFB800 gold accents) designed for eye comfort and visual clarity.

🛠️ Built With

PHP – Server-side logic, authentication/sessions, and database/API handling.

HTML5 – Semantic structure across Direct Chat, Group Chat, and Profile views.

CSS3 – Custom properties, Flexbox/Grid symmetrical layouts, smooth transitions, and keyframe animations.

Vanilla JavaScript (ES6+) – Asynchronous requests, DOM manipulation, state management for group members, and network speed calculation.


🚀 Getting Started

Because Hive uses PHP on the backend, you will need a local PHP server environment (such as XAMPP, WAMP, Laragon, or the built-in PHP server) to run it locally.

Clone the repository into your server's root directory (e.g., htdocs for XAMPP):

git clone https://github.com/nedaloo/social-media-web-.git


Navigate to the project directory:

cd social-media-web-


Run the project:

Option A (XAMPP / WAMP / Laragon): Start Apache (and MySQL if used) from your control panel, then open http://localhost/social-media-web-/ in your browser.

Option B (PHP Built-in Server): Run the following command inside the project folder:

php -S localhost:8000


Then visit http://localhost:8000 in your browser.

🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

Fork the Project

Create your Feature Branch (git checkout -b feature/AmazingFeature)

Commit your Changes (git commit -m 'Add some AmazingFeature')

Push to the Branch (git push origin feature/AmazingFeature)

Open a Pull Request

👨‍💻 Author

Nedal

GitHub: @nedaloo
