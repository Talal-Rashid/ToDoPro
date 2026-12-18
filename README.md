# ToDoPro – Offline-First Productivity App

![Framework](https://img.shields.io/badge/Framework-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Language](https://img.shields.io/badge/Language-Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Architecture](https://img.shields.io/badge/Storage-Offline--First-6A5ACD?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active_Development-orange?style=for-the-badge)

An offline-first productivity application built with Flutter and Dart, bringing task management, notes, and deadline tracking together in one place. ToDoPro focuses on customizable organization and intelligent, time-based urgency evaluation, with local SQLite storage for persistent access without an internet connection.

## Features

### Task Management
- Create and organize tasks using customizable categories and subcategories.
- Assign custom urgency levels to tasks.
- Set deadlines and manage upcoming tasks.
- Configure recurring tasks and task reminders.

### Dynamic Urgency Management
- Automatically evaluate task urgency based on approaching deadlines.
- Support configurable time-based urgency thresholds, ranging from hours to weeks and months.
- Reassess urgency as deadlines approach rather than relying on manually assigned static priorities.

### Notes
- Dedicated space for creating and managing personal notes.
- Support for organizing and editing notes.

### Deadline Management
- Dedicated view for monitoring upcoming deadlines.
- Centralized visibility of time-sensitive tasks.

### Customization
- Manage categories, subcategories, and urgency levels.
- Centralized application settings.
- Dark-themed Material UI.

## Planned Features

The following capabilities are part of the intended product scope and should be treated as roadmap items until implemented:

- Calendar-based task visualization.
- Configurable notification and alarm reminders.
- Additional repeat scheduling options.
- Standalone notes with lists, canvas-style content, and image support.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Dart |
| Framework | Flutter |
| Local Database | SQLite |
| Database Package | sqflite |
| Date and Time Formatting | intl |
| UI | Material Design |

## Architecture and Data Storage

ToDoPro follows an offline-first approach, using a local SQLite database to persist application data. The application does not require an active internet connection for its core productivity features.

Task organization and urgency evaluation are designed around customizable categories, subcategories, and deadline-based thresholds.

## Getting Started

### Prerequisites
- Flutter SDK
- Dart SDK (included with Flutter)
- Android Studio or another compatible Flutter development environment
- Android emulator or physical Android device

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Talal-Rashid/ToDoPro.git
   ```

2. Navigate to the project directory:

   ```bash
   cd ToDoPro
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Check your Flutter development environment:

   ```bash
   flutter doctor
   ```

5. Run the application:

   ```bash
   flutter run
   ```

## Project Status

Under active development. Features are being developed incrementally, with the goal of providing a comprehensive offline-first productivity experience.
