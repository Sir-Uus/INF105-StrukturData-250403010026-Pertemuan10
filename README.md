# Praktikum 10 Binary Search Tree (BST)

## Identitas Mahasiswa

- **Nama** : Muhammad Firdaus
- **NIM** : 250403010026
- **Kelas** : B

---

## Analisis 1

![Hasil Tugas 1](./img/tugas1.png)

Karena aturan BST semua kunci di subtree kiri lebih kecil dari simpul, dan semua kunci di subtree kanan lebih besar. inorder_taversal() mengunjungi kiri dulu, lalu simpul, lalu kanan. dan untuk urutan penyisipan hanya memengaruhi bentuk pohon, bukan hubungan kecil-besar antar simpul.

## Analisis 2

![Hasil Tugas 2](./img/tugas2.png)

Letaknya In-Order Predecessor adalah simpul dengan kunci terbesar di subtree kiri dari simpul yang dihapus. Cara mencarinya masuk ke anak kiri, lalu terus bergerak ke kanan sampai tidak ada anak kanan lagi. Pada contoh menghapus 50, predecessornya adalah 40. Predecessor adalah cerminan dari successor, yang berada di subtree kanan dan dicari dengan terus bergerak ke kiri. Mengapa tetap valid dalam urutan in-order, predecessor adalah kunci yang berada tepat sebelum simpul target, dan successor adalah kunci tepat sesudahnya. Kunci pengganti harus memenuhi dua syarat yaitu lebih besar dari semua kunci di subtree kiri, dan lebih kecil dari semua kunci di subtree kanan.

## Analisis 3

![Hasil Tugas 3](./img/tugas3.png)

Pustaka standar modern seperti std::map dan TreeMap lebih memilih Red-Black Tree karena jauh lebih cepat saat melakukan perubahan data insert dan delete serta lebih hemat memori. Aturan keseimbangan AVL Tree yang terlalu ketat memaksanya melakukan banyak rotasi berantai hingga ke puncak tree setiap kali data dihapus, sedangkan aturan Red-Black Tree yang lebih longgar membatasinya hanya maksimal 2 rotasi saat insert dan 3 rotasi saat delete, sekaligus hanya membutuhkan 1 bit warna per node. Karena struktur data umum dirancang untuk menangani operasi baca dan tulis secara seimbang, efisiensi modifikasi keseluruhan pada Red-Black Tree jauh lebih menguntungkan dibandingkan selisih kecepatan pencarian AVL Tree yang sangat tipis.

## Hasil Unittest

![Hasil Unittest](./img/tugas4.png)
