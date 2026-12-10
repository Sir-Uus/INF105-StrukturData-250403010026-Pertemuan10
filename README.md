# Praktikum 10 Binary Search Tree (BST)

## Identitas Mahasiswa

- **Nama** : Muhammad Firdaus
- **NIM** : 250403010026
- **Kelas** : B

---

## Pertanyaan Analisis 1

![Hasil Tugas 1](./img/tugas1.png)

Karena aturan BST semua kunci di subtree kiri lebih kecil dari simpul, dan semua kunci di subtree kanan lebih besar. inorder_taversal() mengunjungi kiri dulu, lalu simpul, lalu kanan. dan untuk urutan penyisipan hanya memengaruhi bentuk pohon, bukan hubungan kecil-besar antar simpul.

## Pertanyaan Analisis 2

![Hasil Tugas 1](./img/tugas2.png)

Letaknya In-Order Predecessor adalah simpul dengan kunci terbesar di subtree kiri dari simpul yang dihapus. Cara mencarinya masuk ke anak kiri, lalu terus bergerak ke kanan sampai tidak ada anak kanan lagi. Pada contoh menghapus 50, predecessornya adalah 40. Predecessor adalah cerminan dari successor, yang berada di subtree kanan dan dicari dengan terus bergerak ke kiri. Mengapa tetap valid dalam urutan in-order, predecessor adalah kunci yang berada tepat sebelum simpul target, dan successor adalah kunci tepat sesudahnya. Kunci pengganti harus memenuhi dua syarat yaitu lebih besar dari semua kunci di subtree kiri, dan lebih kecil dari semua kunci di subtree kanan.
