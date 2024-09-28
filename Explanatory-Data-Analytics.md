EDA (_Exploratory Data Analytics_) adalah pendekatan untuk analisis data dengan menggunakan berbagai teknik untuk mendapatkan wawasan tentang data.

Basic steps in any exploratory data analysis :
1. Pembersihan dan prapemrosesan.
2. Analisis statistik.
3. Visualisasi untuk analisis tren, deteksi anomali, deteksi outlier (dan penghapusan).

Steps in EDA : 
<img width="743" alt="1" src="https://github.com/user-attachments/assets/19840d2e-095c-4cd5-9038-b434b6ab495a">

Mengapa EDA penting : 
1. Meningkatkan pemahaman variabel dengan mengekstrak nilai rata-rata, rata-rata, minimum, dan maksimum, dll. 
2. Menemukan kesalahan, outlier, dan nilai yang hilang dalam data. 
3. Identifikasi pola dengan memvisualisasikan data dalam grafik seperti grafik batang, plot sebar, peta panas, dan histogram.

Untuk melakukan EDA, ada beberapa library python yang dibutuhkan antara lain : 

```python
pip install pandas
```
Pandas: Digunakan untuk manipulasi dan analisis data. 

```python
pip install numpy
```
NumPy: Digunakan untuk komputasi numerik, khususnya untuk array multidimensi dan operasi matematika kompleks. 

```python
pip install matplotlib
```
Matplotlib : Library untuk visualisasi data, terutama untuk membuat grafik statis 2D seperti line plot, scatter plot, bar chart, histogram, dan lainnya.

```python
pip install seaborn
```
Seaborn: Dibangun di atas Matplotlib dan lebih fokus pada visualisasi data statistik. Seaborn membuat grafik lebih mudah dan estetis.

Setelah melakukan penginstalan, maka selanjutnya lakukan import libraries.


```python
import pandas as pd 
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

```

1. Langkah pertama : Membaca Data menggunakan read_csv().
```python
data = pd.read_csv('C:\\Users\\ASUS\\Downloads\\GlobalWeatherRepository.csv')
data
```
2. Mengecek Informasi yang dimiliki data.

```python
data.info()
```

3. Mengecek Statistika Deskriptif dari data.

```python
data.describe()
```

4. Mengecek 20 data pertama.
```python
data.head(20)
```

5. Mengecek data duplikat
```python
# Check for duplicate rows
duplicates = data.duplicated().sum()
print(f'Duplicate Rows: {duplicates}')
```

6. Mengecek nilai unik pada data
```python
data.nunique()
```

7. Mengecek jumlah nilai yang kosong pada data.
```python
null_values = data.isnull().sum()
null_values
```