# hc-mail

Tired of having to go to `mail.hackclub.com` every single time? Want to check your mail in your terminal?

This is the Rust CLI client for Hack Club Mail.

## Install
```sh
cargo install hc-mail
```

## Run
```sh
hc-mail
```

To log out and delete the saved API key:

```sh
hc-mail --logout
```

To save a color scheme:

```sh
hc-mail --set-theme red
```

Available built-in themes: `cyan`, `red`, `green`, `blue`, `purple`, `yellow`.

You can create an API key at `https://mail.hackclub.com/my/api_keys`.
