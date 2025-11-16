# Full-stack---demo
Full stack  - demo  for BackEnd 
การสร้าง Full-Stack CRUD (หน้าเว็บ แสดง/ เพิ่ม/ ลบ/ แก้ไข) 
ระบบ CRUD  (Backend + Database + Frontend) 
Backend + Frontend // CodeSandbox (Node.js)


Database → MongoDB Atlas


ทดสอบ API → Hoppscotch หรือ Postman


1 สถาปัตยกรรม (ภาพรวม)
Express API: /api/items (GET, POST, PUT, DELETE)


MongoDB Atlas: เก็บข้อมูล items


Frontend (HTML + vanilla JS): หน้าเว็บเรียก API เพื่อแสดง/แก้/ลบ/เพิ่ม


ทั้งหมดรันบน CodeSandbox (หรือแยกเป็น 2 sandbox ได้: หนึ่งอัน backend + หนึ่งอัน frontend)



2 เตรียม MongoDB Atlas
ไป https://www.mongodb.com/cloud/atlas → สมัคร/ล็อกอิน


Create a new project → Build a cluster → เลือก FREE (M0)


รอ cluster สร้างเสร็จ


Database Access → Add New Database User → ตั้ง username และ password (จดไว้)


Network Access → Add IP Address → ใส่ 0.0.0.0/0 (เพื่อทดสอบจากทุกโฮสต์) — ข้อสังเกต: สำหรับ production อย่าใช้ 0.0.0.0/0 แต่จำกัด IP เฉพาะ


ไปที่ Connect → เลือก Connect your application → คัดลอก connection string ตัวอย่าง:


mongodb+srv://<username>:<password>@cluster0.abcd123.mongodb.net/mydb?retryWrites=true&w=majority

แก้ <username> และ <password> ให้ตรงกับที่สร้าง


เปลี่ยน mydb เป็นชื่อฐานข้อมูลที่ต้องการ เช่น crud_demo



3  สร้าง Sandbox บน CodeSandbox (Node.js)
เข้า https://codesandbox.io/ → Login (ถ้ายังไม่มียูสเซอร์ ลงทะเบียนฟรี)


เลือก Create Sandbox → Template: Node (หรือ Search “Node” แล้วเลือก template ที่เป็น Node.js)


ระบบจะสร้างโปรเจคและแสดงไฟล์ตัวอย่าง + terminal/console ให้


หมายเหตุ: ในบาง Template ไฟล์เริ่มต้นชื่อ index.js — เราจะสร้างโครงสร้างใหม่ตามด้านล่าง


4  โครงสร้างไฟล์ที่ต้องสร้าง (ใน sandbox) โฟลเดอร์และไฟล์หลัก
/package.json
/src
  /models
    item.model.js
  /controllers
    item.controller.js
  /routes
    item.route.js
  /middlewares
    error.handler.js
  server.js
/public
  index.html
  app.js

5  แก้ package.json
ตรวจสอบให้มี dependencies เหล่านี้ (CodeSandbox จะติดตั้งให้เมื่อแก้):
{
  "name": "crud-codesandbox",
  "version": "1.0.0",
  "type": "commonjs",
  "scripts": {
    "start": "node src/server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.0.0",
    "cors": "^2.8.5",
    "dotenv": "^16.0.0"
  }
}

(ถ้าใช้ ES modules ก็เปลี่ยน "type":"module" และ import syntax ให้สอดคล้อง — ตัวอย่างด้านล่างใช้ CommonJS (require) เพื่อให้ compatible กับ sandbox template ส่วนใหญ่)

6  โค้ด Backend (คัดลอกลงบนไฟล์ตามชื่อ ตรวจสอบชื่อไฟล์)
src/server.js
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");
require("dotenv").config();

const itemRoutes = require("./routes/item.route");
const { errorHandler } = require("./middlewares/error.handler");

const app = express();
app.use(cors());
app.use(express.json());
app.use(express.static("public")); // serve frontend (index.html, app.js) from /public

// API routes
app.use("/api/items", itemRoutes);

// health check
app.get("/health", (req, res) => res.json({ status: "ok" }));

// error handler (after routes)
app.use(errorHandler);

// Connect DB & start server
const PORT = process.env.PORT || 3000;
mongoose
  .connect(process.env.MONGO_URI, { useNewUrlParser: true, useUnifiedTopology: true })
  .then(() => {
    console.log("MongoDB connected");
    app.listen(PORT, () => {
      console.log(`Server running on port ${PORT}`);
    });
  })
  .catch((err) => {
    console.error("MongoDB connection error:", err.message);
  });

src/models/item.model.js
const mongoose = require("mongoose");

const itemSchema = new mongoose.Schema({
  title: { type: String, required: true, trim: true },
  detail: { type: String, default: "" }
}, { timestamps: true });

module.exports = mongoose.model("Item", itemSchema);

src/controllers/item.controller.js
const Item = require("../models/item.model");

// GET /api/items
exports.getItems = async (req, res, next) => {
  try {
    const items = await Item.find().sort({ createdAt: -1 });
    res.json(items);
  } catch (err) {
    next(err);
  }
};

// POST /api/items
exports.createItem = async (req, res, next) => {
  try {
    const { title, detail } = req.body;
    if (!title) return res.status(400).json({ error: "title is required" });
    const created = await Item.create({ title, detail });
    res.status(201).json(created);
  } catch (err) {
    next(err);
  }
};

// PUT /api/items/:id
exports.updateItem = async (req, res, next) => {
  try {
    const updated = await Item.findByIdAndUpdate(req.params.id, req.body, { new: true, runValidators: true });
    if (!updated) return res.status(404).json({ error: "Not found" });
    res.json(updated);
  } catch (err) {
    next(err);
  }
};

// DELETE /api/items/:id
exports.deleteItem = async (req, res, next) => {
  try {
    const removed = await Item.findByIdAndDelete(req.params.id);
    if (!removed) return res.status(404).json({ error: "Not found" });
    res.json({ message: "Deleted" });
  } catch (err) {
    next(err);
  }
};

src/routes/item.route.js
const express = require("express");
const router = express.Router();
const controller = require("../controllers/item.controller");

router.get("/", controller.getItems);
router.post("/", controller.createItem);
router.put("/:id", controller.updateItem);
router.delete("/:id", controller.deleteItem);

module.exports = router;

src/middlewares/error.handler.js
exports.errorHandler = (err, req, res, next) => {
  console.error(err.stack);
  const status = err.status || 500;
  res.status(status).json({ error: err.message || "Internal Server Error" });
};



7  โค้ด Frontend (ไฟล์ใน /public)
public/index.html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <title>CRUD Demo</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 1rem; max-width: 800px; margin: auto; }
    li { margin-bottom: 0.5rem; }
    input, button { padding: 0.4rem; margin-right: 0.4rem; }
  </style>
</head>
<body>
  <h1>CRUD Demo — Items</h1>

  <div>
    <input id="title" placeholder="Title" />
    <input id="detail" placeholder="Detail" />
    <button id="addBtn">Add Item</button>
  </div>

  <hr />

  <ul id="list"></ul>

  <script src="app.js"></script>
</body>
</html>

public/app.js
const API = "/api/items"; // same origin (served by express) -> avoids CORS

async function load() {
  const res = await fetch(API);
  const items = await res.json();
  const list = document.getElementById("list");
  list.innerHTML = items.map(i => `
    <li data-id="${i._id}">
      <b>${escapeHtml(i.title)}</b> - ${escapeHtml(i.detail || '')}
      <button onclick="onEdit('${i._id}')">Edit</button>
      <button onclick="onDelete('${i._id}')">Delete</button>
    </li>
  `).join("");
}

async function onAdd() {
  const title = document.getElementById("title").value.trim();
  const detail = document.getElementById("detail").value.trim();
  if(!title) { alert("Title required"); return; }
  await fetch(API, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title, detail })
  });
  document.getElementById("title").value = "";
  document.getElementById("detail").value = "";
  load();
}

async function onDelete(id){
  if(!confirm("Delete item?")) return;
  await fetch(`${API}/${id}`, { method: "DELETE" });
  load();
}

async function onEdit(id){
  const newTitle = prompt("New title:");
  if(newTitle === null) return; // canceled
  await fetch(`${API}/${id}`, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: newTitle })
  });
  load();
}

function escapeHtml(str){
  return String(str)
    .replaceAll("&","&amp;")
    .replaceAll("<","&lt;")
    .replaceAll(">","&gt;")
    .replaceAll("\"","&quot;")
    .replaceAll("'","&#039;");
}

document.getElementById("addBtn").addEventListener("click", onAdd);
load();

เหตุผลเลือก serve frontend จาก Express
ทำให้อยู่บนต้นฉบับเดียวกัน (same origin) จึง ไม่ต้องตั้ง CORS เพิ่มเติม


ง่ายสำหรับการสาธิตและ portfolio



8 ตั้งค่า Environment Variables ใน CodeSandbox
ใน CodeSandbox แถบซ้ายมีเมนู Server Control / Environment Variables (ชื่อและตำแหน่ง UI อาจต่างกันเล็กน้อยใน UI ใหม่)


สร้างตัวแปร MONGO_URI แล้ววาง connection string จาก MongoDB Atlas (แก้ <username> <password> และ mydb)


บันทึก → รีสตาร์ท server (กด Stop → Start หรือกดปุ่ม Run)


ตัวอย่าง MONGO_URI:
mongodb+srv://myuser:mypass@cluster0.abcd123.mongodb.net/crud_demo?retryWrites=true&w=majority



9 รัน และตรวจสอบว่าเชื่อม DB สำเร็จ
เมื่อ server เชื่อม DB สำเร็จใน console ของ CodeSandbox จะเห็น:

 MongoDB connected
Server running on port 3000
หากเห็น error ที่เกี่ยวกับ MongoNetworkError หรือ Authentication failed:


ตรวจสอบว่า username/password ถูกต้องใน URI


ตรวจสอบว่าใน Atlas → Network Access ได้เพิ่ม 0.0.0.0/0 หรือ IP ของ sandbox (ถ้ามัน restrict)


ตรวจสอบชื่อฐานข้อมูล (crud_demo) ใน URI — ถ้าไม่มีสิทธิจะสร้างอัตโนมัติ แต่ชื่อต้องไม่ว่าง


10  หา URL สาธารณะของ sandbox & ทดสอบหน้าเว็บ
CodeSandbox มักจะแสดง Server URL หรือ Preview URL ในมุมขวา/บนสุด ตัวอย่างรูปแบบ:

	 https://<sandbox-id>-3000.csb.app
เปิด URL ในเบราว์เซอร์ → นศศ.ควรเห็นหน้า CRUD Demo — Items


ทดลองเพิ่มรายการผ่านหน้าเว็บ → เช็คว่ขึ้นที่หน้าจอและใน DB


11  ทดสอบ API ด้วย Hoppscotch (ตัวอย่าง Requests & Expected Responses)			
Base URL: https://<your-sandbox-url>
1) GET /api/items
Method: GET


URL: https://<sandbox-url>/api/items


Expected: 200 OK และ JSON array (เริ่มเป็น [] ถ้ายังไม่มี)


2) POST /api/items
Method: POST


URL: https://<sandbox-url>/api/items


Headers: Content-Type: application/json


Body:


{ "title": "My first item", "detail": "some details" }

Expected: 201 Created และ JSON ของ item ที่สร้างขึ้น (มี _id, createdAt)


3) PUT /api/items/:id
Method: PUT


URL: https://<sandbox-url>/api/items/<id>


Body:


{ "title": "Updated title" }

Expected: 200 OK และ JSON ของ item ที่อัปเดต


4) DELETE /api/items/:id
Method: DELETE


URL: https://<sandbox-url>/api/items/<id>


Expected: 200 OK และ { message: "Deleted" }



12 ข้อผิดพลาด และวิธีแก้ไขเบื้องต้น
MongoDB connection failed


สาเหตุ: URI ผิด, user/password ผิด, IP whitelist ไม่อนุญาต
แก้: ตรวจสอบ credential, เพิ่ม 0.0.0.0/0 ใน Network Access (ทดสอบ), ตรวจสอบว่ใส่ MONGO_URI ใน Environment Variables แล้ว


CORS error (ถ้า frontend แยก sandbox)


สาเหตุ: ถ้า frontend อยู่บน domain ต่างจาก backend ต้องเปิด CORS
แก้: ใน server.js เพิ่ม app.use(cors({ origin: "*" })) หรือระบุ origin ที่อนุญาต


404 เมื่อเรียกไฟล์หน้าเว็บ


สาเหตุ: ไม่ได้วาง public folder หรือ express.static("public") ไม่ถูกต้อง
แก้: ตรวจสอบให้แน่ใจไฟล์ index.html และ app.js อยู่ใน /public และ app.use(express.static("public")) ถูกเรียกก่อน route อื่น


500 errors จาก Mongoose validation


สาเหตุ: ส่งข้อมูลไม่ครบ เช่น title ขาด
แก้: ตรวจสอบการ validate ใน controller (เราเช็ค title ก่อน create) และดู error message ใน console


JSON parse error


สาเหตุ: ไม่ได้ app.use(express.json())
แก้: เพิ่ม app.use(express.json()) ก่อน routes




13  ข้อแนะนำสำหรับ Production / ต่อยอด (ความถูกต้องเชิงปฏิบัติ)
อย่าเปิด 0.0.0.0/0 ใน production — จำกัด IP หรือใช้ VPC/Private network


เก็บ secrets อย่างปลอดภัย — ใช้ Vault, Secrets Manager หรือ Environment variables ของแพลตฟอร์ม (ไม่เก็บใน repo)


เพิ่ม Authentication (JWT + bcrypt) สำหรับการแก้/ลบ/สร้าง ถ้าต้องการใช้งานจริง


ใช้ logging ระดับโปร: winston หรือ pino แทน console.log


ใช้ Rate limiting (เช่น express-rate-limit) ป้องกัน abuse


เพิ่ม Tests: unit tests สำหรับ controller + integration tests สำหรับ route


ใช้ HTTPS — platform ฟรีอย่าง Codesandbox/Netlify จะใช้ HTTPS ให้โดยอัตโนมัติ



14 ตรวจสอบความถูกต้องของโค้ดที่ให้ไว้
โค้ดด้านบนใช้ Mongoose v7+ และ Express 4.x — การเชื่อม mongoose.connect(uri, { useNewUrlParser: true, useUnifiedTopology: true }) ทำงานได้กับเวอร์ชันปัจจุบัน


express.static("public") ถูกใช้เพื่อให้หน้าเว็บบริการจาก root origin — ทำให้ fetch('/api/items') สามารถเรียก same-origin ได้และไม่ต้องตั้ง CORS


ทุก controller ล้อมด้วย try/catch และใช้ next(err) ให้ middleware จัดการ — เป็น pattern ที่เหมาะสม


Response code: POST -> 201, error 400/404/500 ถูกคืนตามสถานการณ์ — ตรงตาม Best Practice



15  สรุปขั้นตอน ( Checklist )
สร้าง Atlas cluster + สร้าง DB user + เปิด IP (ชั่วคราว)


เปิด CodeSandbox (Node template)


แก้ package.json แล้ววางโค้ดไฟล์ตามข้อ 6–7


ใส่ MONGO_URI ใน Environment Variables ของ sandbox


Run server → ดู console คำว่า MongoDB connected และ Server running


เปิด Public URL ของ sandbox → ควรเห็นหน้าเว็บ CRUD


ทดสอบ API ด้วย Hoppscotch ตามตัวอย่าง


แก้ไข/ปรับแต่ง (validation, auth, logging) ตามต้องการ







ตรวจสอบ ข้อผิดพลาด #2 กรณี ทดสอบไม่ผ่านหรือติดปัญหาบางอย่าง

1. Mongoose Connection 
// โค้ดจากตัวอย่าง 
mongoose.connect(process.env.MONGO_URI, { 
  useNewUrlParser: true, 
  useUnifiedTopology: true 
})

ปัญหา: ตั้งแต่ Mongoose 6+ ขึ้นไป options เหล่านี้เป็น default แล้ว และจะมี deprecation warning
วิธีแก้ไข:
mongoose.connect(process.env.MONGO_URI)


2. Security Issues ใน Frontend
a) XSS ใน Event Handler
// มีช่องโหว่
<button onclick="onEdit('${i._id}')">Edit</button>
*****หาก _id มี single quote จะทำให้ XSS ได้ (แม้ MongoDB ObjectId ปลอดภัย แต่เป็น bad practice)
แก้ไข:
// ใช้ data attribute + addEventListener
list.innerHTML = items.map(i => `
  <li>
    <b>${escapeHtml(i.title)}</b> - ${escapeHtml(i.detail || '')}
    <button class="edit-btn" data-id="${i._id}">Edit</button>
    <button class="delete-btn" data-id="${i._id}">Delete</button>
  </li>
`).join("");

// แล้วใช้ event delegation
list.addEventListener('click', (e) => {
  if (e.target.classList.contains('edit-btn')) {
    onEdit(e.target.dataset.id);
  }
  if (e.target.classList.contains('delete-btn')) {
    onDelete(e.target.dataset.id);
  }
});



3. Error Handling ใน Frontend
// โค้ดปัจจุบันไม่มี error handling
async function load() {
  const res = await fetch(API);
  const items = await res.json(); // ถ้า response ไม่ใช่ 200 จะ error
}

แก้ไข:
async function load() {
  try {
    const res = await fetch(API);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const items = await res.json();
    // ... render
  } catch (err) {
    console.error('Load error:', err);
    alert('Failed to load items');
  }
}



4. Race Condition ใน CRUD Operations
async function onAdd() {
  // ... fetch POST ...
  load(); //  ไม่รอ fetch เสร็จ
}

แก้ไข:
async function onAdd() {
  // ...
  await fetch(API, { /* ... */ });
  await load(); // รอให้เสร็จก่อน
}


5. Missing Input Validation
Frontend ตรวจแค่ title ไม่ว่าง
ควรเพิ่ม: ความยาวสูงสุด, trim whitespace, sanitize input

6. MongoDB Schema Improvements
// เพิ่ม validation
const itemSchema = new mongoose.Schema({
  title: { 
    type: String, 
    required: [true, 'Title is required'],
    trim: true,
    maxlength: [100, 'Title too long']
  },
  detail: { 
    type: String, 
    default: "",
    maxlength: [500, 'Detail too long']
  }
}, { timestamps: true });


7. Environment Variables
  dotenv(.env) 
CodeSandbox มี built-in Environment Variables
ไม่จำเป็นต้องใช้ .env package

8. Rate Limiting ใน Production
เพิ่ม section 13 ตัวอย่าง 
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});

app.use('/api/', limiter);


9. Mongoose Connection Error Handling
จัดการ connection loss:
mongoose.connection.on('disconnected', () => {
  console.error('MongoDB disconnected');
});

mongoose.connection.on('error', (err) => {
  console.error('MongoDB error:', err);
});


10. Frontend URL Handling
const API = "/api/items"; // ใช้ได้เฉพาะ same origin

ถ้าต้องการทดสอบแยก origin:
const API = process.env.API_URL || "/api/items";




