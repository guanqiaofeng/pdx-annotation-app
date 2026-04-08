# PDX Drug Response Annotation App
A web-based interface for expert review and categorical labeling of PDX (Patient-Derived Xenograft) growth curves.

## 🔗 Live Application
[**Access the Annotation Tool Here**](https://guanqiaofeng.github.io/pdx-annotation-app/)

## 📂 Repository Structure
 - `index.html`: Vue.js single-page application.
 - `manifest.csv`: Metadata linking batches to image files.
 - `images/`: Standardized PDX growth curve plots (.webp).
 - `supplement/cat_label/`: Visual reference icons for classification (Slides 1-5).
 
## 📝 Usage for Experts
1. **Identify**: Enter your name to start.
2. **Review**: Compare the Control (brown) and Treatment (teal) lines.
3. **Rate**: Click the visual icon (Slide 1-5) that best matches the response pattern.
    - $y = -1$ (red dashed line) indicates the tumor disappearance threshold.
4. Save: Use the **"Export Data"** button to download your results as a `.json` file.

## 🛠 Technical Notes
- Grid: 4 columns × 4 rows per page.
- Persistence: Progress is saved automatically via browser `localStorage`.
- Optimization: Images are pre-processed with fixed axes and no tick marks to maintain consistency for downstream Machine Learning (CNN) training.