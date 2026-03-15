# TailorPro Desktop

A professional Tailor Management ERP for Windows Desktop, developed by UmmiSofts.

## Features

- **Order Management**: Create, track, and manage tailoring orders with detailed customer information
- **Customer Management**: Maintain customer records with order history
- **Measurements**: Store and manage precise measurements for different clothing types (Shirt, Pant, Suit)
- **Payment Tracking**: Track payments with advance, remaining amount, and payment status
- **Dashboard**: Visual analytics with charts and statistics
- **Order History**: Complete history of completed and paid orders
- **Google Drive Sync**: Cloud backup and sync functionality
- **Multi-language**: Support for English and Urdu
- **Offline-first**: Works without internet, syncs when connected

## Screenshots

The app includes the following screens:
- Splash Screen with app branding
- Login Screen with Google Sign-In
- Dashboard with statistics and charts
- Orders Management
- Order Form (Create/Edit)
- Order History
- Customer Management
- Customer Form
- Settings
- Google Account Management

## Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Windows development environment
- Android Studio or Visual Studio Code

### Installation

1. **Clone or extract the project**
   ```bash
   cd tailorpro_desk
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Generate code (Hive adapters, JSON serialization)**
   ```bash
   flutter pub run build_runner build --delete-conflicting-outputs
   ```

4. **Generate localizations**
   ```bash
   flutter gen-l10n
   ```

5. **Add Inter font files**
   - Download Inter font family
   - Place in `assets/fonts/` directory:
     - Inter-Regular.ttf
     - Inter-Medium.ttf
     - Inter-SemiBold.ttf
     - Inter-Bold.ttf

6. **Run the app**
   ```bash
   flutter run -d windows
   ```

### Building for Production

```bash
flutter build windows --release
```

The built executable will be in `build/windows/x64/runner/Release/`

## Google Cloud Console Setup (Required for Drive Sync)

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable Google Drive API
4. Create OAuth 2.0 credentials (Desktop application type)
5. Download the client ID
6. Update `lib/services/google_drive_service.dart` with your client ID:
   ```dart
   static const String _clientId = 'YOUR_CLIENT_ID.apps.googleusercontent.com';
   ```
7. Configure OAuth consent screen with scopes: `email`, `profile`, `drive.file`

## Project Structure

```
lib/
├── main.dart              # App entry point
├── app.dart               # Exports for the app
├── constants/
│   ├── app_colors.dart    # Color definitions
│   ├── app_theme.dart     # Theme configuration
│   └── app_constants.dart # App constants and enums
├── l10n/
│   ├── app_en.arb         # English translations
│   ├── app_ur.arb         # Urdu translations
│   └── l10n.dart          # Localization helper
├── models/
│   └── app_models.dart    # All models (Order, Customer, etc.)
├── services/
│   ├── database_service.dart      # Hive database operations
│   ├── google_drive_service.dart  # Google Drive sync
│   └── auth_service.dart          # Authentication
├── providers/
│   └── app_provider.dart  # Main state management
├── screens/
│   ├── splash_screen.dart
│   ├── login_screen.dart
│   ├── home_screen.dart
│   ├── dashboard_screen.dart
│   ├── orders_screen.dart
│   ├── order_form_screen.dart
│   ├── order_history_screen.dart
│   ├── customers_screen.dart
│   ├── customer_form_screen.dart
│   ├── settings_screen.dart
│   └── google_account_screen.dart
├── widgets/
│   ├── app_widgets.dart       # Reusable widgets
│   ├── dashboard_widgets.dart # Dashboard charts
│   └── order_widgets.dart     # Order-related widgets
└── utils/
    ├── navigation_helper.dart
    ├── snackbar_helper.dart
    └── helpers.dart
```

## Database

The app uses Hive for local storage:
- Database location: `%APPDATA%/tailorpro_db/` or `Documents/tailorpro_db/`
- Orders are stored with embedded customer data
- Customer uniqueness is determined by phone number
- Updating a customer updates all their orders (cascade)
- Deleting a customer deletes all their orders

## Key Concepts

### Order Status
- **Pending**: Order created, not started
- **In Progress**: Order being worked on
- **Completed**: Order finished

### Payment Status
- **Paid**: Full payment received
- **Unpaid**: Payment pending (can be completed orders with pending payment)

### Order History
Orders that are both **Completed** AND **Paid** appear in Order History.

## Developer Information

- **Developer**: UmmiSofts
- **Email**: ummisofts@gmail.com
- **Version**: 1.0.0+1
- **License**: Commercial

## Support

For support, contact ummisofts@gmail.com

## Acknowledgments

- Flutter Team for the amazing framework
- Hive for efficient local storage
- Google Sign In for authentication
