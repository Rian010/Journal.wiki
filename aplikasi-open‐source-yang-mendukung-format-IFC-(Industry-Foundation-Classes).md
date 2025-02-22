Berikut adalah daftar **aplikasi open-source** yang mendukung format **IFC (Industry Foundation Classes)** untuk kolaborasi BIM (Building Information Modeling) dan manajemen data konstruksi. Aplikasi ini gratis, dapat dikustomisasi, dan cocok untuk arsitek, insinyur, atau kontraktor yang ingin bekerja dengan model BIM tanpa bergantung pada software berbayar:

---

### **1. BIM Authoring Tools (Pembuatan Model IFC)**  
#### **FreeCAD + BIM Workbench**  
- **Fitur**:  
  - Modul BIM di FreeCAD memungkinkan pembuatan model IFC 2x3 dan IFC4.  
  - Mendukung desain arsitektur, struktur, dan MEP (Mekanikal, Elektrikal, Plumbing).  
- **Platform**: Windows, macOS, Linux.  
- **Website**: [freecad.org](https://www.freecad.org)  
- **Add-on BIM Workbench**: [GitHub BIM Workbench](https://github.com/paullee0/freecad.bim)  

#### **BlenderBIM**  
- **Fitur**:  
  - Add-on untuk Blender yang mengubahnya menjadi alat BIM penuh dengan dukungan IFC4.  
  - Cocok untuk visualisasi, analisis, dan validasi model IFC.  
- **Platform**: Windows, macOS, Linux.  
- **Website**: [blenderbim.org](https://blenderbim.org)  

---

### **2. IFC Viewers (Penampil Model IFC)**  
#### **BIM Vision**  
- **Fitur**:  
  - Penampil IFC gratis untuk mengeksplorasi model 3D, metadata, dan properti elemen.  
  - Mendukung clash detection sederhana dan pengukuran jarak.  
- **Platform**: Windows.  
- **Website**: [bimvision.eu](https://bimvision.eu)  

#### **IfcPlusPlus Viewer**  
- **Fitur**:  
  - Penampil IFC berbasis OpenSceneGraph dengan navigasi model 3D yang intuitif.  
- **Platform**: Windows, Linux.  
- **Website**: [GitHub IfcPlusPlus](https://github.com/ifcquery/ifcplusplus)  

---

### **3. IFC Converters & Tools (Konversi & Manipulasi IFC)**  
#### **IfcConvert** (Bagian dari IfcOpenShell)  
- **Fitur**:  
  - Konversi file IFC ke format lain (OBJ, DAE, SVG, dll.) melalui command-line.  
- **Platform**: Windows, macOS, Linux.  
- **Website**: [ifcopenshell.org](https://ifcopenshell.org)  

#### **IfcGeomServer**  
- **Fitur**:  
  - Library untuk mengekstrak geometri dari file IFC dan mengonversinya ke format 3D.  
- **Platform**: Cross-platform.  
- **Website**: [GitHub IfcGeomServer](https://github.com/IFCWebViewer/ifc-geom-server)  

---

### **4. Analisis & Validasi IFC**  
#### **IfcDiff**  
- **Fitur**:  
  - Membandingkan dua file IFC untuk menemukan perbedaan geometri atau metadata.  
- **Platform**: Cross-platform (Python).  
- **Website**: [GitHub IfcDiff](https://github.com/opensourceBIM/IfcDiff)  

#### **IfcOpenShell**  
- **Fitur**:  
  - Library Python untuk membaca, menulis, dan memanipulasi file IFC.  
  - Cocok untuk pengembang yang ingin membuat alat kustom berbasis IFC.  
- **Platform**: Cross-platform.  
- **Website**: [ifcopenshell.org](https://ifcopenshell.org)  

---

### **5. Kolaborasi & Manajemen IFC**  
#### **BIMServer**  
- **Fitur**:  
  - Platform server open-source untuk berbagi, menyimpan, dan mengelola model IFC secara kolaboratif.  
  - Mendukung query IFC dan integrasi dengan aplikasi lain.  
- **Platform**: Cross-platform.  
- **Website**: [bimserver.org](https://bimserver.org)  

---

### **6. Library & SDK untuk Pengembang**  
#### **IfcSharp**  
- **Fitur**:  
  - Library .NET untuk membaca dan menulis file IFC.  
- **Website**: [GitHub IfcSharp](https://github.com/IfcSharp)  

#### **IFC.js**  
- **Fitur**:  
  - Library JavaScript untuk memvisualisasikan dan memproses model IFC di browser web.  
  - Contoh proyek: [web-ifc-viewer](https://github.com/IFCjs/web-ifc-viewer).  
- **Website**: [IFC.js](https://ifcjs.github.io)  

---

### **Keunggulan Aplikasi Open-Source IFC**  
1. **Gratis**: Tidak perlu membayar lisensi mahal seperti Autodesk Revit.  
2. **Interoperabilitas**: Bekerja dengan model IFC dari berbagai software (Revit, ArchiCAD, dll.).  
3. **Kustomisasi**: Kode sumber terbuka memungkinkan penyesuaian sesuai kebutuhan proyek.  
4. **Komunitas Aktif**: Dukungan dari pengembang dan pengguna di forum seperti GitHub atau Discord.  

---

### **Keterbatasan**  
- **Kurangnya Fitur Komersial**: Tidak semua fitur BIM tingkat lanjut (seperti simulasi real-time) tersedia.  
- **Kurva Belajar**: Membutuhkan pemahaman teknis untuk instalasi dan penggunaan alat berbasis kode.  

---

### **Contoh Alur Kerja dengan Aplikasi Open-Source IFC**  
1. **Desain**: Buat model di FreeCAD dengan BIM Workbench.  
2. **Ekspor IFC**: Simpan sebagai file `.ifc`.  
3. **Validasi**: Gunakan IfcDiff untuk membandingkan versi model.  
4. **Visualisasi**: Buka di BIM Vision atau BlenderBIM untuk presentasi.  
5. **Kolaborasi**: Unggah ke BIMServer untuk dibagikan dengan tim.  

---

### **Sumber Belajar**  
- **IfcOpenShell Tutorial**: [ifcopenshell.github.io](https://ifcopenshell.github.io)  
- **BlenderBIM Dokumentasi**: [blenderbim.org/docs](https://blenderbim.org/docs)  
- **Komunitas BIM Open-Source**: [OSArch.org](https://osarch.org)  

---

Dengan aplikasi open-source IFC, Anda dapat berpartisipasi dalam ekosistem BIM tanpa bergantung pada software berbayar. Meskipun memerlukan usaha ekstra untuk mempelajarinya, fleksibilitas dan kontrol yang ditawarkan sangat berharga bagi proyek konstruksi berkelanjutan! 🏗️💻🔧