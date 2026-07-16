# Mahendra Travels - Standalone Static Website for GitHub Pages 🚀

This folder contains a fully polished, self-contained **static version** of your Mahendra Travels website. It is designed to work out-of-the-box on standard hosting servers and **GitHub Pages** without requiring any Node.js compilation, Vite servers, or command builds.

## 📂 Folder Contents
- **`index.html`**: A single-page, completely responsive HTML file holding:
  - Complete navigation system with responsive mobile drawer.
  - Interactive tour filtering (Mountains, Beaches, Wildlife, Culture).
  - Custom pricing cards with up-to-date image links for Sundarbans, Puri, Darjeeling, etc.
  - Direct WhatsApp Enquiry form that automatically collects traveler inputs and sends them directly to `+91 7033897145`.
  - Built with **Tailwind CSS**, **Lucide Icons**, and Google Fonts loaded via safe, lightning-fast public CDNs.

---

## 🌐 How to Host on GitHub Pages (Free Hosting)

To make your website live on the internet under a free custom domain (e.g., `yourusername.github.io/mahendra-travels`), follow these simple steps:

1. **Upload files to a GitHub Repository**:
   - Create a new repository on your GitHub account (e.g. `mahendra-travels`).
   - Copy and upload the contents of **this `/static-website` folder** (the `index.html` file) directly to the root of your newly created repository.

2. **Enable GitHub Pages**:
   - In your GitHub Repository, click on the **Settings** tab.
   - On the left sidebar menu, find and click on the **Pages** option.
   - Under the **Build and deployment** section:
     - Set the **Source** to `Deploy from a branch`.
     - Select your **`main`** or `master` branch as the source, and make sure the folder is set to `/ (root)`.
     - Click **Save**.

3. **Your Live URL**:
   - Wait 1-2 minutes for GitHub Actions to complete the deployment.
   - Refresh the page, and GitHub will provide you with a live link to your beautiful, fast-loading, mobile-friendly travel website!

---

## 🛠️ Customization
To change the phone number, email, or tour prices, simply open `index.html` in any text editor and edit the values under the `<script>` section or HTML elements.

_Crafted for Mahendra Travels. All rights reserved._
