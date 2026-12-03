<div align="center">

# 👋 Hi, I'm **Yousef Elwageeh**

### 🚀 Flutter Developer | Crafting Beautiful Mobile & Web Experiences

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=2196F3&center=true&vCenter=true&width=435&lines=Flutter+Developer+%F0%9F%93%B1;Mobile+%26+Web+Expert+%F0%9F%92%BB;Clean+Code+Enthusiast+%E2%9C%A8" alt="Typing SVG" />

<br/>

[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-2196F3?style=for-the-badge)](https://yousefelwageeh.vercel.app/)
[![Resume](https://img.shields.io/badge/📄_Resume-FF5722?style=for-the-badge)](https://drive.google.com/file/d/1f2Hnbx1ZA4V8P4rPwKDs22wjYekIMnJS/view?usp=drive_link)
[![Email](https://img.shields.io/badge/📧_Email-EA4335?style=for-the-badge)](mailto:alwgeh26@gmail.com)

**💼 Currently Building at** [**Vowalaa**](https://www.vowalaa.com/)

<br/>

<img src="https://user-images.githubusercontent.com/74038190/229223156-0cbdaba9-3128-4d8e-8719-b6b4cf741b67.gif" width="400">

</div>

---

## 🌐 Connect With Me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yousef-elwageeh/)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/profile.php?id=100009439773463)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alwgeh26@gmail.com)

</div>

---

## 🛠️ Tech Stack

<div align="center">

### Languages & Frameworks
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

### Tools & Technologies
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Adobe XD](https://img.shields.io/badge/Adobe_XD-FF61F6?style=for-the-badge&logo=adobe-xd&logoColor=white)

</div>

---

## 🚀 Featured Projects

### 🎓 AL-AREF (العارف)

Al-Aref is the student app for private teacher platforms. Every teacher or learning center runs their own platform, and the app opens it with the teacher's own look: colors, fonts and logo. One account works on every platform you study on.

**Features:**
- Open your teacher's platform with a teacher code, a link or a QR code, and switch between platforms from one account.
- Browse a platform's courses without an account, then sign in when you want to watch or join.
- Pick up where you stopped: continue watching from the last lesson, and track your progress in every course.
- Take exams and assignments with a live timer. Every answer is saved as you go, so you can resume if the app closes. Multiple-answer questions are supported.
- Activate course, lesson and bundle access with a teacher's code.
- Ask the study assistant about a lesson, even about the exact moment in the video you paused on.
- Ask your teacher questions in course Q&A, and read the published answers.
- Let a parent follow your progress, only with your approval.
- Invite friends with a referral code, where your teacher turns it on.
- Lessons play in the app: encrypted HLS, Bunny, or YouTube. Screen capture is blocked while a lesson plays, and a watermark carries your name.

**What Makes Al-Aref Unique?**
- One codebase for every teacher: each platform's design comes from the server, so a teacher's changes show up without an app update.
- Arabic-first (RTL), with light and dark mode.
- A study assistant built into every lesson, so questions get answered at the moment you ask them.


Built with Flutter · Cubit (flutter_bloc) · go_router · Dio · freezed

<p>
<a href="https://play.google.com/store/apps/details?id=com.Education.El3aref">
<img src="https://img.shields.io/badge/Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" />
</a>
<a href="https://apps.apple.com/app/idYOUR_APP_ID">
<img src="https://img.shields.io/badge/App_Store-0D6EFD?style=for-the-badge&logo=apple&logoColor=white" />
</a>
</p>

### 📚 Alaa Hamed – Official App

The official Islamic e-learning app of Sheikh Alaa Hamed, trusted by **100,000+ learners on Google Play**. Students follow structured courses in Tajweed, Fiqh, Aqeedah, Seerah and more through video, audio and reading, with quizzes, certificates and progress tracking, in a fully Arabic (RTL) experience.

**Features:**
- Structured learning paths (tracks → units → lessons) with enrollments, saved courses and search.
- Video lessons with an embedded YouTube player, plus live sessions.
- Audio lectures with a persistent mini player across the whole app.
- PDF lesson summaries, personal notes per lesson, quizzes and verifiable certificates.
- Study statistics, "continue where you left off" and recent lessons.
- Push notifications, guest mode, and light and dark themes.

**Most Complex Features:**
- **Background audio engine:** `audio_service` + `just_audio` run as a foreground media service with lock-screen and headset controls, cached streaming, and a mini player kept in sync on every screen.
- **SoundCloud stream resolution:** lecture links are resolved at runtime and the best playable stream format is chosen.
- **Offline download manager:** one global manager runs parallel downloads with live progress notifications, cancellation and storage checks, and keeps a local SQLite library for offline listening.
- **Progress tracking:** lesson progress is stored locally and on the server to power resume, recent lessons and study stats.
- **Real-time notifications:** Firebase Cloud Messaging with local notification channels, in-app notification history and deep-link redirects.
- **Production hardening:** in-app update checks, battery-optimization handling for uninterrupted playback, and tuned R8 shrinking rules.
- **Architecture:** clean layered architecture with BLoC/Cubit, `get_it` dependency injection, `Either`-based error handling and 600+ automated tests.

<p>
<a href="https://play.google.com/store/apps/details?id=com.da3wa.alaaHammed">
<img src="https://img.shields.io/badge/Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" />
</a>
<a href="https://apps.apple.com/app/idYOUR_APP_STORE_ID">
<img src="https://img.shields.io/badge/App_Store-0D6EFD?style=for-the-badge&logo=apple&logoColor=white" />
</a>
<img src="https://img.shields.io/badge/Downloads-100K%2B-F59E0B?style=for-the-badge" />
</p>


### 🎓 Quanta - Your Complete Learning Platform

Quanta is a structured learning platform that combines modern technology with high-quality educational content to support students through every stage of their academic journey.

**Key Features**
- Comprehensive course library across multiple subjects and specializations
- Interactive exams with instant results and detailed feedback
- Arabic-first user experience designed for Arabic-speaking learners
- Smart reminders, completion certificates, and study-anytime access
- Personal dashboard with performance analytics and learning history
- Secure data handling, encrypted payments, and continuous support

<p>
<a href="https://play.google.com/store/apps/details?id=com.quanta.quanta">
<img src="https://img.shields.io/badge/Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" />
</a>
<a href="https://apps.apple.com/us/app/quanta/id6753364185">
<img src="https://img.shields.io/badge/App_Store-0D6EFD?style=for-the-badge&logo=apple&logoColor=white" />
</a>
</p>

**Highlights:** `E-Learning` `Assessment System` `Progress Tracking` `Arabic UX`  
**Tech:** `Flutter` `flavors` `API Integration`

### 🏗️ Arkan - Field-First Construction Companion

Arkan is built for site engineers, foremen, and project managers who need reliable tools on construction sites, with full offline support and seamless sync when connectivity returns.

**Key Features**
- Offline-first workflow for drawings, tasks, and inspections
- Full-resolution PDF drawings viewer with zoom, navigation, and issue pinning
- Structured tasks and inspections with templates, checklists, signatures, and photo attachments
- Organized files and documents with offline availability controls
- Notification center, project activity feed, and clear sync status indicators
- Secure authentication, project switching, and role-aware team views

<p>
<a href="https://play.google.com/store/apps/details?id=com.arkan.mobile">
<img src="https://img.shields.io/badge/Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" />
</a>
<a href="https://apps.apple.com/us/app/arkancs/id6759556583">
<img src="https://img.shields.io/badge/App_Store-0D6EFD?style=for-the-badge&logo=apple&logoColor=white" />
</a>
</p>

**Highlights:** `Offline-First` `Drawings Viewer` `Tasks & Inspections` `Project Sync`  
**Tech:** `Flutter` `REST APIs` `Local Storage`

### 🎯 Ajman Police Club

The Police Club for Sports and Shooting is a club that aims to improve the quality of healthy and sports life.

<p>
<a href="https://play.google.com/store/apps/details?id=com.vowalaa.ajman_app">
<img src="https://img.shields.io/badge/Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" />
</a>
<a href="https://apps.apple.com/us/app/ajman-police-club/id6463653002">
<img src="https://img.shields.io/badge/App_Store-0D6EFD?style=for-the-badge&logo=apple&logoColor=white" />
</a>
</p>

**Tech:** `Flutter` `Firebase` `REST APIs`

### 🧩 SABEQ

Sabeq revolutionizes the way you train, learn, and explore by introducing gamified, interactive challenges for all audiences. Whether you're a corporate trainer, an adventurer, a student, or a tourist, Sabeq offers exciting experiences tailored just for you.

**Features:**
- For corporates and trainers: create engaging games to boost teamwork, skills, and productivity.
- For individuals: enjoy thrilling adventures like scavenger hunts and interactive challenges.
- For schools: make learning fun with gamified educational activities for students.
- For tourists: discover cities through fun, interactive exploration games.

**What Makes Sabeq Unique?**
- Various challenge types, including trivia, photos, videos, GPS, QR codes, races, and more.
- Advanced options such as timed challenges, location-based tasks, and customizable rules.
- Analytics and leaderboards to track performance and encourage friendly competition.

Start your journey today with Sabeq and turn every experience into a fun and rewarding adventure.

<p>
<a href="https://play.google.com/store/search?q=sabeq&c=apps&hl=en">
<img src="https://img.shields.io/badge/Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" />
</a>
<a href="https://apps.apple.com/us/app/sabeq/id6503046545">
<img src="https://img.shields.io/badge/App_Store-0D6EFD?style=for-the-badge&logo=apple&logoColor=white" />
</a>
</p>

**Tech:** `Flutter` `Gamification` `Cloud Services`

### 🏃‍♂️ Sabeq Active

**Sabeq Active - Your Steps. Your Journey. Your Medal.**

Join virtual walking challenges from anywhere and earn real medals shipped to your door. Whether you're walking at home, outdoors, or on a treadmill, every step counts.

Explore routes inspired by real Arab landmarks like Hatta, Wadi Rum, and more. Stay active, motivated, and connected to a fitness-loving community.

- Virtual challenges you can complete at your own pace
- Real medals delivered to your home
- Track your progress and celebrate every milestone
- Walk solo or with friends

Download Sabeq Active and start walking toward your next achievement.

<p>
<a href="https://play.google.com/store/apps/details?id=com.vowalaa.sabeq_active">
<img src="https://img.shields.io/badge/Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" />
</a>
<a href="https://apps.apple.com/us/app/sabeq-active/id6749004354">
<img src="https://img.shields.io/badge/App_Store-0D6EFD?style=for-the-badge&logo=apple&logoColor=white" />
</a>
</p>

**Tech:** `Flutter` `Firebase` `Health APIs`
<!--
### 🚖 TaxiDriver App

Taxi solution with real-time tracking and driver features.

<p>
<a href="https://youtu.be/C7VtIwnSvhI">
<img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" />
</a>
</p>

**Status:** Under Review
-->
### 📱 More Coming Soon...

Exciting new projects in development.


---
<!--
## 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=yousefelwageeh&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub Stats" height="170"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=yousefelwageeh&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" height="170"/>

<br/>

![](https://github-readme-streak-stats.herokuapp.com/?user=yousefelwageeh&theme=tokyonight&hide_border=true)

</div>

---
-->
<div align="center">

### 💭 _"Code with purpose, design with passion."_

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>


