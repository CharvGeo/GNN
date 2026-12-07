# Future Version Notes / Σημειώσεις για Μελλοντική Έκδοση

- **Κάθετο κεντράρισμα (vertical centering) στο πλαίσιο `ΑΠΟΨΗ / EDITORIAL` (`.editorial-box`):**
  - Στην αρχική σελίδα (desktop layout), τόσο η αριστερή στήλη (`ΑΠΟΨΗ / EDITORIAL` + ο τίτλος `h2`) όσο και η δεξιά στήλη (`blockquote` με το κείμενο του editorial) να κεντραριστούν κάθετα (πάνω–κάτω) μέσα στο κρεμ πλαίσιο (`.main-home > .editorial-box`), αντί να ευθυγραμμίζονται προς τα πάνω.
  - Τεχνική υλοποίηση (CSS στο `dist/news.css`): χρήση `align-items: center` ή wrapper/flexbox/grid row alignment (`.main-home>.editorial-box { align-items: center; }` και ομαδοποίηση `.eyebrow` + `h2` ή `align-content: center` ώστε να κεντράρονται ομοιόμορφα πάνω–κάτω και οι δύο στήλες).
