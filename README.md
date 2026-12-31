# Happy-New-Year
New Year Post card for the loved ones, Through Github public repo link, encrypted with passcode (never upload passcode). 

# New Year page maker

Make a passcode-locked New Year greeting with a countdown, fireworks, a message and up to two photos.

## 1. Make your page
1. Download `new-year-page-maker.html` and open it in Chrome or Safari (not in a chat or file preview).
2. Enter your partner's name, your name, your message and the opening time with their UTC offset (Malaysia `+08:00`, India `+05:30`).
3. Add up to two photos with comments. Use only photos your partner would be happy to have online.
4. Choose a passcode of at least 8 characters.
5. Tap **Download my page**. If nothing saves, tap **Tap here to save index.html**.

## 2. Publish your page on GitHub
1. Sign in at github.com, tap **+**, then **New repository**.
2. Name it (for example `new-year-wish`), choose **Public** and create it.
3. Click **uploading an existing file**, add your `index.html` (exactly that name) and **Commit changes**.
4. Open **Settings > Pages**. Set Source to **Deploy from a branch**, choose **main** and **/(root)**, then **Save**.
5. Wait 2 to 5 minutes. Your link is `https://YOUR-USERNAME.github.io/new-year-wish/`

## 3. Optional: a link to the maker itself
Friends can then use it without downloading anything.
1. Create another public repository named `page-maker`.
2. Rename `new-year-page-maker.html` to `index.html`, upload it and commit.
3. Turn on Pages as above.
4. Share `https://YOUR-USERNAME.github.io/page-maker/`

## 4. Test, then send
- Open your link in a private window and type your passcode, a space, then `test`.
- Check the message and photos.
- Send the link, and the passcode in a separate message.

## Good to know
- **Update:** make a new `index.html` and upload it to the same repository. The link stays the same.
- **404 error:** wait a few minutes and check `index.html` is not inside a folder.
- **Privacy:** the message and photos are encrypted, but the recipient's name and opening time are not. Anyone with the passcode can read everything, and a weak passcode can be guessed.
- **Timer:** it follows the viewer's device clock, so it is a surprise feature, not strict security.
- Upload only the generated `index.html`, never your original photos.
