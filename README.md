# Kinde Hosted UI Kit

This folder is a starter kit for making Kinde's hosted authentication pages feel close to Moot's app styling.

## What this does

- Keeps `/sign-in` and `/sign-up` in this app as the branded first step.
- Gives you a CSS file you can adapt for Kinde's hosted pages so the redirect feels much more seamless.

## Files

- `theme.css`: Moot brand colors, typography, form inputs, buttons, and card styling for Kinde-hosted pages.

## How to use it in Kinde

1. In Kinde, open your business design or custom pages settings.
2. Use Kinde's custom code or connected GitHub repository feature for hosted auth pages.
3. Copy the styles from `theme.css` into your Kinde custom page stylesheet or import them from your connected repo.
4. Apply the same copy tone used in this app's `/sign-in` and `/sign-up` pages.

## Docs

- Custom authentication pages: https://docs.kinde.com/authenticate/custom-configurations/custom-authentication-pages/
- Prepopulate sign-in identity: https://docs.kinde.com/authenticate/custom-configurations/prepopulate-identity-sign-in/
- Customize with CSS/HTML: https://docs.kinde.com/design/customize-with-code/customize-with-css-html/
- Custom styling per application: https://docs.kinde.com/design/customize-with-code/custom-styling-per-application/

## Notes

- The actual credential verification still happens inside Kinde's secure auth flow.
- If you want the Kinde hosted page to target only this app, use Kinde's per-application styling support and your app's client ID.
