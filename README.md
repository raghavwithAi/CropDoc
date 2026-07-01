# CropDoc — Deploy Guide

This app lets anyone open the link, take a photo of a crop leaf, and get an
instant disease diagnosis with treatment advice — read aloud in their language.
No visitor ever needs to enter an API key. You add your Gemini key ONCE in
Netlify's dashboard (not in the code), and it works for everyone who visits.

## Why it's set up this way
Your Gemini API key is never visible to visitors, never in the page source,
and never downloadable. It lives only on Netlify's servers as an
"environment variable" and is used by a small server-side function
(netlify/functions/diagnose.js) that the app calls instead of calling
Google directly.

## Steps to deploy

1. Get a free Gemini API key (if you don't have one):
   Go to https://aistudio.google.com/apikey and create one. No credit card needed.

2. Create a free Netlify account at https://netlify.com if you don't have one.

3. Deploy this folder:
   - Easiest way: go to https://app.netlify.com/drop and drag this entire
     folder (the one containing index.html, netlify.toml, and the
     netlify/functions folder) onto the page.
   - Netlify will give you a live URL immediately (something like
     random-name-123.netlify.app). You can rename it later in Site settings.

4. Add your API key as an environment variable (this is the important step):
   - In Netlify, go to: Site settings → Environment variables → Add a variable
   - Key:   GEMINI_API_KEY
   - Value: (paste your actual Gemini API key here)
   - Save, then go to "Deploys" and click "Trigger deploy" → "Deploy site"
     once, so the function picks up the new variable.

5. Done. Visit your live URL — camera opens immediately, no key prompt,
   works for anyone who opens the link.

## If you want to transfer full ownership to someone else
Netlify → Site settings → General → "Transfer this site" lets you move the
entire site (including the safely-hidden environment variable) to another
Netlify account. The new owner won't need to touch the API key again either.

## A note on usage limits
Gemini's free tier has a daily request limit. Since everyone visiting the
site uses the same key, heavy traffic could hit that limit. For a hackathon
demo or sharing with friends, this is not a concern. If it ever gets shared
very widely, you'd want to either upgrade the Gemini plan or add basic rate
limiting to the function.
