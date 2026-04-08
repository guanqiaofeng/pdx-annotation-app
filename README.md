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
4. **Save**: Use the **"Export Data"** button to download your results as a `.json` file.
5. **Note**: 
    - `x-axis` are fixed 0-50 days. `Time 0` is the start of drug treatment.
    - `y-axis` is normalized, with time 0 normalized to volume 0. `-1` (red dash line) indicates tumour disappear. `10` indicates 10 times larger than the original tumour volume (time 0).
    - **Category Explanation**
        - **Category 1**: tumour growth **similar to control**.
        - **Category 2**: tumour growth is **inhibited compared to control**, but tumour is still **enlarging** compared to time 0. 
        - **Category 3**: tumour growth is **inhibited compared to control**, and tumour volume stays **stable**.
        - **Category 4**: tumour growth is **inhibited compared to control**, and tumour volume is **shrinking**, but not disappearing.
        - **Category 5**: tumour growth is **inhibited compared to control**, and tumour **disappeared** during treatment. 

## 🛠 Technical Notes
- Grid: 4 columns × 4 rows per page.
- Persistence: Progress is saved automatically via browser `localStorage`.
- Optimization: Images are pre-processed with fixed axes and no tick marks to maintain consistency for downstream Machine Learning (CNN) training.