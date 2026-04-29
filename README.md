# Bike Sharing Dashboard 🚴

Dashboard ini digunakan untuk menganalisis faktor-faktor yang memengaruhi jumlah peminjaman sepeda berdasarkan musim, kondisi cuaca, temperatur, dan kelembapan.

## Setup Environment - Anaconda
```
conda create --name bike-sharing-ds python=3.10
conda activate bike-sharing-ds
pip install -r requirements.txt
```
## Setup Environment - Shell/Terminal
```
mkdir proyek_analisis_data
cd proyek_analisis_data
pip install pipenv
pipenv install
pipenv shell
pip install -r requirements.txt
```
## Run Streamlit App
```
streamlit run dashboard.py
```
## Alternatif jika streamlit tidak dikenali
```
py -m streamlit run dashboard.py
```
