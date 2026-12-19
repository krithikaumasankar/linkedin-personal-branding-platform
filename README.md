# BrandCraft – Personal Branding Website

**From Zero to LinkedIn Hero. Let's Make You Known!**

BrandCraft is a responsive personal branding website designed to help professionals build a strong and recognizable presence on LinkedIn. It presents personal branding services, LinkedIn content strategies, profile audits, and consultation options through a modern and user-friendly interface.

## 🌟 Features

- **Responsive Design:** Adapts to desktop, tablet, and mobile screen sizes.
- **Modern Landing Page:** Clean layout with an engaging hero section and clear call-to-action buttons.
- **Personal Branding Services:** Highlights LinkedIn content strategy, content scripting, LinkedIn management, and personal branding.
- **Lead Generation Form:** Collects visitor details such as name, email address, and phone number.
- **LinkedIn Profile Audit:** Showcases a ₹1 profile audit service and its benefits.
- **Results Section:** Displays key statistics and highlights.
- **Testimonials:** Includes customer feedback and experiences.
- **FAQ Section:** Interactive accordion for frequently asked questions.
- **Mobile Navigation:** Toggle-based navigation for smaller screens.

## 🛠️ Technologies Used

- **HTML5** – Website structure and content.
- **CSS3** – Styling, layouts, animations, and responsive design.
- **JavaScript** – Form handling, mobile navigation, and FAQ interactions.
- **Google Fonts** – Sora and Inter typography.
- **Google Apps Script** – Backend endpoint for lead form submissions.
- **Cashfree** – External payment link for the LinkedIn profile audit.

## 📂 Project Structure

```text
brandcraft-personal-branding-website/
│
├── index.html       # Main website file (HTML, CSS and JavaScript)
└── README.md        # Project documentation
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/brandcraft-personal-branding-website.git
```

### 2. Navigate to the Project Folder

```bash
cd brandcraft-personal-branding-website
```

### 3. Run the Website

Open the `index.html` file in your preferred web browser.

No additional dependencies or installation steps are required.

## ⚙️ Form Integration

The lead generation form is connected to a Google Apps Script web application endpoint.

To use the form with your own backend:

1. Create and deploy a Google Apps Script web application.
2. Configure it to receive the visitor's name, email, and phone number.
3. Update the `SCRIPT_URL` constant in the JavaScript section of `index.html` with your deployed endpoint.
4. Test the form submission and verify that the data is received correctly.

**Note:** The current form uses a GET request with `no-cors` mode. This does not allow the browser to verify the server's response. Test the backend independently before relying on the displayed success message. Avoid collecting or exposing personal information without appropriate privacy and security measures.

## 🎨 Design Highlights

- Professional blue and navy color palette.
- Clean typography using Sora and Inter.
- Card-based layouts and subtle shadows.
- Responsive grid and flexbox layouts.
- Clear navigation and call-to-action sections.
- Interactive elements for better user experience.

## 🔮 Future Enhancements

- Add a dedicated privacy policy and terms of service.
- Improve form submission with proper server-side response handling.
- Add input validation and spam protection.
- Connect actual social media profile links.
- Enhance accessibility and SEO.
- Add analytics to understand visitor engagement.

## 👩‍💻 Author

**Krithika U.**

Computer Science and Engineering Student

## 📄 License

This project is available for learning and demonstration purposes. Add an appropriate open-source license if you intend to permit reuse, modification, or distribution.

---

⭐ If you find this project useful, consider giving the repository a star!
