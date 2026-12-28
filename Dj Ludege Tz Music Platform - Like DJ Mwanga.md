# Dj Ludege Tz - Music Platform (DJ Mwanga Style)

Create a modern, professional music platform for **Dj Ludege Tz** similar to DJ Mwanga's website with the following specifications:

## Core Features & Structure

### User Authentication System
- Registration using Email and Password
- No email verification needed
- All new registrations default to "PENDING" status
- Admin manual approval required for account activation
- User can login with email and password after registration
- Session management for logged-in users
- Secure password handling and encryption

### Main Navigation & Pages
**Home Page** with main sections:
1. **LATEST UPLOADS** - New music and videos
2. **ALL MUSIC** - Complete music library
3. **VIDEOS** - DJ performance videos and music videos
4. **MIXES** - DJ mixes and sets
5. **ABOUT** - DJ Ludege Tz profile and bio

### Page Functionality

#### LATEST UPLOADS Section
- Display newest music tracks, mixes, and videos
- Featured content carousel/slider
- Quick access to recent uploads
- Trending/popular content

#### ALL MUSIC Section
- Complete music library with search and filters
- Music player with controls (play, pause, skip, volume)
- Download buttons for all tracks
- Track listings with artist info, duration, and genre
- Organized by categories/genres

#### VIDEOS Section  
- DJ performance videos
- Music videos
- Behind-the-scenes content
- Video player with HD quality
- Video thumbnails gallery

#### MIXES Section
- DJ mix sets and compilations
- Long-form audio content
- Mix descriptions and tracklists
- Downloadable DJ sets

#### ABOUT Section
- DJ Ludege Tz biography and story
- Social media links
- Contact information
- Booking/collaboration details

### Admin Panel (Hidden Route)
**Access**: Only via direct URL `/admin` (not visible in main navigation)
**Login Credentials**: 
- Email: "Weka email yako"
- Password: "Weka password yako"

**Admin Capabilities**:
- View all registered users
- Approve/Reject user registrations
- Upload new music tracks (MP3, WAV formats)
- Upload videos (MP4, AVI formats)
- Upload DJ mixes and sets
- Add track information (title, artist, genre, duration)
- Edit existing uploads
- Delete music/videos
- Remove users from system
- Manage content categories
- View download/stream statistics

### Database Schema (Supabase Integration)

#### Users Table
```sql
- id (uuid, primary key)
- email (text, unique)
- password (text, hashed)
- name (text)
- status (text: 'PENDING' or 'APPROVED')
- created_at (timestamp)
```

#### Music Table  
```sql
- id (uuid, primary key)
- title (text)
- artist (text)
- genre (text)
- duration (text)
- file_url (text) -- Supabase storage URL
- cover_image (text) -- Album art URL
- type (text: 'SINGLE', 'MIX', 'ALBUM')
- download_count (integer, default: 0)
- play_count (integer, default: 0)
- featured (boolean, default: false)
- created_at (timestamp)
```

#### Videos Table
```sql
- id (uuid, primary key)
- title (text)
- description (text)
- thumbnail (text)
- video_url (text) -- Supabase storage URL
- view_count (integer, default: 0)
- featured (boolean, default: false)
- created_at (timestamp)
```

#### Admin Table
```sql
- id (uuid, primary key)  
- email (text)
- password (text)
```

## Design Requirements - DJ Mwanga Style

### UI/UX Design
- **Modern Dark Theme** with vibrant accent colors
- **Professional DJ Aesthetic** - sleek, music-focused design
- **Dynamic Background** - animated or gradient backgrounds
- **Neon Accents** - Blue, purple, green highlights
- **Card-based Layout** for music and video content
- **Smooth Animations** - hover effects and transitions
- **Mobile-first Responsive** design

### Color Scheme (DJ Mwanga Style)
- **Primary**: Dark background (#1a1a1a, #0f0f0f)
- **Secondary**: White/light text (#ffffff, #f0f0f0)
- **Accents**: Electric blue (#00d4ff), neon purple (#b347ff), green (#00ff88)
- **Cards**: Semi-transparent dark cards with subtle borders

### Music Player Interface
- **Built-in HTML5 audio player** with custom dark styling
- **Waveform visualization** effects
- **Large play/pause buttons** with neon glow effects
- **Progress bar** with smooth animations
- **Volume control** with visual feedback
- **Track info display** - title, artist, duration
- **Playlist functionality**

### Video Player Interface
- **Custom HTML5 video player** with dark controls
- **Responsive video display**
- **Full-screen capability**
- **Video thumbnails** with hover effects
- **HD quality streaming**

## Technical Requirements

### Frontend
- **Modern React/Next.js** application  
- **Tailwind CSS** for styling
- **Framer Motion** for animations
- **Custom Audio/Video players**
- **Authentication forms** with validation
- **Password encryption** handling
- **File upload handling**
- **State management** for playlists
- **Responsive design**

### Backend Integration
- **Full Supabase integration** with Storage
- **File upload** to Supabase Storage
- **Real-time data** updates
- **Secure authentication**
- **Database operations** (CRUD)
- **Session management**
- **Media streaming**

### Media Handling
- **Audio formats**: MP3, WAV, M4A
- **Video formats**: MP4, WebM, AVI
- **Image upload** for album art/thumbnails
- **File compression** and optimization
- **Streaming capabilities**
- **Progressive download**

## Content Categories

### Music Genres
- **Bongo Flava**
- **Afrobeats**
- **Amapiano**
- **Hip Hop**
- **Dancehall**
- **Gospel**
- **International Hits**
- **Singeli**

### Content Types
- **Singles** - Individual tracks
- **DJ Mixes** - Mixed sets and compilations
- **Albums** - Full album releases
- **Remixes** - Remixed versions
- **Live Sets** - Live DJ performances
- **Videos** - Music videos and performances

## Homepage Layout (DJ Mwanga Style)

### Hero Section
- **Large DJ Ludege Tz logo/branding**
- **Background video or animated graphics**
- **Featured track player**
- **Call-to-action buttons**

### Featured Content
- **Latest uploads carousel**
- **Trending tracks grid**
- **Popular mixes section**
- **Recent videos**

### Navigation
- **Sticky header** with logo and menu
- **Smooth scrolling** between sections
- **Mobile hamburger menu**
- **Search functionality**

## User Experience

### For All Users (Standard Registration)
1. **Register with email and password**
2. **Login with credentials** after approval
3. **Browse all content** freely
4. **Stream music** and videos
5. **Download tracks** (if enabled)
6. **Create playlists**
7. **Share content** on social media
8. **Comment and rate** content

### Admin Experience
1. **Upload content** easily
2. **Manage user accounts**
3. **View analytics** and statistics
4. **Edit content** information
5. **Feature content** on homepage
6. **Moderate comments**

## Additional Features
- **Search functionality** across all content
- **Filter by genre, date, popularity**
- **Social media integration**
- **Contact/booking forms**
- **Newsletter signup**
- **Download counters**
- **Play count tracking**
- **Related content suggestions**
- **Mobile app-like experience**

## Performance Optimization
- **Fast loading times**
- **Optimized media streaming**
- **Lazy loading** for images/videos
- **CDN integration**
- **Compressed file formats**
- **Progressive web app** features

## Deployment Notes
- Configure Supabase connection and Storage
- Set up media file handling and streaming
- Configure custom domain
- Set environment variables
- Deploy to Vercel/Netlify
- Set up admin credentials
- Configure file upload limits

**Create a professional, modern music platform that matches DJ Mwanga's aesthetic - dark theme, neon accents, smooth animations, and excellent user experience. No VIP restrictions - all content accessible to approved users.**