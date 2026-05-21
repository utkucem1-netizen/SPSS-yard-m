
# Research Statistics Research OS v7 Auto Manuscript

Bu sürümde önceki tüm modüllere ek olarak Excel/CSV verisinden otomatik akademik metin üretimi eklenmiştir.

## Yeni Ana Modül

**Auto Manuscript: Excel → Materials & Methods + Results**

Bu modül:
- Yüklenen veri setini özetler
- Değişken tiplerini çıkarır
- Seçilen ana sonuç ve grup değişkenlerine göre temel analizleri çalıştırır
- Materials and Methods metni üretir
- Statistical Analysis paragrafı üretir
- Results taslağı üretir
- Table/Figure legend önerileri verir
- Markdown dosyası olarak indirilebilir taslak oluşturur

## Kurulum

```bash
cd ~/Downloads/research_statistics_research_os_v7_auto_manuscript
pip3 install -r requirements.txt
streamlit run app.py
```

Tarayıcı otomatik açılmazsa:

```text
http://localhost:8501
```
