# 📘 React + Vite + React Router DOM + Hooks (Mini Project Guide)

เอกสารนี้ใช้สำหรับ **ทบทวน + ฝึกปฏิบัติจริง**
นักเรียนสามารถทำตามทีละขั้นตอนได้ทันที

------------------------------------------------------------------------

# 🔰 PART 1: สร้างโปรเจค React ด้วย Vite

## 1️⃣ สร้างโปรเจค

    npm create vite@latest

ตอบคำถามตามนี้:

Project name: react-hook Select a framework: React Select a variant:
JavaScript + SWC Use Vite 8 beta (Experimental)?: No Install with npm
and start now?: Yes

เมื่อเสร็จให้หยุด server ด้วย Ctrl + C

------------------------------------------------------------------------

## 2️⃣ เข้าโฟลเดอร์โปรเจค

    cd react-hook
    code .

------------------------------------------------------------------------

# 📂 โครงสร้างไฟล์ที่สำคัญ

    react-hook
    │
    ├── src
    │   ├── main.jsx
    │   ├── App.jsx
    │
    ├── index.html
    ├── package.json
    └── vite.config.js

------------------------------------------------------------------------

# 🔰 PART 2: Mini Project -- React Router DOM

## 🎯 เป้าหมาย

สร้างเว็บ 3 หน้า: - Home - About - Contact

------------------------------------------------------------------------

## 1️⃣ ติดตั้ง react-router-dom

    npm install react-router-dom

------------------------------------------------------------------------

## 2️⃣ แก้ไข main.jsx

    import React from 'react'
    import ReactDOM from 'react-dom/client'
    import App from './App'
    import { BrowserRouter } from 'react-router-dom'

    ReactDOM.createRoot(document.getElementById('root')).render(
      <BrowserRouter>
        <App />
      </BrowserRouter>
    )

------------------------------------------------------------------------

## 3️⃣ แก้ไข App.jsx

    import { Routes, Route, Link } from 'react-router-dom'

    function App() {
      return (
        <>
          <h1>React Router Mini Project</h1>

          <nav>
            <Link to="/">Home</Link> |
            <Link to="/about"> About</Link> |
            <Link to="/contact"> Contact</Link>
          </nav>

          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/about" element={<About />} />
            <Route path="/contact" element={<Contact />} />
          </Routes>
        </>
      )
    }

    function Home() {
      return <h2>Home Page</h2>
    }

    function About() {
      return <h2>About Page</h2>
    }

    function Contact() {
      return <h2>Contact Page</h2>
    }

    export default App

------------------------------------------------------------------------

# 🔰 PART 3: Step 2 -- เรียนรู้ useState และ useEffect

## 🎯 เป้าหมาย

สร้าง Counter ที่: - กดปุ่มเพิ่มค่า - แสดงผลเมื่อค่าเปลี่ยน

------------------------------------------------------------------------

## แก้ไข App.jsx

    import { useState, useEffect } from 'react'
    import { Routes, Route, Link } from 'react-router-dom'

    function App() {
      return (
        <>
          <h1>React Router + Hooks</h1>

          <nav>
            <Link to="/">Home</Link> |
            <Link to="/counter"> Counter</Link>
          </nav>

          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/counter" element={<Counter />} />
          </Routes>
        </>
      )
    }

    function Home() {
      return <h2>Welcome Home</h2>
    }

    function Counter() {
      const [count, setCount] = useState(0)

      useEffect(() => {
        console.log("Count changed:", count)
      }, [count])

      return (
        <>
          <h2>Counter Page</h2>
          <p>Count: {count}</p>
          <button onClick={() => setCount(count + 1)}>เพิ่มค่า</button>
        </>
      )
    }

    export default App

------------------------------------------------------------------------

# 🧪 แบบฝึกหัดเพิ่มเติม

1.  เพิ่มปุ่มลดค่า
2.  เพิ่มปุ่ม reset
3.  แสดงข้อความเมื่อ count \> 10
4.  สร้างหน้าใหม่ชื่อ Profile
5.  แยกแต่ละ Page ไปไว้ใน folder pages

------------------------------------------------------------------------

# 📌 สรุปสิ่งที่นักเรียนได้เรียนรู้

✅ สร้าง React ด้วย Vite\
✅ เข้าใจโครงสร้างโปรเจค\
✅ ใช้ BrowserRouter\
✅ ใช้ Routes และ Route\
✅ ใช้ useState\
✅ ใช้ useEffect
