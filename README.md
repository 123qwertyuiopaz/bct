# 🚀 DecentralFund - Decentralized Crowdfunding Platform

A production-ready Web3 crowdfunding platform built with React, Vite, Tailwind CSS, and blockchain integration using Ethers.js.

## ✨ Features

### 🔐 Authentication System
- **3-Role Based System:**
  - **Customer/Contributor**: Browse and fund campaigns
  - **Organizer/Creator**: Create and manage campaigns
  - **Admin**: Manage platform, users, and campaigns
- **Dual Login Methods:**
  - Email + Password authentication
  - MetaMask wallet integration
- **Secure Token-Based Auth**: JWT tokens with localStorage persistence
- **Role-Based Route Protection**: Automatic route redirection based on user role

### 💼 Dashboard Features

#### Customer Dashboard
- Browse and search campaigns with filters
- View campaign details and progress
- Contribute funds directly through wallet
- Track contributions and wallet balance
- Real-time progress tracking

#### Organizer Dashboard
- Create new campaigns with detailed information
- Monitor funding progress in real-time
- View analytics and backer information
- Withdraw funds when campaign goals are met
- Manage multiple campaigns

#### Admin Dashboard
- Overview of platform metrics
- User management and status tracking
- Campaign moderation and flagging system
- Flag suspicious campaigns with reasons
- Remove fraudulent campaigns
- System activity logs and analytics

### 🎨 UI/UX Excellence
- **Dark Theme**: Professional Web3-style dark interface
- **Glassmorphism**: Modern blur and transparency effects
- **Gradient Accents**: Purple and blue gradient colors throughout
- **Responsive Design**: Mobile-first approach (sm, md, lg breakpoints)
- **Smooth Animations**: Framer Motion transitions and effects
- **Toast Notifications**: Real-time feedback for user actions
- **Loading States**: Skeleton loaders for data loading

### ⛓️ Blockchain Integration
- **MetaMask Connection**: Direct wallet connection and management
- **Smart Contract Interaction**: Create campaigns, fund, withdraw, refund
- **Wallet Address Display**: Formatted address display in navbar
- **Transaction Signing**: Sign messages for authentication
- **Balance Tracking**: Real-time wallet balance display

## 🛠️ Tech Stack

### Frontend
- **React 18**: UI library
- **Vite**: Ultra-fast build tool
- **React Router DOM**: Client-side routing
- **Tailwind CSS**: Utility-first CSS framework
- **Framer Motion**: Advanced animations and transitions
- **Ethers.js 6**: Blockchain interaction
- **Axios**: HTTP client for API calls

### State Management
- **React Context API**: Authentication, blockchain, and UI state
- **LocalStorage**: Persistent session management

### Styling
- **Tailwind CSS**: Custom dark theme, glassmorphism, gradients
- **CSS Animations**: Custom keyframe animations for glow effects

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Navbar.jsx      # Navigation bar with auth menu
│   ├── Sidebar.jsx     # Dashboard navigation
│   ├── CampaignCard.jsx # Campaign display card
│   ├── ProgressBar.jsx # Animated progress bar
│   ├── Modal.jsx       # Reusable modal dialog
│   ├── Loader.jsx      # Loading spinner
│   ├── Skeleton.jsx    # Skeleton loading states
│   ├── ToastContainer.jsx # Toast notifications
│   ├── ProtectedRoute.jsx # Route protection component
│   └── index.js        # Export all components
├── pages/              # Page components
│   ├── Landing.jsx     # Home page
│   ├── Login.jsx       # 3-role login page
│   ├── CustomerDashboard.jsx # Customer dashboard
│   ├── OrganizerDashboard.jsx # Organizer dashboard
│   ├── AdminDashboard.jsx # Admin dashboard
│   └── index.js        # Export all pages
├── context/            # React Context providers
│   ├── AuthContext.jsx # Authentication state
│   ├── BlockchainContext.jsx # Blockchain/wallet state
│   └── UIContext.jsx   # UI state (modals, toasts)
├── services/           # API and blockchain services
│   ├── apiService.js   # Axios instance and API calls
│   └── blockchainService.js # Smart contract interactions
├── utils/              # Utility functions
│   └── helpers.js      # Formatting, validation, helpers
├── App.jsx            # Main app with router
├── main.jsx           # Entry point
└── index.css          # Global styles & tailwind

```

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ and npm/yarn
- MetaMask browser extension (for Web3 features)

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd decentralfund
```

2. **Install dependencies**
```bash
npm install
```

3. **Setup environment variables**
```bash
cp .env.example .env.local
```

Edit `.env.local` and update the API URL:
```
VITE_API_URL=http://localhost:5000/api
```

4. **Start development server**
```bash
npm run dev
```

The application will open at `http://localhost:3000`

## 🔑 Test Credentials

### Email/Password Login
- **Customer**: customer@test.com / password123
- **Organizer**: organizer@test.com / password123
- **Admin**: admin@test.com / password123

### Wallet Testing
- Install [MetaMask](https://metamask.io/)
- Connect to a test network (Sepolia, Mumbai, etc.)
- Use the "Connect MetaMask" button for Web3 login

## 📦 Build & Deployment

### Build for production
```bash
npm run build
```

This creates an optimized production build in the `dist/` folder.

### Preview production build
```bash
npm run preview
```

### Deploy to Vercel (Recommended)
```bash
vercel deploy
```

Or connect your GitHub repository to Vercel dashboard for auto-deployment.

## 🔒 Security Features

- **Role-Based Access Control (RBAC)**: Different dashboards for different roles
- **JWT Token Management**: Secure token storage and validation
- **Wallet Verification**: MetaMask signature verification
- **Protected Routes**: Automatic redirection for unauthorized access
- **CORS Middleware**: Server-side API security
- **Input Validation**: Email, password, and transaction validation
- **Error Handling**: Secure error messages without data leakage

## 🎯 Component Usage Examples

### Using the Toast Notification
```jsx
const { addToast } = useUI();

// Success notification
addToast('Campaign created!', 'success');

// Error notification  
addToast('Something went wrong', 'error');

// Custom duration (in ms)
addToast('Info message', 'info', 5000);
```

### Using Modal
```jsx
const { openModal, closeModal, modals } = useUI();

<button onClick={() => openModal('contribute')}>
  Contribute
</button>

<Modal
  isOpen={modals.contribute?.isOpen}
  onClose={() => closeModal('contribute')}
  title="Contribute"
>
  {/* Modal content */}
</Modal>
```

### Using Blockchain
```jsx
const { connectWallet, walletAddress, signer } = useBlockchain();

// Connect wallet
await connectWallet();

// Check connection
if (walletAddress) {
  // User is connected
}

// Interact with smart contracts
const tx = await blockchainService.fundCampaign(campaignId, amount);
```

## 🔄 API Integration

The app expects a backend API with the following endpoints:

```
GET  /api/campaigns              List all campaigns
GET  /api/campaigns/:id          Get campaign details
POST /api/campaigns              Create campaign
PUT  /api/campaigns/:id          Update campaign
POST /api/campaigns/:id/contribute Contribute to campaign
POST /api/auth/login             Email login
POST /api/auth/wallet-login      Wallet login
GET  /api/users/profile          Get user profile
```

See `src/services/apiService.js` for complete endpoint definitions.

## 🎨 Customization

### Colors & Theme
Edit `tailwind.config.js` for color customization:
```js
colors: {
  purple: '#a855f7',
  blue: '#3b82f6',
  // ... add more colors
}
```

### Global Styles
Edit `src/index.css` to customize:
- Glassmorphism effects
- Gradient backgrounds
- Button styles
- Animations

### Brand Assets
Replace the logo (`D` icon) in `Navbar.jsx` and `Landing.jsx` with your brand logo.

## 📚 Documentation

### Context API Usage
- **AuthContext**: Manages user authentication and role
- **BlockchainContext**: Manages wallet connection and blockchain state
- **UIContext**: Manages modals and toast notifications

### Key Hooks
```jsx
const { user, role, login, logout } = useAuth();
const { walletAddress, connectWallet, signer } = useBlockchain();
const { addToast, openModal, closeModal } = useUI();
```

## 🐛 Troubleshooting

### MetaMask not connecting
1. Ensure MetaMask extension is installed
2. Refresh the page
3. Check network selection in MetaMask
4. Clear browser cache

### Styling issues
1. Ensure Tailwind CSS is properly configured
2. Clear `node_modules` and reinstall: `npm install`
3. Rebuild: `npm run dev`

### API errors
1. Verify backend server is running
2. Check `VITE_API_URL` in `.env.local`
3. Ensure CORS is properly configured on backend

## 📈 Performance Optimizations

- **Code Splitting**: Routes are automatically code-split with React.lazy
- **Image Optimization**: Use Next.js Image or similar in production
- **Bundle Analysis**: `npm run build` shows bundle size
- **Lazy Loading**: Components load on demand

## 🤝 Contributing

1. Create a feature branch: `git checkout -b feature/amazing-feature`
2. Commit changes: `git commit -m 'Add amazing feature'`
3. Push to branch: `git push origin feature/amazing-feature`
4. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 🙏 Support

For support, email support@decentralfund.io or open an issue on GitHub.

## 🎓 Learning Resources

- [Vite Documentation](https://vitejs.dev)
- [React Documentation](https://react.dev)
- [Tailwind CSS Docs](https://tailwindcss.com)
- [Ethers.js Docs](https://docs.ethers.org)
- [Framer Motion Docs](https://www.framer.com/motion)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts)

---

**Ready to revolutionize crowdfunding with blockchain!** 🚀
