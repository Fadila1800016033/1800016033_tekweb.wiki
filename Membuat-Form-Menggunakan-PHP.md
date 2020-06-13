# Membuat Form Menggunakan HTML 

Langkah pertama yang dilakukan yaitu membuat halaman form terlebih dahulu. Code yang digunakan seperti Gambar 1. 


![1](https://user-images.githubusercontent.com/62318507/84568127-8920e700-ada7-11ea-9b18-b3765a2035c6.PNG)

**Gambar 1**

Hasil dari code yang telah dibuat akan menghasilkan form seperti Gambar 2.

![2](https://user-images.githubusercontent.com/62318507/84568128-8b834100-ada7-11ea-985f-023750c29bb5.PNG)

**Gambar 2**
# Membuat Halaman untuk Menyimpan Data Menggunakan PHP

Setelah membuat form,kita perlu membuat halaman baru yang digunakan untuk menyimpan data yang telah di inputkan. Code yang digunakan yaitu seperti Gambar 3. Karena pada file formmhs.html menggunakan metode POST maka variabel yang digunakan dalam pembuatan halaman mhs.php yaitu $_POST 


![3](https://user-images.githubusercontent.com/62318507/84568131-8c1bd780-ada7-11ea-8389-4a66f4fec878.PNG)

**Gambar 3**

Maka hasil dari code tersebut seperti pada Gambar 4. 

![4](https://user-images.githubusercontent.com/62318507/84568133-8d4d0480-ada7-11ea-90a6-aa803d945a37.PNG)

**Gambar 4**

Agar dapat mengakses melalui Google atau yang lainya maka kita harus memindahkan file tersebut ke dalam xampp/htdoc seperti pada Gambar 5.

![5](https://user-images.githubusercontent.com/62318507/84568123-86be8d00-ada7-11ea-9384-2b0fd6fc5242.PNG)

**Gambar 5**

# Cara Mempush File ke Github 

1. yaitu dengan menuliskan perintah _**git init**_ untuk menginisialisasi 

![11](https://user-images.githubusercontent.com/62318507/84568359-1e70ab00-ada9-11ea-9f7d-cb3b66d3df58.PNG)

2. Kemudian menuliskan perintah **_git status_** untuk melihat file apa saja yang belum terupload 

![22](https://user-images.githubusercontent.com/62318507/84568360-1fa1d800-ada9-11ea-836d-0f2fa8263ccb.PNG)

3. Setelah itu _**git add .**_ untuk menambahkan / mengupload file yang belum terupload 

![33](https://user-images.githubusercontent.com/62318507/84568361-20d30500-ada9-11ea-8a2f-0f9ab8db68a7.PNG)

4. Kemudian menuliskan perintah **_git commit -m "Nama Commit_**

![44](https://user-images.githubusercontent.com/62318507/84568362-216b9b80-ada9-11ea-97ac-ced4265199f7.PNG)

5. Setelah itu meeremotenya dengan perintah **_git remote add origin https://github.com/Fadila1800016033/1800016033_tekweb.git
_**

![55](https://user-images.githubusercontent.com/62318507/84568363-229cc880-ada9-11ea-8355-9f45111e1ce3.PNG)

6. Setelah itu baru kita mempushnya dengan perintah **_git push -u origin master_**

![66](https://user-images.githubusercontent.com/62318507/84568358-1c0e5100-ada9-11ea-833d-fa9921f5aa12.PNG)