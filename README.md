📱 Splash Screen Example

هذا المشروع يوضح كيفية إنشاء شاشة Splash في Flutter مع انتقال تلقائي للشاشة الرئيسية بعد وقت محدد.

🚀 المميزات

شاشة ترحيبية (Splash) مع صورة ونصوص.

الانتقال التلقائي بعد 3 ثوانٍ باستخدام Timer.

استخدام Navigator.pushReplacement لضمان استبدال شاشة الـ splash وعدم الرجوع إليها.

🛠️ الكود الأساسي
import 'package:flutter/material.dart';

import 'package:un/homescreen.dart';

import 'dart:async';

// Splash Screen

class SplashScreen extends StatefulWidget {

  const SplashScreen({super.key});

  @override
  
  State<SplashScreen> createState() => _SplashScreenState();
  
}

class _SplashScreenState extends State<SplashScreen> {

  @override
  
  void initState() {
  
    super.initState();
    // الانتقال بعد 3 ثواني
    Timer(const Duration(seconds: 3), () {
    
      Navigator.pushReplacement(
        context,
        
        MaterialPageRoute(builder: (context) => const Homescreen()),
        
      );
      
    });
    
  }

  @override
  
  Widget build(BuildContext context) {  
    return Scaffold(  
    
      body: Stack(   
        fit: StackFit.expand,    
        children: [
          Container(color: Colors.white), // الخلفية          
          Column(         
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Image.asset(
                'assets/m2.jpg',
                width: 150,
                height: 150,
              ),
              const SizedBox(height: 20),
              const Text(
                "Welcome to SoulSummary",
                style: TextStyle(
                  fontSize: 24,
                  fontWeight: FontWeight.bold,
                  color: Colors.black87,
                ),
              ),
              const SizedBox(height: 10),
              const Text(
                "Summarize books quickly and efficiently",
                style: TextStyle(
                  fontSize: 16,
                  color: Colors.grey,
                ),
              ),
            ],
          ),
        ],
      ),
    );
    
  }
  
}

📂 هيكل المشروع
lib/

│── main.dart  
│── splash_screen.dart  
│── homescreen.dart  

assets/

│── m2.jpg  

⚙️ إعداد الصور

تأكد من إضافة الصور في ملف pubspec.yaml:

flutter:
  assets:
    - assets/m2.jpg

▶️ التشغيل
flutter run
