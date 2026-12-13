# Our Pictures: sign-in page

The web page your phone opens when you connect the
[Our Pictures](https://github.com/joecarlyon/Our-Pictures) TV app to Google Photos.
It's published with GitHub Pages at:

**https://joecarlyon.github.io/our-pictures-signin/**

That exact address (with the trailing `/`) is the **Authorized redirect URI** of the
app's Google OAuth client.

## Why it exists

Google's "type a code on your phone" sign-in for TVs doesn't allow the Google
Photos picker permission, and a TV app can't receive connections from your phone.
So the sign-in goes like this:

1. The TV shows a QR code. It opens this page, which sends your phone to Google's
   normal sign-in.
2. Google sends your phone back here with a one-time code.
3. This page posts that code to a random, single-use topic on
   [ntfy.sh](https://ntfy.sh), a free public message relay. The TV is checking that
   topic and picks the code up.
4. The TV trades the code for access with Google.

## Why that's safe

- The page holds no secrets. Your password goes only to Google.
- The one-time code can only be redeemed with two things that never leave the TV:
  the PKCE verifier (made fresh for each sign-in) and the OAuth client secret.
  Anyone who saw the code on ntfy.sh couldn't use it.
- The code expires within minutes and works only once.
- The page removes the code from your phone's address bar and history.

The page is a single `index.html` with no build step and nothing loaded from other sites.
