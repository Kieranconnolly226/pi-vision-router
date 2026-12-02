# 👁️ pi-vision-router - Give Your Text AI Real Eyes

[![Download pi-vision-router](https://img.shields.io/badge/Download-pi--vision--router-blueviolet?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kieranconnolly226/pi-vision-router)

## 🌟 What Is pi-vision-router?

pi-vision-router is a small add-on that gives a text-only AI model the ability to see. Normally, a text-only model can read words but cannot look at a picture, a screenshot, or a scanned document. This tool changes that by handing the model a set of simple "vision tools" it can use whenever a picture shows up.

Think of it like giving a friend who can read but cannot look a pair of glasses and a polite assistant standing next to them. When you share an image, the assistant describes what is in it, reads any text out loud, and passes that information back to your AI so it can answer your question properly.

The whole thing runs on a free, keyless model chain. That means no sign-up forms, no credit card, no API keys to copy and paste, and no monthly bill. You point it at an image, it does the rest.

This project is a port of dsh-vision-router to the Pi extension runtime, so if you have used the original before, everything here will feel familiar.

## ✨ What You Can Do With It

- **Read text from screenshots.** Grab a screenshot of an error message, a receipt, a menu, or a webpage and ask your AI what it says.
- **Understand photos.** Share a picture of a whiteboard, a diagram, a handwritten note, or a product label and ask questions about it.
- **Pull text out of documents.** Turn scanned pages and image-only PDFs into text you can search, copy, and edit.
- **Compare images.** Ask what changed between two screenshots, or which of two charts shows a higher number.
- **Describe things for you.** Get a plain-language description of any picture when you cannot see it clearly yourself.
- **Work without accounts.** No keys, no logins, no subscriptions. It just runs.

## 🧰 How It Works, In Plain Language

Your text-only AI model has a conversation with you. When it needs to know something about an image, it asks for help. pi-vision-router steps in, sends the image through a chain of free vision services, and returns a written answer: a description, the text it found, or a direct response to a question.

If one service in the chain is busy or unavailable, the router simply moves to the next one. You do not have to configure anything or pick a provider yourself. That is what "keyless model chain" means in practice: it works quietly in the background so you can keep working.

## 💻 What You Need Before You Start

- A Windows computer running Windows 10 or Windows 11.
- A stable internet connection, since the vision services live online.
- A Pi coding agent or Pi extension host already set up on your machine. If you do not have one yet, set that up first, then come back to this page.
- Roughly 100 MB of free disk space for the files and any temporary images.
- No special hardware, no graphics card, and no developer tools required.

## 📥 Download and Setup

Visit this link to download the application:

[![Download pi-vision-router](https://img.shields.io/badge/Get%20pi--vision--router-orange?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kieranconnolly226/pi-vision-router)

Once you are on that page, look on the right-hand side for the green button labelled **Code** and choose **Download ZIP**. A file will land in your Downloads folder.

Next, right-click that downloaded file and choose **Extract All**. Windows will ask where to put the files; the default folder is fine. Click **Extract**.

Open the extracted folder. Inside you will find the project files, including a README and the extension folder named `pi-vision-router`. Copy that folder into the extensions directory used by your Pi setup. If you are unsure where that is, check the documentation that came with your Pi installation; it is usually a folder called `extensions` inside your Pi home directory.

Restart your Pi agent so it notices the new folder. That is the entire setup. There is nothing to compile, nothing to register, and nothing to pay for.

## 🚀 Your First Run, Step by Step

1. Start your Pi agent as you normally would.
2. Confirm the extension loaded by asking your AI a simple question, such as "are your vision tools available?" A friendly confirmation means you are ready.
3. Take a screenshot. Press the **Windows key + Shift + S** together, drag a box around anything on your screen, and the image is copied to your clipboard.
4. Save that screenshot somewhere easy to find, for example your Desktop, and give it a simple name like `test.png`.
5. In your chat, mention the file and ask a question. Something like: "What text is in test.png?"
6. Watch the reply. Within a few seconds you should get the words that were on your screen, read back to you perfectly.

If that worked, you have successfully given a text-only model eyes.

## 🖼️ Everyday Uses Worth Trying

**Sorting out a confusing error box.** Screenshot the error and ask what it means and how to fix it. The router reads every line, including the small grey text most people miss.

**Digitising a paper form.** Photograph a printed page with your phone, move the photo to your PC, and ask the AI to type out the contents so you can paste them into a document.

**Understanding a chart in an article.** Screenshot a graph and ask which category grew the fastest. The AI reads the labels and values from the image.

**Checking a handwritten shopping list.** Photograph it and ask for a clean, typed version you can send to someone.

**Reading a foreign-language sign.** Share the photo and ask for a translation and a short explanation.

## 🔧 Troubleshooting Common Problems

**The AI says it cannot see images.** The extension probably did not load. Close your Pi agent completely, reopen it, and try again. Double-check that the folder you copied is named exactly `pi-vision-router` and sits directly inside your extensions folder, not inside another nested folder.

**Replies take a long time.** The free service chain occasionally gets busy. Wait thirty seconds and ask again. Shorter, smaller images are processed much faster than giant screenshots.

**The text it reads back looks wrong.** Try a sharper image. Blurry photos and heavily compressed screenshots confuse any reader, human or machine. Zoom in on the part that matters before taking the screenshot.

**Nothing happens at all.** Check your internet connection by opening any website. Also confirm your Pi agent itself is working by asking it a question with no image attached.

**Windows blocks the extracted files.** Right-click the ZIP file before extracting, choose **Properties**, tick **Unblock** at the bottom, then extract again.

## 🔒 Privacy and Safety

Images you send are passed to free public vision services in order to be read. Do not share screenshots that contain passwords, banking details, medical records, or anything else you would not want a stranger to see. Crop sensitive areas out before sending. The router itself stores nothing permanently; temporary files are cleaned up as part of normal operation.

## ❓ Frequently Asked Questions

**Do I need an API key?** No. The model chain is keyless by design.

**Is it really free?** Yes. There is no account, no trial period, and no payment step anywhere.

**Will it work with any text-only model?** It is built for the Pi extension runtime and works with text-only Pi models that can call tools.

**Can I use it on a Mac or Linux machine?** These instructions cover Windows. The underlying files are plain TypeScript and are not tied to one operating system, but this guide walks through the Windows path only.

**Do I need to update it?** Occasionally, yes. Visit the download link again and replace your existing folder with the newer one.

**What if I break something?** Delete the `pi-vision-router` folder from your extensions directory. Your Pi setup returns to exactly how it was before.

Keywords: ai-agent, llm, multimodal, ocr, pi, pi-coding-agent, pi-extension, screenshot, typescript, vision