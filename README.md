# School Questionnaire Prank 📋✨

A fun prank web app that looks like a legitimate school survey but captures a selfie and sends it to your email!

## Features ✨

- 🎓 Realistic-looking school questionnaire interface
- 📸 Camera capture functionality for selfies
- 📧 Automatic email delivery to your inbox
- 💫 Clean, modern UI with smooth animations
- 📱 Mobile responsive design
- 🔄 Retake photo option

## Setup Instructions 🚀

### Step 1: Deploy to GitHub Pages

1. Create a new GitHub repository named `your-username.github.io` (or any name)
2. Clone it locally
3. Copy the `index.html` file to the repository
4. Push to GitHub:
   ```bash
   git add .
   git commit -m "Add school questionnaire prank"
   git push
   ```

### Step 2: Enable GitHub Pages

1. Go to your repository settings
2. Scroll to "Pages" section
3. Set source to "main" branch
4. Your site will be available at `https://your-username.github.io`

### Step 3: Set Up EmailJS (Already Configured! ✓)

The app is already configured with EmailJS. It will send emails to `jaekengalea24@gmail.com`

**To verify emails are received:**
1. Check your email spam/promotions folder if not in inbox
2. The email will contain:
   - Their quiz answers
   - The selfie photo
   - Timestamp of submission

### Step 4: Share the Link! 🎉

Share your deployed URL with friends. For example:
- `https://your-username.github.io`
- Or use a URL shortener like bit.ly to make it less obvious

## How It Works 🕵️

1. Friend clicks the link and sees a school survey
2. They answer 3 quiz questions
3. System asks for "verification" and requests camera access
4. They take a selfie (thinking it's part of verification)
5. Photo is sent to your email with their answers
6. They see a "thank you" message

## Customization 🎨

You can edit `index.html` to customize:
- Quiz questions (search for `question-text`)
- Email recipient (search for `jaekengalea24@gmail.com`)
- Survey title and description
- Colors and styling in the `<style>` section

## Important Notes ⚠️

- Users will see a browser permission request for camera access
- They can deny it, but the app encourages them to accept
- The email will be sent from EmailJS (not your actual email account)
- Free tier may have rate limits (~200 emails/day)

## File Structure 📁

```
your-repository/
├── index.html (main app - all code in one file)
└── README.md (this file)
```

## Troubleshooting 🔧

**Photos not arriving?**
- Check spam/promotions folder
- Verify email in EmailJS console

**Camera not working?**
- Browser may block camera on http (only works on https or localhost)
- Try a different browser
- Check camera permissions in OS settings

**Quiz not submitting?**
- Make sure all questions are answered
- Check browser console for errors (F12 > Console)

## Disclaimer ⚠️

This is a prank tool meant for lighthearted fun with friends. Use responsibly and respect people's privacy and consent!

---

**Made with ❤️ and mischief** 😄
