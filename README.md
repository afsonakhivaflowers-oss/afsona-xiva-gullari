# afsona-xiva-gullari# Afsona loyihani zipdan chiqarish
unzip afsona-app-ready.zip
cd afsona-app

# Git sozlash
git init
git config --global user.name "Bekzod Allayarov"
git config --global user.email "afsonakhivaflowers@gmail.com"

# Fayllarni GitHub’ga tayyorlash
git add .
git commit -m "Initial commit - Afsona Xiva Gullari App"

# Endi siz GitHub’dagi yangi repo havolasini kiriting:
git remote add origin https://github.com/<sizning-username>/afsona-xiva-gullari.git

# Push qilish (fayllarni joylashtirish)
git branch -M main
git push -u origin main
