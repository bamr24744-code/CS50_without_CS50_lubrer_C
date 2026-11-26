1. store 
افتح Terminal في VS Code واكتب:

sqlite3 store.db

2. إنشاء جدول books وإدخال بيانات تجريبية

-- إنشاء الجدول بناءً على ما يستخدمه الكود: book["id"] و book["title"]
CREATE TABLE books (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL
);

-- إدخال بيانات تجريبية لتجربة زر "Add to Cart"
INSERT INTO books (title) VALUES 
('Harry Potter and the Sorcerer''s Stone'),
('The Great Gatsby'),
('1984 by George Orwell'),
('To Kill a Mockingbird');

-- التحقق من الإدخال
SELECT * FROM books;

-- الخروج
.quit
 
 
 
هيكل المجلدات:

store/
├── store.db               (قاعدة البيانات التي أنشأناها سابقاً)
├── app.py
├── Database_setup.md
└── templates/
    ├── layout.html        (الملف 1 أعلاه)
    ├── books.html         (الملف الذي أرفقته أنت سابقاً)
    └── cart.html          (الملف 2 أعلاه)


