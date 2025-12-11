# Castlly - Video Sharing Platform

## Overview

Castlly is a comprehensive, enterprise-grade video sharing platform designed to provide a complete solution for video content management, distribution, and monetization. Built with modern web technologies, Castlly offers a feature-rich experience similar to major video platforms, with extensive customization options and robust administrative controls.

## Key Features

### 🎥 Video Management
- **Video Upload & Processing**: Support for multiple video formats with automatic conversion and processing
- **Video Import**: Import videos from external sources (YouTube, Vimeo, etc.)
- **Video Studio**: Built-in video editing and management tools
- **Thumbnail Management**: Custom thumbnail upload and generation
- **Video Categories**: Organize content with categories and tags
- **Privacy Controls**: Public, private, and unlisted video options
- **Video Analytics**: Comprehensive view statistics and engagement metrics

### 👥 User Management
- **User Registration & Authentication**: Secure user accounts with email verification
- **Social Login**: Integration with Google and other social platforms
- **User Profiles**: Customizable user profiles with channel pages
- **Two-Factor Authentication**: Enhanced security with 2FA support
- **Account Switching**: Multi-account management for users
- **User Verification**: Verified account badges for creators

### 💬 Social Features
- **Comments System**: Threaded comments with replies and likes
- **Like & Dislike**: Engagement system for videos and comments
- **Subscriptions**: Follow channels and receive updates
- **Playlists**: Create and manage video playlists
- **Sharing**: Share videos across social media platforms
- **Hashtags**: Tag-based content discovery
- **Activity Feed**: Track user activities and interactions

### 📱 Content Types
- **Regular Videos**: Standard video uploads and playback
- **Short Videos**: Short-form content similar to TikTok/YouTube Shorts
- **Live Streaming**: Real-time video broadcasting
- **Articles**: Blog-style article publishing
- **Posts**: Social media-style posts with media

### 💰 Monetization
- **Advertisement System**: Display ads in header, footer, and sidebar positions
- **Ad Analytics**: Track ad performance and revenue
- **Paid Videos**: Charge users for premium content access
- **Wallet System**: Internal payment wallet for transactions
- **Pro Accounts**: Premium subscription tiers with enhanced features
- **Affiliate Program**: Referral system for user acquisition
- **Transaction Management**: Complete payment history and tracking

### 🔴 Live Streaming
- **Real-time Broadcasting**: Live video streaming capabilities
- **Live Chat**: Interactive chat during live streams
- **Stream Management**: Start, stop, and manage live broadcasts

### 📊 Analytics & Insights
- **Video Analytics**: View counts, engagement metrics, and performance data
- **Ad Analytics**: Track advertisement performance and revenue
- **User Analytics**: Monitor user behavior and platform usage
- **Dashboard**: Comprehensive admin and user dashboards

### 🎨 Customization
- **Multiple Themes**: Three pre-built themes (Default, PlayTag, YouPlay)
- **Customizable Design**: Extensive theming and styling options
- **Multi-language Support**: Support for 24+ languages
- **SEO Optimization**: Built-in SEO tools and meta tag management

### 🔐 Security & Administration
- **Admin Panel**: Comprehensive administrative dashboard
- **Content Moderation**: Manage videos, users, and comments
- **Report System**: User reporting for inappropriate content
- **Age Verification**: Optional age-gate for adult content
- **Maintenance Mode**: Site maintenance with admin access
- **Secure Video Delivery**: Protected video streaming

### 📡 API & Integration
- **RESTful API**: Complete API for mobile app development
- **Developer Portal**: API documentation and key management
- **OAuth Integration**: Third-party authentication support
- **Webhook Support**: Event notifications and integrations

### 💬 Messaging
- **Private Messaging**: Direct messaging between users
- **Real-time Chat**: WebSocket-based instant messaging
- **Notification System**: Push notifications for user activities

### 🔍 Discovery & Search
- **Advanced Search**: Search videos, users, and content
- **Trending Content**: Algorithm-based trending videos
- **Popular Channels**: Discover top creators
- **Related Videos**: Content recommendations
- **Category Browsing**: Navigate by categories and tags

### 📱 Mobile Support
- **Responsive Design**: Mobile-optimized interface
- **Mobile API**: Native mobile app support
- **Progressive Web App**: PWA capabilities

## Technical Architecture

### Backend
- **PHP**: Core server-side logic
- **MySQL**: Database management
- **Node.js**: Real-time features (WebSocket server)
- **Socket.io**: Real-time communication
- **FFmpeg**: Video processing and conversion

### Frontend
- **HTML5/CSS3**: Modern web standards
- **JavaScript**: Interactive user interface
- **SASS/SCSS**: Advanced styling with preprocessors
- **jQuery**: DOM manipulation and AJAX
- **Bootstrap**: Responsive framework components

### Infrastructure
- **Web Server**: Apache/Nginx compatible
- **Database**: MySQL 5.7+
- **PHP Version**: PHP 7.4+
- **Node.js**: For real-time features

## Installation Requirements

### Server Requirements
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- Node.js 14+ (for real-time features)
- FFmpeg (for video processing)
- mod_rewrite enabled
- PHP extensions: mysqli, gd, curl, mbstring, openssl, zip

### Recommended Configuration
- Minimum 2GB RAM
- SSD storage for better performance
- CDN support for video delivery
- SSL certificate for HTTPS

## Project Structure

```
castlly/
├── admin-panel/          # Administrative dashboard
├── ajax/                 # AJAX endpoints
├── api.php              # Main API entry point
├── app_api/             # Mobile app API
├── assets/              # Core libraries and functions
├── nodejs/              # Node.js server for real-time features
├── sources/             # Page content and logic
├── themes/              # Frontend themes
├── upload/              # User uploads directory
└── install/             # Installation wizard
```

## Key Directories

- **`sources/`**: Contains all page content and business logic
- **`themes/`**: Frontend theme files (HTML, CSS, JS)
- **`ajax/`**: AJAX endpoints for dynamic functionality
- **`admin-panel/`**: Administrative interface
- **`assets/libs/`**: Third-party libraries and dependencies
- **`nodejs/`**: Real-time server implementation

## Features for Content Creators

- Upload and manage video content
- Customize channel appearance
- Track video performance and analytics
- Monetize content through ads and paid videos
- Engage with audience through comments and messages
- Create playlists and organize content
- Schedule and manage live streams
- Import videos from external platforms

## Features for Viewers

- Browse and discover content
- Subscribe to favorite channels
- Create playlists and save videos
- Comment and interact with creators
- Watch live streams
- Access short-form content
- Read articles and posts
- Private messaging with other users

## Features for Administrators

- Complete site configuration
- User and content moderation
- Advertisement management
- Analytics and reporting
- Theme customization
- Language management
- Payment gateway configuration
- System maintenance tools

## Security Features

- SQL injection protection
- XSS (Cross-Site Scripting) prevention
- CSRF token implementation
- Secure password hashing
- Two-factor authentication
- Secure video delivery
- API key authentication
- Rate limiting capabilities

## Performance Optimizations

- Database query optimization
- Caching mechanisms
- Lazy loading for content
- CDN support for media delivery
- Image optimization
- Video transcoding and compression
- Efficient file storage structure

## Support & Documentation

For detailed documentation, configuration guides, and support:
- Review the installation wizard in the `install/` directory
- Check configuration files for customization options
- Refer to API documentation in `app_api/` directory
- Admin panel includes built-in help and tooltips



## Version Information

- Platform: Castlly Video Sharing Platform
- Architecture: PHP/MySQL with Node.js real-time server
- Database: MySQL 5.7+
- PHP: 7.4+

---

**Note**: This platform requires proper server configuration and setup. Ensure all requirements are met before installation. For production deployment, consult with your system administrator or hosting provider.

