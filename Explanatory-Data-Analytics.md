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

5. Mengecek data duplikat.
```python
# Check for duplicate rows
duplicates = data.duplicated().sum()
print(f'Duplicate Rows: {duplicates}')
```

6. Mengecek nilai unik pada data.
```python
data.nunique()
```

7. Mengecek jumlah nilai yang kosong pada data.
```python
null_values = data.isnull().sum()
null_values
```

### Mencari Korelasi pada data : 

1. Melihat semua jenis kondisi cuaca yang unik di 'condition_text'.
```python
jenis_condition = data['condition_text'].unique()
jenis_condition
```
2. Menghitung korelasi antara Suhu(c) dengan Kualitas Udara.
```python
correlation_matrix = data[['temperature_celsius', 'air_quality_PM2.5', 'air_quality_PM10']].corr()
print(correlation_matrix)
# Membuat heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', fmt=".2f", square=True, cbar=True)
plt.title('Heatmap of Temperature and Air Quality Correlation')
plt.show()
```

3. Menghitung korelasi antara Suhu(c) dengan Kecepatan Angin.
```python
correlation_matrix1 = data[['temperature_celsius', 'wind_mph', 'wind_kph']].corr()
print(correlation_matrix1)

# Membuat heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(correlation_matrix1, annot=True, cmap='coolwarm', fmt=".2f", square=True, cbar=True)
plt.title('Heatmap of Temperature and Wind Velocity')
plt.show()
```

4. Menghitung korelasi antara Suhu(c) dengan Kelembaban.
```python
correlation_matrix2 = data[['humidity', 'temperature_celsius']].corr()
print(correlation_matrix2)
# Membuat heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(correlation_matrix2, annot=True, cmap='coolwarm', fmt=".2f", square=True, cbar=True)
plt.title('Heatmap of Temperature and humidity')
plt.show()
```

5. Menghitung korelasi antara Suhu(c) dengan Curah Hujan.
correlation_matrix3 = data[['precip_mm', 'precip_in','temperature_celsius']].corr()
print(correlation_matrix3)
# Membuat heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(correlation_matrix3, annot=True, cmap='coolwarm', fmt=".2f", square=True, cbar=True)
plt.title('Heatmap of Temperature and Precipitation')
plt.show()

### Mencari Insight pada data : 

1. Lakukan Filter pada data untuk menemukan suatu wawasan.
Misalnya pada data diatas ada beberapa insight yang bisa diambil :

```python
filtered_data = data[data['condition_text'].str.lower() == 'partly cloudy']
filtered_data[['location_name', 'temperature_celsius', 'condition_text']]
# Kode ini digunakan untuk mendapatkan informasi tentang lokasi dan suhu untuk kondisi cuaca "partly cloudy."
```
