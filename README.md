import 'package:flutter/material.dart';

void main() { runApp(const TaraMaInteriorApp()); }

class TaraMaInteriorApp extends StatelessWidget { const TaraMaInteriorApp({super.key});

@override Widget build(BuildContext context) { return MaterialApp( debugShowCheckedModeBanner: false, title: 'Tara Ma Interior', theme: ThemeData( primarySwatch: Colors.blue, ), home: const HomePage(), ); } }

class HomePage extends StatelessWidget { const HomePage({super.key});

final List<Map<String, dynamic>> categories = const [ { 'title': 'Living Room', 'images': [], }, { 'title': 'Bedroom', 'images': [], }, { 'title': 'Kitchen', 'images': [], }, { 'title': 'Wall Panels', 'images': [], }, ];

@override Widget build(BuildContext context) { return Scaffold( appBar: AppBar(title: const Text('Tara Ma Interior')), body: ListView.builder( itemCount: categories.length, itemBuilder: (context, index) { return Card( margin: const EdgeInsets.all(12), child: ListTile( title: Text(categories[index]['title']), trailing: const Icon(Icons.arrow_forward_ios), onTap: () { Navigator.push( context, MaterialPageRoute( builder: (context) => CategoryPage( title: categories[index]['title'], images: categories[index]['images'], ), ), ); }, ), ); }, ), ); } }

class CategoryPage extends StatelessWidget { final String title; final List images;

const CategoryPage({super.key, required this.title, required this.images});

@override Widget build(BuildContext context) { return Scaffold( appBar: AppBar(title: Text(title)), floatingActionButton: FloatingActionButton( onPressed: () { // You can add image upload logic later }, child: const Icon(Icons.add), ), body: images.isEmpty ? const Center(child: Text('No images added yet.')) : GridView.builder( padding: const EdgeInsets.all(12), gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount( crossAxisCount: 2, crossAxisSpacing: 10, mainAxisSpacing: 10, ), itemCount: images.length, itemBuilder: (context, index) { return Image.file(images[index], fit: BoxFit.cover); }, ), ); } }

GitHub Actions workflow (file to add)

Create a file at .github/workflows/build-apk.yml with the following YAML content (copy from the canvas editor where it's added):

name: Build Flutter APK

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Get packages
        run: flutter pub get

      - name: Build APK (release)
        run: flutter build apk --release

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: app-release-apk
          path: build/app/outputs/flutter-apk/*.apk


---

মোবাইল-ফ্রেন্ডলি স্টেপস (সংক্ষিপ্ত)

1. GitHub-এ tara-ma-interior নামে public রিপো তৈরি করুন।


2. Canvas-এ থাকা main.dart ও প্রোজেক্ট ফাইলগুলো কপি করে রিপো-র রুটে আপলোড করুন।


3. রিপোতে .github/workflows/build-apk.yml ফাইল তৈরি করে উপরের YAML কপি-পেস্ট করুন।


4. Commit করলে GitHub Actions স্বয়ংক্রিয়ভাবে চলবে; যদি না চলে, GitHub → Actions → "Run workflow" করে ম্যানুয়ালি চালান।


5. বিল্ড সফল হলে Actions → আপনার কাজের এন্ট্রিতে গিয়ে Artifacts থেকে app-release-apk ডাউনলোড করুন।


6. ফোনে Settings → Install unknown apps থেকে অনুমতি দিন, APK ইনস্টল করুন।




---

আমি পরবর্তীভাবে করতে পারি (আপনি যা চান সিলেক্ট করুন)

A: আমি GitHub-এ কপি-পেস্ট করার জন্য পুরো ফাইল-স্ট্রাকচার (কতগুলো ফাইল, কোন ফাইল কোথায়) লিখে দেব — আপনি মোবাইলেই কপি-পেস্ট করবেন।

B: আমি Codemagic কনফিগ (codemagic.yaml) করে দেব যদি আপনি সেটি পছন্দ করেন।

C: আমি APK তৈরির সম্পূর্ণ ভিডিও/স্টেপ বাই স্টেপ স্ক্রিপ্ট লিখে দিই যাতে আপনি একে-এক ভেবে করলে পারেন।


আপনি যেটা চান বলবেন — আমি সেই অনুযায়ী পরবর্তী ফাইল/নির্দেশনা ক্যানভাসে যোগ করে দিব।
