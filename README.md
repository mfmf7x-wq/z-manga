<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>زد مانجا - Z Manga</title>
    <style>
        body { background: #121212; color: #fff; font-family: sans-serif; padding: 20px; }
        .header { text-align: center; border-bottom: 2px solid #ff3e3e; padding-bottom: 10px; }
        .manga-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 20px; margin-top: 20px; }
        .manga-card { background: #1e1e1e; padding: 15px; border-radius: 8px; border: 1px solid #333; }
        .manga-card h3 { color: #ff3e3e; margin-top: 0; }
        .btn-save { background: #ff3e3e; color: white; border: none; padding: 10px; width: 100%; border-radius: 5px; cursor: pointer; }
    </style>
</head>
<body>
    <div class="header">
        <h1>زد مانجا</h1>
        <p>المنصة الرسمية لدعم المبدعين العرب</p>
    </div>
    <div class="categories">
        <h2>الأكثر مشاهدة</h2>
        <div class="manga-grid">
            <div class="manga-card">
                <h3>اسم المانجا هنا</h3>
                <p>التصنيف: أكشن / خيال</p>
                <button class="btn-save" onclick="alert('تم الحفظ (حد أقصى 10 فصول)')">حفظ المانجا</button>
            </div>
        </div>
    </div>
</body>
</html>

