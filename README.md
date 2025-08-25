# GitHub Users App

A professional React application that displays GitHub users in beautiful, responsive cards with search and filtering capabilities.

## Features

- **25 GitHub Users Display**: Shows 25 GitHub users in beautiful Material-UI cards
- **Real-time Search**: Filter users by name or company (alphabetic characters only)
- **Responsive Design**: Mobile-first responsive design that works on all devices
- **Professional UI**: Clean, modern interface with green theme matching your brand
- **GitHub Integration**: Direct links to GitHub profiles and real-time data
- **Smart Formatting**: Followers/following counts displayed as K for numbers ≥1000
- **Loading States**: Smooth loading animations and error handling

## Tech Stack

- **React 19** with TypeScript
- **Material-UI (MUI)** for beautiful, responsive components
- **Custom Hooks** for clean, reusable logic
- **Axios** for HTTP requests
- **GitHub API** integration with authentication

## Prerequisites

- Node.js (version 16 or higher)
- npm or yarn package manager
- GitHub Personal Access Token

## Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd github-users-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:
   ```env
   REACT_APP_GITHUB_TOKEN=your_github_token_here
   REACT_APP_GITHUB_API_URL=https://api.github.com
   ```

4. **Get GitHub Token**
   - Go to GitHub Settings → Developer settings → Personal access tokens
   - Generate a new token with `public_repo` and `read:user` permissions
   - Copy the token and paste it in your `.env` file

## Running the Application

### Development Mode
```bash
npm start
```
The app will open at [http://localhost:3000](http://localhost:3000)

### Production Build
```bash
npm run build
```

### Testing
```bash
npm test
```

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Header.tsx      # App header with logo
│   ├── SearchBar.tsx   # Search input component
│   ├── UserCard.tsx    # Individual user card
│   └── UsersGrid.tsx   # Grid layout for users
├── hooks/              # Custom React hooks
│   └── useGitHubUsers.ts # GitHub users data management
├── services/           # API services
│   └── githubApi.ts   # GitHub API integration
├── types/              # TypeScript type definitions
│   └── index.ts       # Interface definitions
├── utils/              # Utility functions
│   └── formatters.ts  # Number and date formatting
├── App.tsx            # Main application component
└── index.tsx          # Application entry point
```

## Key Components

### UserCard
- Displays user avatar, name, company, location
- Shows followers/following counts with K formatting
- Click to open GitHub profile
- Hover effects and smooth animations

### SearchBar
- Real-time filtering as you type
- Only accepts alphabetic characters
- Clear button for easy reset
- Responsive design

### Header
- Green-themed logo and branding
- User count display
- Refresh functionality
- Professional gradient background

## API Integration

The app integrates with GitHub's REST API v3:
- **Endpoint**: `https://api.github.com/users`
- **Authentication**: Personal Access Token
- **Rate Limiting**: Respects GitHub's API limits
- **Error Handling**: Graceful fallbacks for API failures

## Responsive Design

- **Mobile First**: Optimized for mobile devices
- **Breakpoints**: xs, sm, md, lg, xl
- **Grid System**: Adaptive card layouts
- **Touch Friendly**: Optimized for touch interactions

## Customization

### Theme Colors
The app uses a green color scheme that can be easily modified in `src/App.tsx`:

```typescript
const theme = createTheme({
  palette: {
    primary: {
      main: '#4CAF50',    // Main green
      light: '#66BB6A',   // Light green
      dark: '#388E3C',    // Dark green
    }
  }
});
```

### Card Layout
Modify the grid system in `UsersGrid.tsx` to change card layouts:

```typescript
<Grid item xs={12} sm={6} md={4} lg={3} xl={2.4}>
  // Card content
</Grid>
```

## Performance Features

- **Lazy Loading**: Components load only when needed
- **Memoization**: Optimized re-renders with React.memo
- **Debounced Search**: Efficient filtering without excessive API calls
- **Skeleton Loading**: Smooth loading states for better UX

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Troubleshooting

### Common Issues

1. **API Rate Limiting**
   - Check your GitHub token permissions
   - Ensure token is valid and not expired

2. **Build Errors**
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Check Node.js version compatibility

3. **Environment Variables**
   - Ensure `.env` file is in root directory
   - Restart development server after changes

### Error Messages

- **"Failed to fetch GitHub users"**: Check internet connection and API token
- **"No users found"**: Search query doesn't match any users
- **"Error Loading Users"**: API authentication or network issue

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For support or questions:
- Create an issue in the repository
- Check the troubleshooting section
- Review GitHub API documentation

---

**Built with ❤️ using React, TypeScript, and Material-UI**
# github-user-app
