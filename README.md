# LangSmith Evaluation Presentation

A professional HTML-based presentation built with Reveal.js covering LangSmith's evaluation framework for AI/ML engineers.

## 🎯 Presentation Structure

1. **Introduction** - The LLM Evaluation Gap
2. **Core Toolkit** - Types of Evaluators (Code, LLM-as-Judge, Pairwise)
3. **End-to-End Workflow** - Datasets, Running Evaluations, Analysis
4. **Advanced Techniques** - CI/CD, Stepwise Evaluation, Multimodal
5. **Human-in-the-Loop** - Annotation, Feedback Cycles, Few-Shot Learning
6. **Balanced View** - Best Practices, Pitfalls, Q&A

## 🚀 How to Run

### Option 1: Using Python's Built-in Server
```bash
python -m http.server 8000
```
Then open: http://localhost:8000

### Option 2: Using Node.js http-server
```bash
npx http-server -p 8000
```
Then open: http://localhost:8000

### Option 3: Direct File Open
Simply open `index.html` in your browser (though some features may not work without a server)

## 🎮 Navigation Controls

- **Arrow Keys** or **Space**: Next/Previous slide
- **F**: Fullscreen mode
- **S**: Speaker notes view (presenter mode)
- **ESC**: Overview mode (see all slides)
- **?**: Help menu

## 🎨 Features

- **Modern Dark Theme** - GitHub-inspired color scheme
- **Syntax Highlighting** - Code examples with Monokai theme
- **Responsive Design** - Works on different screen sizes
- **Pros/Cons Grids** - Visual comparison boxes
- **Interactive Elements** - Fragments and animations
- **Speaker Notes** - Press 'S' to see detailed notes for each slide

## 📝 Customization

### Changing Colors
Edit the CSS variables in `index.html`:
```css
:root {
    --r-background-color: #0d1117;
    --r-main-color: #e6edf3;
    --r-heading-color: #58a6ff;
}
```

### Adding Slides
Add new `<section>` elements inside `<div class="slides">`:
```html
<section>
    <h2>Your Title</h2>
    <p>Your content</p>
</section>
```

### Speaker Notes
Add notes for presenter mode:
```html
<aside class="notes">
    These notes are only visible in speaker view (press 'S')
</aside>
```

## 🎤 Presentation Tips

1. **Open Speaker View** - Press 'S' to see notes, timer, and preview
2. **Practice Navigation** - Use ESC to see overview and jump to sections
3. **Test Code Examples** - Ensure syntax highlighting looks good
4. **Check Timing** - Speaker view shows elapsed/total time
5. **Backup Plan** - Export to PDF for offline backup

## 📦 Dependencies

- Reveal.js (installed via npm)
- Reveal.js plugins: Markdown, Highlight, Notes

## 🔧 Troubleshooting

**Slides not loading?**
- Ensure you're running from a web server, not opening the file directly
- Check that `node_modules/reveal.js` exists

**Syntax highlighting not working?**
- Verify the code language is specified: `<code class="python">`
- Check that the highlight plugin is loaded

**Speaker notes not showing?**
- Press 'S' to open speaker view
- Ensure popup blockers aren't blocking the new window

## 📚 Additional Resources

- [Reveal.js Documentation](https://revealjs.com/)
- [LangSmith Docs](https://docs.smith.langchain.com/)

## 🎓 For Your Audience

This presentation is designed for experienced AI/ML engineers who:
- Understand LLM fundamentals
- Are familiar with evaluation challenges
- Want practical, production-ready solutions
- Appreciate technical depth with balanced trade-off discussions

---

**Created:** November 26, 2025  
**Framework:** Reveal.js 4.x  
**Target Audience:** Senior AI/ML Engineers
# langsmith-demo
