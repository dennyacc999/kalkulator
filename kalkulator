import streamlit as st
import math

# Pengaturan judul halaman
st.set_page_config(page_title="Kalkulator Geometri", page_icon="📐")

st.title("📐 Kalkulator Luas & Keliling")
st.write("Pilih bentuk geometri di bawah ini untuk menghitung hasilnya secara otomatis.")

# Sidebar untuk memilih rumus
shape = st.sidebar.selectbox(
    "Pilih Bangun Datar:",
    ("Persegi", "Persegi Panjang", "Lingkaran")
)

st.subheader(f"Bangun Datar: {shape}")
st.divider()

# Logika perhitungan berdasarkan pilihan
if shape == "Persegi":
    sisi = st.number_input("Masukkan panjang sisi:", min_value=0.0, step=0.1)
    
    luas = sisi ** 2
    keliling = 4 * sisi
    
    st.info(f"**Rumus:** Luas = $s^2$ | Keliling = $4s$")

elif shape == "Persegi Panjang":
    panjang = st.number_input("Masukkan panjang:", min_value=0.0, step=0.1)
    lebar = st.number_input("Masukkan lebar:", min_value=0.0, step=0.1)
    
    luas = panjang * lebar
    keliling = 2 * (panjang + lebar)
    
    st.info(f"**Rumus:** Luas = $p \\times l$ | Keliling = $2(p + l)$")

elif shape == "Lingkaran":
    radius = st.number_input("Masukkan jari-jari (r):", min_value=0.0, step=0.1)
    
    luas = math.pi * (radius ** 2)
    keliling = 2 * math.pi * radius
    
    st.info(f"**Rumus:** Luas = $\pi r^2$ | Keliling = $2\pi r$")

# Menampilkan Hasil
if st.button("Hitung"):
    col1, col2 = st.columns(2)
    with col1:
        st.metric(label="Luas", value=f"{luas:.2f}")
    with col2:
        st.metric(label="Keliling", value=f"{keliling:.2f}")
    
    st.success("Perhitungan selesai!")
