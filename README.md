# FarmDirect | Wholesale & Live Auctions 🌾

FarmDirect is a full-stack agri-tech platform designed to connect farmers directly with retail chains, wholesale buyers, and food processing businesses. By cutting out middlemen, it aims to increase farm-gate profits and guarantee source quality through transparent bidding and smart verification systems.

## Features ✨
- **Role-Based Access Control:** Separate, customized dashboards for Wholesale Buyers, Farmers, and Citizens.
- **Secure Authentication:** JWT-based user authentication with secure password hashing (`bcryptjs`).
- **Live Auctions:** Dynamic auction tickers and bidding system for wholesale agricultural produce.
- **Logistics Integration:** Built-in connection to third-party logistics (Porter) for seamless transportation of goods.
- **Responsive UI:** A beautiful, modern, and interactive frontend built with pure HTML, CSS, and Vanilla JavaScript.

## Tech Stack 🛠️
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose)
- **Security:** JSON Web Tokens (JWT), bcryptjs

## Installation & Setup 🚀

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/farm-wholesale-auction.git
   cd farm-wholesale-auction
   ```

2. **Install Dependencies**
   Navigate to the root directory and install backend dependencies:
   ```bash
   npm install
   ```

3. **Environment Variables**
   Create a `.env` file in the root directory and add your secret keys:
   ```env
   PORT=3000
   MONGODB_URI=mongodb://127.0.0.1:27017/farm-wholesale
   JWT_SECRET=your_super_secret_key
   ```

4. **Run the Application**
   Start the development server:
   ```bash
   npm run dev
   ```
   The application will run on `http://localhost:3000`.

## Future Roadmap 🗺️
- Real-time bidding via WebSockets (Socket.io)
- Payment gateway integration
- Deep logistics API integration
