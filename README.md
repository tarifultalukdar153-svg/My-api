my-awesome-api/
│── package.json
│── server.js
└── routes/
    └── quotes.js
    
# My-api
Tic-tac-toe in python. 
{
  "name": "my-awesome-api",
  "version": "1.0.0",
  "main": "server.js",
  "type": "module",
  "dependencies": {
    "express": "^4.18.2",
    "bcrypt": "^5.1.0",
    "jsonwebtoken": "^9.0.0",
    "cors": "^2.8.5"
  }
}import express from "express";
import cors from "cors";
import bcrypt from "bcrypt";
import jwt from "jsonwebtoken";

import quotesRoute from "./routes/quotes.js";

const app = express();
app.use(express.json());
app.use(cors());

const users = []; // Temporary storage. Use DB in production

// Signup route
app.post("/signup", async (req, res) => {
  const { username, password } = req.body;
  const hashed = await bcrypt.hash(password, 10);

  users.push({ username, password: hashed });
  res.json({ message: "User created successfully!" });
});

// Login route
app.post("/login", async (req, res) => {
  const { username, password } = req.body;

  const user = users.find(u => u.username === username);
  if (!user) return res.status(400).json({ error: "User not found" });

  const valid = await bcrypt.compare(password, user.password);
  if (!valid) return res.status(400).json({ error: "Incorrect password" });

  const token = jwt.sign({ username }, "secretkey");
  res.json({ token });
});

// Quotes API
app.use("/quotes", quotesRoute);

app.listen(5000, () => console.log("API running on port 5000"));import express from "express";

const router = express.Router();

const quotes = [
  "Success is no accident.",
  "Believe you can and you're halfway there.",
  "Dream big. Work hard.",
  "Keep going. Everything you need will come."
];

// GET random quote
router.get("/", (req, res) => {
  const random = quotes[Math.floor(Math.random() * quotes.length)];
  res.json({ quote: random });
});

export default router;npm install
node server.js
