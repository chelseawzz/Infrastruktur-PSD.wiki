EDA (_Exploratory Data Analysis_) adalah pendekatan untuk analisis data dengan menggunakan berbagai teknik untuk mendapatkan wawasan tentang data.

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
[Link Dataset](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)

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
output :

<img width="443" alt="wind" src="https://github.com/user-attachments/assets/26a216d0-807e-417d-809d-9da802b635b7">

Suhu vs Keceepatan angin  (0.04): Korelasi positif yang sangat lemah antara suhu dan wind_mph , 
artinya sedikit peningkatan suhu berpotensi berkaitan# dengan sedikit peningkatan wind_mph, namun pengaruhnya minimal.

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

output :

<img width="449" alt="Heatmap" src="https://github.com/user-attachments/assets/84fc870d-383e-47cf-9b50-f2f6c797e00e">

Humidity vs Temperature Celsius (-0.48): Korelasi negatif moderat antara kelembaban dan suhu. 
Ini berarti bahwa ketika suhu meningkat, kelembaban cenderung menurun, tetapi tidak dalam hubungan yang sangat kuat.

Perlu diingat bahwa :

Nilai 1 berarti korelasi sempurna positif, artinya kedua variabel bergerak bersama-sama.
Nilai -1 berarti korelasi sempurna negatif, artinya satu variabel naik saat yang lain turun.
Nilai 0 berarti tidak ada korelasi antara kedua variabel.


5. Menghitung korelasi antara Suhu(c) dengan Curah Hujan.
```python
correlation_matrix3 = data[['precip_mm', 'precip_in','temperature_celsius']].corr()
print(correlation_matrix3)
# Membuat heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(correlation_matrix3, annot=True, cmap='coolwarm', fmt=".2f", square=True, cbar=True)
plt.title('Heatmap of Temperature and Precipitation')
plt.show()
```

output :

<img width="445" alt="percip" src="https://github.com/user-attachments/assets/1e6742f2-9fad-4f7a-8cac-cf6827467656">

Precip_mm vs Temperature (-0.07): Korelasi negatif yang sangat lemah antara curah hujan dalam milimeter dan suhu. 
Ini berarti bahwa kenaikan atau penurunan suhu hampir tidak berpengaruh pada curah hujan dalam milimeter.

Korelasi Keseluruhan : 

![12](https://github.com/user-attachments/assets/cab2d73a-fce8-47c9-8ffd-027871bbc93d)

### Mencari Insight pada data : 

Lakukan Filter pada data untuk menemukan suatu wawasan.
1. Mencari informasi terkait Suhu dengan Kondisi Cuaca :

```python
# Kode ini digunakan untuk mendapatkan informasi tentang lokasi dan suhu untuk kondisi cuaca "partly cloudy."
filtered_data = data[data['condition_text'].str.lower() == 'partly cloudy']
filtered_data[['location_name', 'temperature_celsius', 'condition_text']]

# Membuat boxplot untuk suhu dalam Celsius
plt.figure(figsize=(8, 6))
sns.boxplot(data=filtered_data, y='temperature_celsius')
plt.title('Boxplot of Temperature (Celsius) for Partly Cloudy Condition')
plt.ylabel('Temperature (Celsius)')
plt.show()
```

output :

<img width="635" alt="temp" src="https://github.com/user-attachments/assets/6dfaed4f-c84b-4e75-b0c3-0d1d0c1664d8">

Pada boxplot tersebut : 
Maximum suhu : 40°C
Minimum Suhu : 15°C
Median : 27°C
Outlier dalam boxplot ini menunjukkan adanya variasi suhu yang cukup ekstrim pada kondisi sebagian berawan.


```python
# Kode ini digunakan untuk mendapatkan informasi tentang lokasi dan suhu untuk kondisi cuaca "Sunny."
filtered_data2 = data[data['condition_text'] == 'Sunny']
filtered_data2[['location_name', 'temperature_celsius', 'condition_text']]

# Membuat boxplot untuk suhu dalam Celsius
plt.figure(figsize=(8, 6))
sns.boxplot(data=filtered_data2, y='temperature_celsius')

# Menambahkan judul dan label
plt.title('Boxplot of Temperature (Celsius) for Sunny')
plt.ylabel('Temperature (Celsius)')

# Menampilkan plot
plt.show()
```

output :

<img width="635" alt="sunny" src="https://github.com/user-attachments/assets/77d47a80-a0ac-4cc6-9fe5-c440e2ab01f3">


```python
# Kode ini digunakan untuk mendapatkan informasi tentang lokasi dan suhu untuk kondisi cuaca "Clear."
filtered_data4 = data[data['condition_text'] == 'Clear']
filtered_data4[['location_name', 'temperature_celsius', 'condition_text']]

# Membuat boxplot
plt.figure(figsize=(8, 6))
sns.boxplot(data=filtered_data4, y='temperature_celsius')
plt.title('Boxplot of Temperature (Celsius) for Clear')
plt.ylabel('Temperature (Celsius)')

# Menampilkan plot
plt.show()

```

output :

<img width="637" alt="clear" src="https://github.com/user-attachments/assets/0aca80d2-c76b-4a09-9696-2e24221d19d7">

```python
# Kode ini digunakan untuk mendapatkan informasi tentang lokasi dan suhu untuk kondisi cuaca "Moderate or heavy rain with thunder."
filtered_data6 = data[data['condition_text'] == 'Moderate or heavy rain with thunder']
filtered_data6[['location_name', 'temperature_celsius', 'condition_text']]

# Membuat boxplot untuk suhu dalam Celsius
plt.figure(figsize=(8, 6))
sns.boxplot(data=filtered_data6, y='temperature_celsius')

# Menambahkan judul dan label
plt.title('Boxplot of Temperature (Celsius) for Moderate or heavy rain with thunder')
plt.ylabel('Temperature (Celsius)')

# Menampilkan plot
plt.show()
```

output : 

<img width="635" alt="mode" src="https://github.com/user-attachments/assets/786e9af4-8133-49ec-b6ec-5c1b9a1575a2">


Terimakasih : 😊
