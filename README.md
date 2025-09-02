# VibeGames - React Native Universal App

> **TikTok-style Gaming Platform** built with Expo, React Native, and Firebase

## 🎮 **Project Overview**

VibeGames is a social gaming platform where users can create, share, and play HTML5 games in a TikTok-style infinite scroll feed. Users can generate games using AI, interact through likes and comments, and build their gaming profiles.

## 🏗️ **Architecture**

- **Frontend**: React Native (Expo) with TypeScript
- **Backend**: Firebase Firestore 
- **Authentication**: Firebase Auth with Google Sign-In
- **AI Integration**: OpenAI GPT for game generation
- **Platform**: iOS, Android, Web (Universal App)

## 📊 **Firebase Database Structure**

> **Last Updated**: August 22, 2025  
> **Project ID**: `vibegames-platform`

### **Main Collections Overview**

```
vibegames-platform/
├── games/              (14 documents) - Published HTML5 games
├── users/              (6 documents)  - User profiles & stats  
├── game_stats/         (1 document)   - Platform analytics
├── platform_stats/     (1 document)   - Global platform metrics
└── app_config/         (1 document)   - App configuration & settings
```

---

## 🎯 **Collection Details**

### **1. `games/` Collection** 
**📄 Documents: 14 | Purpose: HTML5 games feed**

**Fields:**
```typescript
{
  id: string                    // Unique game identifier
  title: string                 // Game display name
  author: string                // Creator handle (@username)
  html: string                  // Complete HTML5 game code
  description: string           // Game description
  category: string              // "AI Generated", etc.
  difficulty: string            // "easy" | "medium" | "hard"
  duration: number              // Expected play time (seconds)
  
  // Engagement Metrics
  likes: number                 // Total likes (-2 to 1 range observed)
  views: number                 // Total views (99-191 range)
  plays: number                 // Total plays (19-66 range)
  commentCount: number          // Total comments (0-1 range)
  
  // Status & Metadata
  isActive: boolean             // Game visibility status
  isPublic: boolean             // Public accessibility
  contentType: "html_game"      // Content type identifier
  createdAt: Timestamp          // Creation timestamp
  publishedAt: Timestamp        // Publication timestamp
}
```

**Sample Game:**
```json
{
  "id": "game_1755283396954_kt16qxs6a_0",
  "title": "Coffee website",
  "author": "@you",
  "category": "AI Generated",
  "difficulty": "medium",
  "duration": 60,
  "likes": 1,
  "views": 191,
  "plays": 66,
  "html": "<!DOCTYPE html>... (23,290 characters)"
}
```

---

### **2. `users/` Collection**
**👥 Documents: 6 | Purpose: User profiles & social data**

**Fields:**
```typescript
{
  // Identity
  displayName: string           // User's display name
  handle: string               // @username handle
  email: string                // Email address
  uid: string                  // Firebase Auth UID
  avatar: string               // Emoji avatar (🎮, 🦸)
  bio: string                  // Profile bio
  photoURL: string | null      // Profile photo URL
  
  // Social Data
  createdGames: string[]       // Array of created game IDs
  likedGames: string[]         // Array of liked game IDs
  
  // Aggregated Stats
  totals: {
    totalGames: number         // Games created count
    totalLikes: number         // Likes received count  
    totalViews: number         // Views received count
  }
  
  // Timestamps
  createdAt: Timestamp         // Account creation
  lastLoginAt: Timestamp       // Last login time
  updatedAt: Timestamp         // Last profile update
  migratedAt?: string          // Migration timestamp (if applicable)
}
```

**Sample Users:**
- `@you` - Platform test user
- `kenxyro` - "Prashant" (🦸)  
- `sharmaashwin4000` - "AshwinFighter" (🎮)

---

### **3. `game_stats/` Collection**
**📈 Documents: 1 | Purpose: Platform analytics**

**Document ID: `platform`**
```typescript
{
  // Core Metrics
  totalGames: 13               // Total published games
  totalUsers: 3                // Total registered users
  activeUsers: 3               // Currently active users
  
  // Engagement Analytics
  totalLikes: 49               // All likes across platform
  totalViews: 1989             // All game views
  totalPlays: 325              // All game plays
  totalComments: 0             // All comments
  totalShares: 0               // All shares
  
  // Time-based Stats
  gamesPublishedToday: 0       // Games published today
  gamesPublishedThisWeek: 0    // Games published this week
  gamesPublishedThisMonth: 0   // Games published this month
  
  // Additional Data
  topCategories: {}            // Popular game categories
  createdAt: Timestamp         // Stats collection creation
  lastUpdated: Timestamp       // Last update time
}
```

---

### **4. `platform_stats/` Collection**
**🌐 Documents: 1 | Purpose: Global platform metrics**

**Document ID: `global`**
```typescript
{
  // User Metrics
  totalUsers: 3                // Total platform users
  activeUsers: 3               // Active users
  verifiedUsers: 1             // Verified users count
  
  // Content Metrics  
  totalPosts: 0                // Legacy post count
  publishedPosts: 0            // Published posts count
  
  // Engagement Metrics
  totalLikes: 0                // Platform-wide likes
  totalViews: 0                // Platform-wide views
  totalShares: 0               // Platform-wide shares
  
  // Metadata
  version: "2.0.0"             // Platform version
  lastUpdated: Timestamp       // Last update time
}
```

---

### **5. `app_config/` Collection**
**⚙️ Documents: 1 | Purpose: App configuration & settings**

**Document ID: `settings`**
```typescript
{
  // AI Configuration
  api_key_gpt: string          // OpenAI API key
  model_name: "gpt-5"          // AI model version
  reasoning_effort: "medium"   // AI reasoning level
  verbosity: "low"             // AI response verbosity
  
  // Feature Flags
  features: {
    postPublishing: boolean    // Enable post publishing
    socialFeatures: boolean    // Enable social features
    commenting: boolean        // Enable commenting
    sharing: boolean          // Enable sharing
    following: boolean        // Enable user following
  }
  
  // Platform Limits
  limits: {
    maxPostsPerUser: number    // Max posts per user
    maxPostLength: number      // Max post content length
    maxBioLength: number       // Max bio character limit
    maxUsernameLength: number  // Max username length
  }
  
  // Moderation Settings
  moderation: {
    autoModeration: boolean    // Enable auto-moderation
    requireApproval: boolean   // Require content approval
    reportingEnabled: boolean  // Enable user reporting
  }
  
  lastUpdated: Timestamp       // Configuration last updated
}
```

---

## 🔥 **Key Performance Metrics**

### **Current Platform Status:**
- **📱 Total Users**: 6 registered users
- **🎮 Total Games**: 14 published HTML5 games  
- **👀 Total Views**: 1,989 game views
- **🎯 Total Plays**: 325 game sessions
- **❤️ Total Likes**: 49 likes given
- **💬 Comments**: 0 comments (feature unused)

### **Database Size & Performance:**
- **Games Collection**: ~23KB average HTML game size
- **User Profiles**: ~1.2KB per user profile
- **Analytics**: Real-time aggregated statistics
- **Query Performance**: Optimized for mobile feed scrolling

---

## 🚀 **Key Features**

### **Core Functionality:**
✅ **AI Game Generation** - Create HTML5 games using OpenAI GPT  
✅ **TikTok-style Feed** - Infinite scroll game discovery  
✅ **Social Interactions** - Like, view, and play games  
✅ **User Profiles** - Personal gaming statistics  
✅ **Cross-platform** - iOS, Android, and Web support  
✅ **Real-time Analytics** - Live engagement tracking  

### **Authentication:**
✅ **Google Sign-In** - Firebase Auth integration  
✅ **User Migration** - UID to username-based system  
✅ **Profile Management** - Custom avatars and bios  

### **Database Architecture:**
✅ **Optimized Reads** - Denormalized data for fast queries  
✅ **Atomic Operations** - Consistent like/view counting  
✅ **Scalable Design** - Built for thousands of games  

---

## 📱 **Technical Stack**

### **Frontend:**
- **React Native** (0.79.5) with Expo (53.0.20)
- **TypeScript** for type safety
- **Expo Router** for navigation
- **React Native Reanimated** for animations

### **Backend & Services:**
- **Firebase Firestore** for database
- **Firebase Auth** for authentication  
- **OpenAI GPT** for AI game generation
- **Expo Background Tasks** for offline generation

### **Development Tools:**
- **ESLint** for code quality
- **EAS Build** for app deployment
- **Git** for version control

---

## 🎯 **Current State**

**✅ Production Ready Features:**
- User authentication and profiles
- AI-powered game generation  
- Social gaming feed
- Real-time analytics
- Cross-platform deployment

**🔄 Active Usage:**
- 6 registered users actively creating and playing
- 14 published games with HTML5 content
- 1,989 total game views and 325 play sessions
- Real-time engagement tracking working

**🚀 Platform Health:**
- Database optimized for mobile performance
- Consistent data structure across all collections
- Real-time analytics providing insights
- Cross-platform compatibility verified

---

*This README reflects the current live database structure as of August 22, 2025. The platform is actively used with real user-generated content and engagement.*
