# 🐧 Deployment
## ☑️ Prerequisites
* A server or a 24-h running computer.
* A QQ account.
* A pair of hands and a clever mind.

## 🚩 Steps
1. Go to [the release page of go-cqhttp](https://github.com/Mrs4s/go-cqhttp/releases) and download the release that matches your system.
2. Move it to a convenient place and untar it if necessary.
3. Execute the executable and choose `ws-reverse`/`反向WS`.
4. Edit the generated `config.yml`.
    1. Modify `account/uin` to your QQ account.
    2. Modify `message/post-format` to `array`. (Recommended)
    3. Modify `servers/ws-reverse/universal` to `ws://127.0.0.1:PORT/ws/`, where `PORT` refers to a free port.
5. Execute the executable again and login via scanning the qrcode.
6. Send a message to the account and if you see it on your terminal, go on to the next step, or you should check what's wrong.
7. Hit `Ctrl+C` to stop it and use `screen` or whatever to keep it running on the background.
8. Modify `PORT` and `SUPER-USER` at `config_override.json` to the given port and the admin account of your bot.
9. Install necessary dependencies and execute `python bot.py` (you may also want to use `screen` or whatsoever to keep it running).
