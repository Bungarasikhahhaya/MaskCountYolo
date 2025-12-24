# MaskCountYolo

Face Mask Detection & Counting di Pintu Bus (YOLO11)
Proyek ini membangun sistem visi komputer untuk mendeteksi dan menghitung orang yang menggunakan masker pada video pintu masuk bus menggunakan Ultralytics YOLO11, OpenCV, dan model face‑mask 3 kelas (with_mask, without_mask, mask_weared_incorrect).
​

Fitur
- Deteksi wajah bermasker dan tidak bermasker secara otomatis pada video.
- Hitung jumlah orang bermasker tiap frame dan jumlah orang bermasker unik (berdasarkan ID tracking).
- Menampilkan bounding box, label kelas, confidence, dan ID tracking pada video.
- Dapat digunakan untuk analisis kepatuhan masker di pintu masuk bus atau area ramai lainnya.

Arsitektur Sistem
- Model deteksi: YOLO11 (Ultralytics) custom face‑mask 3 kelas hasil training dari notebook Kaggle “Newbie - mAP50>0.8 Mask Detector, 3 classes YOLO11” (best.pt).
​- Tracking: model.track(..., persist=True) dari Ultralytics untuk memberi ID pada tiap orang sehingga bisa dihitung unik.
​
Framework:
- Python 3.x
- ultralytics (YOLO11)
- opencv-python untuk baca video dan visualisasi.
​