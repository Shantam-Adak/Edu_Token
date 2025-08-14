# 🎓 EduCoin - Fungible Token Project

A complete fungible token implementation on the Internet Computer (ICP) with a beautiful, user-friendly interface. This project demonstrates all the core features of a cryptocurrency token including balance tracking, transfers, minting, and user management.

## ✨ Features

### ✅ Core Token Functionality
- **Token Metadata**: Name (EduCoin), Symbol (EDU), Decimals (8), Total Supply tracking
- **Balance Management**: Track balances for all users with unique IDs
- **User Authentication**: Connect with Internet Identity or Plug wallet
- **Creator Privileges**: Special minting capabilities for the token creator

### 🎯 User Interface Features
- **Wallet Connection**: Easy connection with ICP wallets
- **Balance Display**: Show current user's balance when logged in
- **Total Supply Display**: Real-time total supply information
- **User Explorer**: View all users and their balances
- **Transfer System**: Send tokens to other users
- **Minting Interface**: Creator-only token minting
- **User ID Management**: Set custom user IDs for better identification

### 🔧 Technical Features
- **Rust Backend**: Secure canister implementation on ICP
- **React Frontend**: Modern, responsive UI with SCSS styling
- **Event Tracking**: Record all transfers and minting events
- **Error Handling**: Comprehensive error messages and validation
- **Responsive Design**: Works on desktop and mobile devices

## 🚀 Quick Start

### Prerequisites
- [DFX](https://internetcomputer.org/docs/current/developer-docs/setup/install/) installed
- [Node.js](https://nodejs.org/) (v16 or higher)
- Internet Identity or Plug wallet

### Installation & Setup

1. **Clone and navigate to the project**
   ```bash
   cd Sadak_token
   ```

2. **Install dependencies**
   ```bash
   npm install
   cd src/Sadak_token_frontend
   npm install
   ```

3. **Start the local replica**
   ```bash
   dfx start --background
   ```

4. **Deploy the canisters**
   ```bash
   dfx deploy
   ```

5. **Start the frontend development server**
   ```bash
   cd src/Sadak_token_frontend
   npm start
   ```

6. **Open your browser**
   Navigate to `http://localhost:3000`

## 📖 How to Use

### 1. Connect Your Wallet
- Click "Connect Wallet" to connect your Internet Identity or Plug wallet
- The system will automatically detect if you're the token creator

### 2. Set Your User ID
- Enter a custom user ID (e.g., "Alice", "Bob", "Student1")
- This makes it easier to identify users in the explorer

### 3. Check Balances
- View your own balance in the "Your Account" section
- Check other users' balances by entering their Principal ID

### 4. Transfer Tokens
- Enter the recipient's Principal ID
- Specify the amount to transfer
- Click "Send Tokens"
- Receive confirmation: ✅ "Transfer successful!" or ❌ "Not enough tokens!"

### 5. Mint Tokens (Creator Only)
- Only the token creator can mint new tokens
- Enter recipient's Principal ID and amount
- Click "Mint Tokens"
- Receive confirmation: ✅ "Minted X tokens to User Y"

### 6. Explore Users
- View the "User Explorer" section to see all users and their balances
- Creator accounts are marked with a 👑 badge

## 🏗️ Project Structure

```
Sadak_token/
├── src/
│   ├── Sadak_token_backend/          # Rust canister
│   │   ├── src/lib.rs               # Main token logic
│   │   ├── Sadak_token_backend.did  # Candid interface
│   │   └── Cargo.toml               # Rust dependencies
│   └── Sadak_token_frontend/        # React frontend
│       ├── src/
│       │   ├── App.jsx              # Main React component
│       │   ├── App.scss             # Styling
│       │   └── main.jsx             # App entry point
│       ├── package.json             # Frontend dependencies
│       └── vite.config.js           # Build configuration
├── dfx.json                         # DFX configuration
├── package.json                     # Root dependencies
└── README.md                        # This file
```

## 🔧 Backend Functions

### Query Functions (Read-only)
- `name()` - Get token name
- `symbol()` - Get token symbol
- `decimals()` - Get token decimals
- `total_supply()` - Get total token supply
- `creator()` - Get creator's principal
- `balance_of(principal)` - Get user's balance
- `get_user_id(principal)` - Get user's ID
- `get_all_balances()` - Get all user balances
- `get_metadata()` - Get complete token metadata

### Update Functions (State-changing)
- `set_user_id(user_id)` - Set custom user ID
- `transfer(to, amount)` - Transfer tokens
- `mint(to, amount)` - Mint new tokens (creator only)
- `burn(amount)` - Burn tokens from own balance

## 🎨 UI Components

### Main Sections
1. **Header**: Token name, symbol, and total supply
2. **Wallet Connection**: Connect ICP wallet
3. **User Account**: Display current user info and balance
4. **Core Features**: Balance checking, transfers, minting
5. **User Explorer**: Grid view of all users and balances

### Design Features
- **Responsive Layout**: Works on all screen sizes
- **Modern Styling**: Clean, professional appearance
- **Interactive Elements**: Hover effects and animations
- **Status Messages**: Clear success/error feedback
- **Creator Badges**: Special styling for creator accounts

## 🔒 Security Features

- **Creator-only Minting**: Only the original deployer can mint tokens
- **Balance Validation**: Prevents transfers exceeding available balance
- **Principal Validation**: Ensures valid ICP principal IDs
- **Event Logging**: All transactions are recorded for transparency

## 🚀 Deployment

### Local Development
```bash
dfx start --background
dfx deploy
npm start
```

### Mainnet Deployment
```bash
dfx deploy --network ic
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is open source and available under the MIT License.

## 🆘 Support

If you encounter any issues:
1. Check the console for error messages
2. Ensure your wallet is properly connected
3. Verify you have sufficient balance for transfers
4. Make sure you're the creator for minting operations

## 🎯 Learning Objectives

This project demonstrates:
- ✅ Token data setup and management
- ✅ Initial token distribution
- ✅ Core token features (balance, transfer, mint)
- ✅ User authentication and management
- ✅ Modern web3 UI development
- ✅ Internet Computer canister development
- ✅ Rust and React integration

Perfect for learning blockchain development, smart contracts, and modern web3 applications!
