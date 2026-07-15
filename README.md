# Tugas 13: Android UI Design

## Identitas
- **Nama**: muhammad shahan syah naufal abdullah
- **NIM**: 452024611028

## Implementasi Material Design
Aplikasi ini telah dioptimalkan dengan standar Material Design 3, mencakup:
1.  **Styling & Themes**: Menggunakan palet warna Material 3 yang dikonfigurasi di `Color.kt` dan `Theme.kt`, serta mendukung Dark Theme.
2.  **Typography**: Menerapkan sistem Type Scale yang kohesif dengan satuan `sp` untuk aksesibilitas.
3.  **Material Components**: Mengintegrasikan komponen interaktif seperti `Scaffold`, `TopAppBar`, `FloatingActionButton`, `ElevatedCard`, `OutlinedTextField`, dan `Button`.
4.  **Localization**: Mendukung Bahasa Indonesia (`values-b+id`) dan mendukung tata letak Right-to-Left (RTL) secara otomatis melalui Jetpack Compose.

## Bukti Visual
(Silakan tambahkan screenshot/GIF di sini setelah menjalankan aplikasi)
- Light Mode vs Dark Mode.
- <img alt="img.png" src="/home/yi-sun-sin/AppUIDesign/11.png"/>
<img alt="img.png" src="/home/yi-sun-sin/AppUIDesign/12.png"/>
- Tampilan Bahasa Indonesia.
- Komponen Material Design.
<img alt="img.png" src="/home/yi-sun-sin/AppUIDesign/11.png"/>

## Penjelasan Prioritas Styling
Urutan tingkat prioritas (precedence) eksekusi desain pada Android adalah: **View Attributes > Style > Theme**. Atribut yang didefinisikan langsung pada komponen (View Attributes) akan selalu menimpa pengaturan yang datang dari Style atau Theme. Jika tidak ada atribut yang didefinisikan langsung, maka sistem akan mencari pengaturan di Style yang diterapkan pada komponen tersebut. Jika Style juga tidak mendefinisikannya, maka sistem akan menggunakan nilai default yang disediakan oleh Theme aplikasi secara global.
