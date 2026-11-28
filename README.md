# StackLabs Team Form

A 3D, animated team-info form for the StackLabs DCIT323 final project group. It's built with Three.js and GSAP.

**Live form:** https://maxorleans55.github.io/StackLabs-Jot-form/

Answers, including each member's photo, are posted straight to the StackLabs Jotform (form ID `263314984660059`), so every submission lands in the Jotform inbox.

## What it collects
1. **You:** full name, student ID, email, phone/WhatsApp, profile photo (JPG/PNG/WEBP, max 5 MB)
2. **GitHub:** username, email linked to GitHub, whether Git `user.email` is set
3. **Skills:** comfort with each tool in the stack, plus up to 2 preferred work areas
4. **Project:** project idea, group-leader interest, weekly hours
5. **Confirm:** the course's commit and pull-request minimums

## Run locally
It's a single static file. Open `index.html` in a browser, or serve it:
```bash
npx serve .
```
Three.js and GSAP load from cdnjs, so you need an internet connection.
