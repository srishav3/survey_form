# Survey Form Project

A clean, responsive, and user-friendly web-based survey form built using **HTML5** and **CSS3**. This project features a modern green aesthetic and captures a wide range of user data including professional roles and technical skill sets.

---

## 🚀 Features

* **Responsive Layout:** Uses viewport units (`vh`, `vw`) to ensure the form adapts to different screen sizes.
* **Form Validation:** Built-in HTML5 validation for names, emails, and ages to ensure data quality.
* **Themed Styling:** A cohesive green-themed design with a structured border and clear typography.
* **Interactive Elements:** * **Dropdowns:** For selecting professional roles.
    * **Radio Buttons:** For single-choice recommendations.
    * **Checkboxes:** For multi-selecting technical skills (C++, Python, React, etc.).
    * **Text Area:** A large input area for detailed user feedback.

---

## 🛠️ Technologies Used

* **HTML5:** Structure and semantic form elements.
* **CSS3:** Flexbox-like spacing, custom margins, and professional color schemes.

---

## 📂 Project Structure

* `index.html` - The core structure and input fields of the form.
* `style.css` - The styling file that handles the green theme, layout, and button designs.

---

## 💻 How to Use

1.  **Download** the `index.html` and `style.css` files into the same folder.
2.  **Open** `index.html` in your preferred web browser.
3.  **Fill out** the form and click **Submit**.

---

## 📝 Note for Developers

The form is currently set to `method="post"`. To make this form functional for data collection, you will need to:
1.  Add an `action` attribute to the `<form>` tag (e.g., `action="submit_form.php"`).
2.  Connect it to a backend service or a form handling tool like Formspree.

---

## 🎨 Customization

To change the main theme color, update the following in `style.css`:
* **Border:** Change `border: 5px solid rgb(4, 167, 4);` in the `body` tag.
* **Button:** Change `background-color` in the `#submit` selector.
