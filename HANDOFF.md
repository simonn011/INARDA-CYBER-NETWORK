# HANDOFF: INARDA CYBER NETWORK

> HOW TO USE THIS FILE
> 1. Replace every [bracketed text] with your own answer.
> 2. Delete the "Tip" lines when you are done.
> 3. Keep this file inside your project root folder (next to index.html).

---

## 1. Student Information

- **Name:** Inarda, Symoune Jann P.
- **Course & Section:** HUMCOM1 - IDA-1
- **Root Folder Name:** INARDA-CYBER-NETWORK
- **Date of Week 1 Check:** November 2026
- **No-Switch Policy:** [x] I understand that my theme is LOCKED after the Week 1 check and I cannot change it later.

---

## 2. UX Project Proposal

### 2.1 User Problem
*What real problem will your website help solve? Who has this problem?*

Many small business owners, employees, students, and everyday internet users find it hard to recognize and protect themselves from cyber threats because they may lack proper cybersecurity knowledge and awareness. My website helps by providing simple guides, safety tips, educational videos, and useful resources about phishing, ransomware, and online security.

### 2.2 Target Audience
*Describe the people who will use your website.*

- **Age range:** 15 years old and above
- **Who they are:** Small business owners, employees, students, and everyday internet users
- **Devices they use:** Smartphones, laptops, and desktop computers
- **Internet access:** May use mobile data or Wi-Fi, with different connection speeds
- **Accessibility needs:** Needs readable text, clear navigation, strong color contrast, and mobile-friendly pages
- **How this affects my design:** Use responsive layouts, readable typography, clear navigation, visible buttons, and organized content

### 2.3 Chosen Aesthetic Theme
*How will your website look and feel?*

- **Theme name:** Cyber Dark Mode
- **3 mood words:** modern, secure, professional
- **Why this theme fits my users:** This theme fits a cybersecurity website because its dark background and purple/cyan accents create a modern technology-focused appearance. The clear contrast also helps users read the information and identify important links and buttons.

### 2.4 Interface Goals
*What should users be able to do on your website? Make each goal clear and specific.*

1. Users can find the information they need through the navigation links for Guides, Ransomware, Report, Resources, FAQs, and About.
2. Users can learn how to recognize phishing and understand basic ways to protect their devices and data from ransomware.
3. Users can read the content and use the website comfortably on both mobile phones and desktop computers.

---

## 3. Design Tokens Summary
*Copy these from the :root block in css/style.css.*

| Token Name        | Value     | Where I Use It          |
| ----------------- | --------- | ----------------------- |
| --color-primary   | #7C3AED | Buttons, links, and primary accents |
| --color-secondary | #06B6D4 | Highlights and secondary accents |
| --color-bg        | #0B0E17 | Main page background |
| --color-surface   | #151B2B | Cards and content panels |
| --color-text      | #FFFFFF | Main text |
| --font-main       | Poppins | Headings and body text |
| --font-size-base  | Not defined as a global token | Normal text; sizes are set by individual CSS rules |
| --space-md        | Not defined as a global token | Spacing is set by individual CSS rules |

---

## 4. Folder Structure

```plaintext
INARDA-CYBER-NETWORK/
├── index.html
├── guides.html
├── ransomware.html
├── report.html
├── resources.html
├── faqs.html
├── about.html
├── style.css
├── HANDOFF.md
└── assets/
    ├── images/
    └── videos/
```

---

## 5. Progress Log

- [x] **Week 1:** Project folder and theme established; design tokens and proposal documented. (Confirm the Week 1 check date with your instructor.)
- [x] **Week 2:** Multi-page semantic HTML structure, navigation, and report form created.
- [x] **Week 3:** Styling, responsive layouts, cybersecurity content, resource sections, FAQs, and About page added. (Verify this matches your class progress requirements.)

---

## 6. Handoff Notes
*Write as if another student must continue your work tomorrow.*

- **What is finished:** The seven HTML pages are created. The website includes navigation, cybersecurity guides, ransomware information, a sample report form, resource cards, FAQs, and an About page. The design uses a dark cybersecurity theme with responsive CSS.
- **What is not finished yet:** Confirm that all images and videos are stored in the project assets folders and that every page is using the correct stylesheet path. Test the website on different screen sizes.
- **Known problems or bugs:** The HTML pages link to `style.css`, so the stylesheet must use that exact filename and path. Some media paths were written as local Windows file paths; these will not work on another computer until the files are placed in the project folder and the paths are changed to relative paths. The report/contact forms are sample front-end forms and do not send reports to a server.
- **Next steps:** Rename or move the stylesheet so it matches the HTML link, organize media in `assets/images/` and `assets/videos/`, update media paths, test all navigation links and videos, and check the mobile layout. If the form must submit reports, connect it to an approved form service or backend.

---

## 7. Sources and Credits

- University of Virginia. (n.d.). *Examples of phishing*. https://security.virginia.edu/examples-phishing
- Knight Office Solutions. (n.d.). *What is ransomware?* https://www.knightoffice.com/what-is-ransomware/
- Fortra. (n.d.). *Smishing examples*. https://www.fortra.com/blog/smishing-examples
- Service Directory. (n.d.). *What to back up before closing the office*. https://servicedirectory.co.za/what-to-back-up-before-closing-the-office/
- YouTube educational videos used in the project: https://youtu.be/reM00yStKUQ ; https://youtu.be/JlQovysQBn0 ; https://youtu.be/5-_bwBiI36c ; https://youtu.be/mI1s8W6Q0gg

*Note: Add the names of image creators/websites for any images used, and confirm the publication dates and exact titles of sources before final submission.*
