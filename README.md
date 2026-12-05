# Bingwa-sokoni
Bingwa sokoni M-PESA STK PUSH

const express = require("express");
const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.send("BINGWA SOKONI payment server is running!");
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
