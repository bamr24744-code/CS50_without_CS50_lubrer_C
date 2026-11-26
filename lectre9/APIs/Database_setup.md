
🎬 المشروع الثالث: APIs (البحث الأساسي)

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



    

📁 هيكل مجلدات مشروع APIs

shows_json/
├── shows.db                 (نفس قاعدة البيانات من مشروع Shows السابق)
├── app.py                   (يستخدم jsonify بدلاً من render_template)
├── Database_setup.md
└── templates/
    └── index.html           (يحتوي على كود JavaScript fetch + JSON)

