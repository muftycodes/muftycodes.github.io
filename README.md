# MuftyCodes Portfolio

A premium, modern single-page portfolio website for showcasing frontend UI engineering skills. Built with HTML, CSS, Tailwind CSS, and vanilla JavaScript with smooth animations and responsive design.

![Portfolio Preview](assets/profile.jpeg)

## 🚀 Features

- **Modern Design**: Glassmorphism effects, smooth gradients, and vibrant colors
- **Smooth Animations**: Scroll-triggered animations, typing effects, and micro-interactions
- **Fully Responsive**: Mobile-first design that works on all devices
- **SEO Optimized**: Proper meta tags, semantic HTML, and accessibility features
- **Performance**: Lazy loading, optimized assets, and efficient animations
- **Interactive**: Custom cursor, parallax effects, and smooth scrolling

## 🛠️ Technologies Used

- HTML5
- CSS3 (Custom Properties, Flexbox, Grid)
- Tailwind CSS (via CDN)
- Vanilla JavaScript
- Intersection Observer API
- CSS Animations & Transitions

## 📁 Project Structure

```
muftycodes.github.io/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── script.js           # JavaScript functionality
├── assets/             # Images and media
│   ├── profile.jpeg
│   ├── project1.png
│   ├── project2.png
│   └── project3.png
└── README.md           # This file
```

## 🌐 Deploying to GitHub Pages

Follow these steps to deploy your portfolio to GitHub Pages:

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon in the top right and select **New repository**
3. Name your repository: `yourusername.github.io` (replace `yourusername` with your GitHub username)
4. Set the repository to **Public**
5. Click **Create repository**

### Step 2: Push Your Code to GitHub

```bash
# Initialize git in your project folder
cd /path/to/muftycodes.github.io
git init

# Add all files
git add .

# Commit your changes
git commit -m "Initial commit: Portfolio website"

# Add your GitHub repository as remote
git remote add origin https://github.com/yourusername/yourusername.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select **main** branch
5. Click **Save**

### Step 4: Access Your Live Site

Your portfolio will be live at: `https://yourusername.github.io`

It may take a few minutes for the site to go live. Once deployed, any changes you push to the `main` branch will automatically update your live site.

## 🎨 Customization Guide

### Update Personal Information

1. **Name & Title**: Edit the hero section in `index.html`
   ```html
   <h1 class="hero-name">Your Name</h1>
   <h2 class="hero-title">Your Title</h2>
   ```

2. **About Section**: Update your bio in the about section
3. **Skills**: Add or remove skill cards in the skills section
4. **Projects**: Replace project images and descriptions
5. **Contact Info**: Update email, GitHub, and LinkedIn links

### Change Colors

Edit CSS variables in `styles.css`:

```css
:root {
    --color-primary: hsl(250, 84%, 54%);
    --color-secondary: hsl(280, 84%, 54%);
    --color-accent: hsl(320, 84%, 54%);
}
```

### Add Your Own Images

Replace the images in the `assets/` folder:
- `profile.jpeg` - Your profile photo
- `project1.png`, `project2.png`, `project3.png` - Your project screenshots

## 📱 Responsive Breakpoints

- **Mobile**: < 480px
- **Tablet**: 481px - 768px
- **Desktop**: > 768px

## ⚡ Performance Tips

1. **Optimize Images**: Compress images before uploading (use tools like TinyPNG)
2. **Lazy Loading**: Images are already lazy-loaded via Intersection Observer
3. **Minimize CSS**: Consider minifying CSS for production
4. **CDN**: Tailwind CSS is loaded via CDN for faster delivery

## 🐛 Troubleshooting

### Site Not Loading
- Check that your repository name is exactly `yourusername.github.io`
- Ensure GitHub Pages is enabled in repository settings
- Wait 5-10 minutes for initial deployment

### Images Not Showing
- Verify image paths are correct (case-sensitive)
- Check that images are in the `assets/` folder
- Ensure images are committed and pushed to GitHub

### Animations Not Working
- Check browser console for JavaScript errors
- Ensure `script.js` is properly linked in `index.html`
- Test in different browsers (Chrome, Firefox, Safari)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio. If you find any bugs or have suggestions, please open an issue!

## 📧 Contact

- **Email**: hello@muftycodes.dev
- **GitHub**: [@muftycodes](https://github.com/muftycodes)
- **LinkedIn**: [muftycodes](https://linkedin.com/in/muftycodes)

---

**Built with ❤️ by MuftyCodes**

*Last updated: February 2026*
