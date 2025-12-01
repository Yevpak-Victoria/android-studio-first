# First Android App (Java + ViewPager2)

Цей додаток — навчальний проєкт для ознайомлення з Android Studio, роботою зі
ViewPager2 і кількома екранами зі свайпом.

## 📱 Основний функціонал
- 3 екрани, між якими можна перегортати свайпом
- Кастомні стилі та шрифт (Montserrat)
- Підтримка сучасних Android SDK та Gradle

---

## 🔧 Стек технологій
- Java
- Android SDK (API 35)
- ViewPager2 + Adapter
- Material Design UI

---

## 🚀 Як зібрати та запустити
1. Клонувати репозиторій: git clone https://github.com/Yevpak-Victoria/android-studio-first.git
2. Відкрити проєкт у **Android Studio**
3. Дочекатися Gradle Sync
4. Запустити на емуляторі або реальному пристрої

---

## 🔄 Оновлення під сучасний Android стек
✔ Піднято версії Gradle і Android Gradle Plugin  
✔ Gradle JDK = 17  
✔ Оновлено compileSdk/targetSdk до 35  
✔ Прибрано jcenter(), використано google() та mavenCentral()  
✔ Міграція ресурсів (шрифти в res/font/)

### Конфігурація
compileSdk 35
targetSdk 35
minSdk 26

Gradle Wrapper: gradle-8.9
AGP: 8.6.0
Java (JDK): 17
