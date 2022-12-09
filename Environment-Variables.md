# `.env` Files
Environment variables should be placed in either of these `.env` files:
- `.env.local` - local env setup. this file is [.gitignored](https://github.com/tomerlichtash/mels-loop/blob/master/.gitignore#L31) and should not be committed.
- [`.env.development`](https://github.com/tomerlichtash/mels-loop/blob/master/.env.development) - minimal setup for dev env, comitted to project and contains no secrets.

# Variables

## `NEXT_PUBLIC_ML_DEBUG`
Used for blocking any public analytics from dev envs. Should be added in [`.env.development`](https://github.com/tomerlichtash/mels-loop/blob/master/.env.development) and set to `true`.

## `NEXT_PUBLIC_RECAPTCHA_KEY` (also: reCAPTCHA's `siteKey`)
Used for `Contact` form validation with reCAPTCHA. If you're setting up a dev env, either locally or in CI, you'll need a `siteKey` for running a local `Contact` page. Use these keys to bypass/mock `siteKey` (source: [*reCAPTCHA* - Frequently Asked Questions](https://developers.google.com/recaptcha/docs/faq#id-like-to-run-automated-tests-with-recaptcha.-what-should-i-do)):

```
NEXT_PUBLIC_RECAPTCHA_KEY='6LeIxAcTAAAAAJcZVRqyHh71UMIEGNQ_MXjiZKhI'
```

Should be added in [`.env.development`](https://github.com/tomerlichtash/mels-loop/blob/master/.env.development). For _actual_ keys, please contact project maintainers.

## `SENDGRID_API_KEY`
Used for `Contact` form send via [SendGrid](https://sendgrid.com/) service.

## `CLOUDINARY_CLOUD_NAME`
Used for all-around images fetching from [Cloudinary](https://cloudinary.com/).