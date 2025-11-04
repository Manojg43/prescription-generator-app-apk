# Prescription Generator - Multi-Page Hospital Management System

A comprehensive hospital prescription management system built with React, Material-UI, and Firebase. This application is organized into three distinct pages for managing treatments, patients, and patient history.

## 🎯 Multi-Page Architecture

The application has been refactored into three main pages:

### 1. Doctor/Admin Configuration Page (`/`)
- **Purpose**: Predefine and manage master data for the system
- **Features**:
  - Add and manage **Treatments** (stored in `treatments` collection)
  - Add and manage **Pains** (stored in `pains` collection)
  - Add and manage **Medicines** (stored in `medicines` collection)
  - Add and manage **Doses** (stored in `doses` collection)
  - Delete functionality for all master data items
  - Real-time updates from Firebase

### 2. Patient Management Page (`/patient`)
- **Purpose**: Patient registration and prescription generation
- **Features**:
  - **Dynamic Patient Search**: Search by mobile number with autocomplete
  - **Auto-fill Patient Data**: Automatically fills patient details if mobile number exists in database
  - **New Patient Registration**: Add new patients if mobile number not found
  - **Patient Fields**: First name, Last name, Address, Mobile number
  - **Treatment Selection**: Select pain and treatment from predefined options
  - **Prescription Generation**: 
    - Select medicines and doses from dropdown lists (pre-populated from database)
    - Add multiple medicine-dose combinations
    - Save prescription with patient name, date & time to database
    - Auto-download prescription as PDF

### 3. Patient History Page (`/history`)
- **Purpose**: View and manage patient visit history
- **Features**:
  - **Dynamic Search**: Search by first name, last name, or mobile number (results appear without pressing Enter)
  - **Patient Statistics**: Display visit count, treatments given, prescriptions for each patient
  - **Date Filter**: Filter patient history by date range using Material-UI date pickers
  - **Export Options**: Export patient history to PDF and Excel formats

## 🎨 Key Features

### Multi-page Navigation
- React Router for seamless page transitions
- Three distinct pages:
  1. Doctor/Admin setup (`/`)
  2. Patient management (`/patient`)
  3. History view (`/history`)

### Master Data Management
- CRUD operations for Treatments, Pains, Medicines, and Doses
- Pre-configuration of all dropdown options
- Centralized data management for doctors/admins

### Smart Search & Autocomplete
- Real-time patient search without form submission
- Autocomplete suggestions for patient mobile numbers
- Dynamic search in history page

### Date & Time Tracking
- All patient registrations timestamped
- All prescriptions timestamped
- Date filter for historical data
- Display of visit count per patient

### PDF & Excel Export
- Individual prescription PDF generation
- Bulk history export to PDF with tables
- Excel export with complete prescription details
- Professional PDF formatting with jsPDF

## 📂 Project Structure

```
prescription-generator-react/
├── public/
│   ├── index.html
│   └── manifest.json           # PWA manifest for APK generation
├── src/
│   ├── pages/
│   │   ├── DoctorAdminPage.js      # Master data management
│   │   ├── PatientPage.js          # Patient registration & prescriptions
│   │   └── PatientHistoryPage.js   # History view & export
│   ├── App.js                      # Main app with routing
│   ├── App.css
│   ├── firebase.js                 # Firebase configuration
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## 🔄 Recent Updates

**Multi-page upgrade**: 
- ✅ Doctor/admin treatment setup with CRUD operations
- ✅ Patient add/search/prescribe UI with autocomplete
- ✅ History search/export with PDF and Excel functionality
- ✅ Material-UI components throughout
- ✅ Firebase Firestore integration for all collections
- ✅ Date range filtering
- ✅ Auto-download prescriptions
- ✅ Added manifest.json for PWA/APK support

## 📱 APK Generation Guide

This repository is configured to generate Android APK files using two methods: Capacitor and PWABuilder.

### Method 1: Using Capacitor (Recommended for Full Native Features)

#### Prerequisites
- Node.js and npm installed
- Android Studio installed
- Java Development Kit (JDK) 11 or higher

#### Steps:

1. **Install Capacitor**
   ```bash
   npm install @capacitor/core @capacitor/cli
   npm install @capacitor/android
   ```

2. **Initialize Capacitor**
   ```bash
   npx cap init
   ```
   - App name: `Prescription Generator`
   - App ID: `com.prescription.generator` (or your preferred package name)
   - Web directory: `build`

3. **Build the React App**
   ```bash
   npm run build
   ```

4. **Add Android Platform**
   ```bash
   npx cap add android
   ```

5. **Sync Web Assets to Android**
   ```bash
   npx cap sync android
   ```

6. **Open in Android Studio**
   ```bash
   npx cap open android
   ```

7. **Build APK in Android Studio**
   - In Android Studio, go to `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
   - The APK will be generated in `android/app/build/outputs/apk/debug/`

8. **For Signed Release APK**
   - Go to `Build` → `Generate Signed Bundle / APK`
   - Follow the wizard to create a keystore and sign your APK
   - Release APK will be in `android/app/build/outputs/apk/release/`

### Method 2: Using PWABuilder (Quick and Easy)

#### Prerequisites
- A deployed web app (on Firebase Hosting, Netlify, Vercel, etc.)
- manifest.json configured (already included in `/public`)

#### Steps:

1. **Deploy Your React App**
   ```bash
   npm run build
   # Deploy to your hosting platform
   ```

2. **Visit PWABuilder**
   - Go to [https://www.pwabuilder.com/](https://www.pwabuilder.com/)

3. **Generate APK**
   - Enter your deployed app URL
   - Click "Start"
   - Review the PWA score and manifest
   - Click on "Package For Stores"
   - Select "Android" and click "Generate"
   - Download the generated APK

4. **Customize (Optional)**
   - You can customize icons, splash screens, and other settings before generating
   - Ensure your manifest.json has all required fields

### manifest.json Configuration

The `manifest.json` file in `/public` directory is pre-configured with:
- App name and short name
- Icons (192x192 and 512x512)
- Display mode: standalone
- Start URL
- Theme and background colors
- Orientation: portrait

**Important**: Replace placeholder icons with your actual app icons before generating APK.

### Firebase Hosting Deployment (for PWABuilder)

If using Firebase Hosting:

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize Firebase
firebase init hosting

# Deploy
npm run build
firebase deploy
```

### Testing Your APK

1. **Enable Unknown Sources** on your Android device
   - Settings → Security → Enable "Unknown Sources"

2. **Install the APK**
   - Transfer the APK to your device
   - Open the APK file to install

3. **Test All Features**
   - Verify all pages load correctly
   - Test Firebase connectivity
   - Check PDF generation
   - Verify search and export functions

### APK Optimization Tips

1. **Reduce Bundle Size**
   ```bash
   # Analyze bundle
   npm run build -- --stats
   ```

2. **Enable Service Worker** (for offline support)
   - Uncomment service worker in `src/index.js`
   - This enables offline functionality

3. **Optimize Images**
   - Use WebP format for images
   - Compress icons and assets

4. **Configure App Permissions** (Capacitor only)
   - Edit `android/app/src/main/AndroidManifest.xml`
   - Add required permissions (Internet, Storage, etc.)

### Troubleshooting

**Issue**: APK won't install
- **Solution**: Enable "Install from Unknown Sources" in device settings

**Issue**: Firebase not connecting in APK
- **Solution**: Ensure Firebase config is correct and API keys are not restricted to specific domains

**Issue**: PDF generation fails in APK
- **Solution**: Check that jsPDF is properly bundled and fonts are included

**Issue**: Icons not showing
- **Solution**: Ensure icon paths in manifest.json are correct and icons exist in `/public` folder

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Manojg43

## 🙏 Acknowledgments

- Material-UI for the excellent component library
- Firebase for the real-time database
- jsPDF and xlsx for export functionality
- Capacitor for native mobile app capabilities
- PWABuilder for easy APK generation
