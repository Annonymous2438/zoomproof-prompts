# How to Create Professional Looking Websites with Claude Code

Every prompt from the Zoomproof video, in the order I used them.

▶ Watch the video: https://youtu.be/7RE2E7Vaz7s
🌐 The live site: https://abrar-ullah-portfolio.vercel.app

---

## Step 1 · Find references
On Pinterest, I picked one design for each part of my page (hero, recent work, about me, contact).

## Step 2 · Give Claude the references the right way
In Figma, I pasted the four references down the left side and wrote a numbered note next to each one:

1. I want the website to have a beautiful background image like this with the text on the top and in the middle and the image below with fade out effect to the top.
2. I want to have a moving trusted by / worked with companies brands below the hero section as you scroll. *(no picture for this one)*
3. Then below that I want a recent works section with cards floating, minimal design like the reference but just a heading in the middle top, and the cards moving from right to left, large from the sides and becoming small when coming to the middle, then again increasing size and moving to the left side.
4. Then I want an about me section matching this reference, minimal and clean.
5. I want a contact me section like this with a few things floating around, and a contact me section only with the email so the viewers don't have to work too much to contact me.

Then I took one screenshot of the whole board, and one of the font pairing I liked.

**In Claude (desktop app, Code tab), with the two screenshots attached:**
```
/design Build me a portfolio website using the following instructions in the image provided using this font pairing.
```

**Round 2 (with a screenshot of a text-only navbar I liked):**
```
I want you to give me image prompts for me to generate and I want an only text navbar like this one, clean and minimal.
The whole website needs to follow one color palette so the whole website feels like one professionally designed website. The website should have a similar calm, trustworthy, friendly and minimal feel like the hero section.
The website must not have any low quality mockups, only realistic assets that look real. Ask me anything.
```
My answers to Claude's questions: project images → Web / UI design · palette → "create the 3 color palettes on the side and show me, I will choose when I see" · navbar button → Contact · image generator → Google AI Studio.

**Images:** I pasted Claude's whole image-prompts file into Google AI Studio with agent mode on, told it to name every image like in the prompts, and downloaded them with the upscale option.

**Round 3:**
```
Use Sky and Meadow, and the images are in the images folder, use them. I don't have my own image, use any matching image from these folders.
Make the heading in the hero section a suitable size.
```

## Step 3 · Keep telling it what feels wrong
**Round 4:**
```
The sections have different background colors and I want the edges of each section to have a fade-like effect so the change in background is not very noticeable.
Then I want you to add a color to the CTA in the hero section matching the vibe, and the focus should be on Get in touch. Plus I want the text to have a subtle fade effect from the bottom to the top. The heading in the hero section feels too big, takes too much space and feels like there is too much going on. I want them a little lower, with simple clear text, not hype words. The headings should deliver the purpose of the section in as few words as possible to give the screen some breathing room.
```

**Round 5:**
```
I want the trusted by section to have slow motion, moving by its own slowly, and the recent work section to have motion too, moving from left to right by its own slowly, with large size at the sides becoming smaller as it comes near the middle, then increasing as it goes to the sides.
```

**Ship it:**
```
Now create a full website from the latest design and deploy it to my Vercel account.
```
