# EstatePro CRM - Personal Real Estate Business OS

A production-ready, premium Personal Real Estate CRM Mobile App built with Flutter. Designed specifically for solo real estate brokers managing buyers, sellers, properties, follow-ups, and daily operations.

## Features

### Core Modules
- **Dashboard** - Morning briefing with KPIs, today's priorities, lead status, upcoming activities, revenue summary
- **Lead Management** - Complete CRUD with roles (Buyer/Seller/Broker/Investor/Builder), sources, priority, status tracking
- **Property Management** - Full property catalog with images, documents, maps, pricing, features
- **Visit Management** - Schedule and track property visits with feedback and photos
- **Follow-up System** - Smart reminders with swipe actions, overdue tracking, completion status
- **Task Manager** - Priority-based tasks with due dates, recurring support
- **Call Log** - Record calls with outcomes, notes, and next actions
- **Meeting Tracker** - Schedule meetings with reminders
- **Calendar** - Monthly view with all events (visits, meetings, calls, follow-ups)

### Advanced Features
- **Universal Search** - Search across leads, properties, contacts
- **Smart Filters** - Filter by priority, status, role, location, budget
- **Reports & Analytics** - Daily/Weekly/Monthly reports with charts (Pie, Line, Bar)
- **AI Features** - AI conversation summary, follow-up suggestions, lead scoring, daily summaries
- **Notifications** - Morning summary, follow-up reminders, visit alerts
- **Offline First** - Works without internet, syncs when connected
- **Data Export** - Export to Excel/CSV
- **Backup** - Automatic backup to Supabase

### UI/UX
- **Premium Design** - Inspired by Linear, Notion, HubSpot, Superlist
- **Royal Blue + White Theme** - Professional, clean aesthetic
- **Smooth Animations** - Flutter Animate for delightful transitions
- **Glass Morphism** - Modern glass-effect elements
- **Skeleton Loading** - Beautiful loading states
- **Empty States** - Helpful empty state illustrations
- **Responsive** - Works on all screen sizes

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | Flutter 3.16+ |
| **Language** | Dart 3.0+ |
| **State Management** | Riverpod 2.4+ |
| **Navigation** | GoRouter |
| **Backend** | Supabase (PostgreSQL) |
| **Auth** | Supabase Auth |
| **Offline Cache** | Hive |
| **Charts** | FL Chart |
| **Calendar** | Table Calendar |
| **Animations** | Flutter Animate |
| **AI** | Google Gemini |
| **Push Notifications** | flutter_local_notifications |
| **Background Sync** | Workmanager |

## Project Structure

```
real_estate_crm/
├── lib/
│   ├── main.dart                      # App entry point
│   ├── main_screen.dart               # Bottom navigation shell
│   ├── core/
│   │   ├── constants/
│   │   │   ├── app_colors.dart        # Royal Blue theme system
│   │   │   └── app_constants.dart     # App constants
│   │   ├── errors/
│   │   │   ├── exceptions.dart        # Custom exceptions
│   │   │   └── failures.dart          # Failure classes
│   │   ├── extensions/
│   │   │   ├── context_extensions.dart # BuildContext extensions
│   │   │   └── string_extensions.dart # String & DateTime extensions
│   │   ├── theme/
│   │   │   └── app_theme.dart         # Light/Dark themes
│   │   ├── utils/
│   │   │   ├── logger.dart            # App logger
│   │   │   └── notification_service.dart # Push notifications
│   │   └── widgets/
│   │       └── empty_state.dart       # Reusable empty/error states
│   ├── data/
│   │   ├── datasources/               # API & local data sources
│   │   ├── models/
│   │   │   └── lead_model.dart        # Data models (DTOs)
│   │   └── repositories/              # Repository implementations
│   ├── domain/
│   │   ├── entities/                  # Business entities
│   │   │   ├── lead.dart              # Lead entity with Freezed
│   │   │   ├── property.dart          # Property entity
│   │   │   ├── visit.dart             # Visit entity
│   │   │   ├── task.dart              # Task entity
│   │   │   ├── follow_up.dart         # Follow-up entity
│   │   │   ├── note.dart              # Note entity
│   │   │   ├── document.dart          # Document entity
│   │   │   ├── user.dart              # User entity
│   │   │   ├── activity_log.dart      # Activity log entity
│   │   │   └── dashboard_summary.dart # Dashboard KPI entity
│   │   ├── repositories/              # Repository interfaces
│   │   └── usecases/                  # Business logic use cases
│   ├── features/
│   │   ├── auth/
│   │   │   └── screens/
│   │   │       ├── login_screen.dart
│   │   │       └── signup_screen.dart
│   │   ├── dashboard/
│   │   │   └── screens/
│   │   │       └── dashboard_screen.dart
│   │   ├── leads/
│   │   │   └── screens/
│   │   │       ├── lead_list_screen.dart
│   │   │       ├── lead_detail_screen.dart
│   │   │       ├── lead_create_screen.dart
│   │   │       └── lead_edit_screen.dart
│   │   ├── properties/
│   │   │   └── screens/
│   │   │       ├── property_list_screen.dart
│   │   │       ├── property_detail_screen.dart
│   │   │       └── property_create_screen.dart
│   │   ├── visits/
│   │   │   └── screens/
│   │   │       ├── visit_list_screen.dart
│   │   │       └── visit_create_screen.dart
│   │   ├── tasks/
│   │   │   └── screens/
│   │   │       └── task_list_screen.dart
│   │   ├── followups/
│   │   │   └── screens/
│   │   │       └── followup_list_screen.dart
│   │   ├── calendar/
│   │   │   └── screens/
│   │   │       └── calendar_screen.dart
│   │   ├── search/
│   │   │   └── screens/
│   │   │       └── search_screen.dart
│   │   ├── reports/
│   │   │   └── screens/
│   │   │       └── reports_screen.dart
│   │   ├── settings/
│   │   │   └── screens/
│   │   │       └── settings_screen.dart
│   │   └── contacts/
│   │       └── screens/
│   │           └── contacts_screen.dart
│   ├── providers/
│   │   ├── providers.dart             # Main app providers
│   │   └── auth_provider.dart         # Authentication provider
│   ├── routing/
│   │   └── app_router.dart            # GoRouter configuration
│   └── services/
│       ├── connectivity_service.dart  # Network monitoring
│       ├── background_sync_service.dart # Background sync
│       └── hive_service.dart          # Local cache service
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql     # Complete database schema
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
├── pubspec.yaml
└── analysis_options.yaml
```

## Getting Started

### Prerequisites
- Flutter SDK >= 3.16.0
- Dart SDK >= 3.0.0
- Supabase account (free tier works)

### 1. Clone & Setup
```bash
git clone <repo-url>
cd real_estate_crm
flutter pub get
```

### 2. Configure Supabase
1. Create a new project on [Supabase](https://supabase.com)
2. Go to SQL Editor and run the migration file: `supabase/migrations/001_initial_schema.sql`
3. Copy your Supabase URL and Anon Key from Settings > API
4. Update `lib/core/constants/app_constants.dart`:
```dart
static const String supabaseUrl = 'YOUR_SUPABASE_URL';
static const String supabaseAnonKey = 'YOUR_SUPABASE_ANON_KEY';
```

### 3. Configure Google Gemini (for AI features)
1. Get API key from [Google AI Studio](https://makersuite.google.com)
2. Update `lib/core/constants/app_constants.dart`:
```dart
static const String geminiApiKey = 'YOUR_GEMINI_API_KEY';
```

### 4. Run the app
```bash
flutter run
```

For release build:
```bash
flutter build apk --release
```

## Database Schema Highlights

### Security
- Row Level Security (RLS) enabled on all tables
- Users can only access their own data
- Automatic profile creation on signup
- Encrypted data at rest

### Indexes
- Optimized indexes for fast search on leads, properties
- GIN indexes for full-text search (name, phone, location)
- Partial indexes for active records only

### Triggers
- Auto-update `updated_at` timestamps
- Auto-create profile on signup
- Activity logging on lead creation

## Performance Optimizations

- **Lazy Loading** - Paginated data loading
- **Image Caching** - Cached network images
- **Offline First** - Hive local cache
- **Background Sync** - Workmanager for periodic sync
- **Debounced Search** - 300ms debounce on search
- **Skeleton Loading** - Beautiful loading states
- **Efficient Rebuilds** - Riverpod for selective rebuilds

## Architecture

```
UI Layer (Screens & Widgets)
    |
State Layer (Riverpod Providers)
    |
Domain Layer (Entities & Use Cases)
    |
Data Layer (Models & Repositories)
    |
Sources (Supabase / Hive)
```

- **Clean Architecture** - Clear separation of concerns
- **Repository Pattern** - Abstract data sources
- **Freezed** - Immutable entities with code generation

## License

This project is for personal use. All rights reserved.

## Support

For issues or feature requests, please contact the developer.