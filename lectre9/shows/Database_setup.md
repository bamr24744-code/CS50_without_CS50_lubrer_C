
🎬 المشروع الثاني: Shows (البحث الأساسي)

1. إنشاء قاعدة البيانات shows.db

sqlite3 shows.db

2. إنشاء جدول shows وإدخال بيانات تجريبية

-- إنشاء الجدول بناءً على ما يستخدمه الكود: show["title"]
CREATE TABLE shows (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL
);

-- إدخال بيانات تجريبية لتجربة البحث
INSERT INTO shows (title) VALUES 
('The Office'),
('Breaking Bad'),
('Friends'),
('Stranger Things'),
('Game of Thrones');

-- التحقق من الإدخال
SELECT * FROM shows;

-- الخروج
.quit




shows/
├── shows.db                 (قاعدة البيانات التي أنشأتها مسبقاً)
├── app.py                   (الكود الذي أرفقته في رسالتك)
├── Database_setup.md              
└── templates/
    ├── layout.html          (الملف 1 أعلاه)
    ├── index.html           (الكود الذي أرفقته في رسالتك)
    └── search.html          (الملف 2 أعلاه)
    