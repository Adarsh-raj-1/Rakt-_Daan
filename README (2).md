# 🩸 RaktDaan (रक्तDaan)

> **Every life matters.** A web application that connects blood donors with hospitals.

**Node.js** · **Express** · **MongoDB (Mongoose)** · **EJS**

RaktDaan (*रक्तदान*, "blood donation") has separate accounts for **donors** and **hospitals**. Donors can offer to donate or ask for blood. Hospitals maintain their blood stock records and respond to those requests.

## ✨ Features

### For donors
- Register and log in
- View hospitals in your state and send a donation offer
- View hospitals with their stock for all eight blood groups, and send a blood request
- Track donation and request history with status
- View your profile
- Send a message through the contact form

### For hospitals
- Register with hospital details and opening blood stock
- Log in to a hospital dashboard
- View and update stock for A+, A−, B+, B−, O+, O−, AB+ and AB−
- Mark donation offers as **Donated**
- **Accept** or **decline** blood requests
- View donation and request history

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Server | Express |
| Database | MongoDB with Mongoose |
| Views | EJS, HTML, CSS, JavaScript |
| Authentication | JSON Web Tokens in cookies |
| Password hashing | bcrypt, bcryptjs |
| Configuration | dotenv |

## 🔄 How It Works

```text
Donor ── donation offer ──► Pending ──► Hospital marks it "Donated"

Donor ── blood request ───► Pending ──► Hospital marks it "Request Accepted"
                                        or "Request Declined"
```

Stock counts are updated by the hospital by hand. Changing a request's status does not change them.

## 📁 Project Structure

```text
RaktDaan/
├── src/
│   ├── app.js              # Express server and routes
│   ├── db/conn.js          # MongoDB connection
│   ├── middleware/
│   │   ├── auth.js         # Donor authentication
│   │   └── authh.js        # Hospital authentication
│   └── models/             # Mongoose schemas
├── templates/
│   └── views/              # EJS pages, CSS, scripts and images
├── package.json
└── package-lock.json
```

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) and npm
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Adarsh-raj-1/RaktDaan.git
   cd RaktDaan
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure the database.** In `src/db/conn.js`, set `dbUrl` to your own MongoDB connection string. Do not commit real credentials.

4. **Create a `.env` file** in the project root:
   ```env
   SECRET_KEY=replace_with_a_long_random_string
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```

6. Open **http://localhost** in your browser.

> The app listens on port **80**, set in `src/app.js`. If your system blocks that port or it is already in use, change it (for example, to `3000`) and open `http://localhost:3000`.

## 🧭 Main Routes

| Method | Route | Access | Purpose |
|---|---|---|---|
| GET | `/` | Public | Landing page |
| GET | `/signup`, `/loginop` | Public | Choose donor or hospital |
| GET, POST | `/signupd`, `/logind` | Public | Donor registration and login |
| GET, POST | `/signuph`, `/loginh` | Public | Hospital registration and login |
| GET | `/donate` | Donor | Hospitals in the donor's state |
| GET | `/availabled` | Donor | Hospital blood stock |
| GET | `/home2` | Donor | Dashboard; creates offers and requests |
| GET | `/home3` | Donor | History |
| GET | `/profile` | Donor | Donor profile |
| GET | `/hospital_home` | Hospital | Dashboard |
| GET | `/record` | Hospital | View blood stock |
| GET, POST | `/update` | Hospital | Update blood stock |
| GET | `/requests` | Hospital | Pending offers and requests |
| GET | `/statuss` | Hospital | Change an offer or request status |
| GET | `/hospital_history` | Hospital | History |

## 🗺️ Roadmap
- [ ] Read the database URL and port from environment variables
- [ ] Strengthen authentication, authorization and input validation
- [ ] Filter hospitals by the required blood group and location
- [ ] Update stock automatically after a donation or accepted request
- [ ] Split routes into separate modules
- [ ] Add automated tests

## 🤝 Contributing
1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request

## 👤 Author
**Adarsh Pratap Singh**
[GitHub](https://github.com/Adarsh-raj-1) · [LinkedIn](https://linkedin.com/in/adarsh-pratap-singh-b53b7a291)

---
⭐ If you find this project useful, consider giving it a star.
