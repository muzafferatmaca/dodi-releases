# Dodi

**Step away. Your Mac keeps working.**

![Dodi's cover screen](preview.png)

Dodi is a small macOS menu-bar app for people who leave AI agents (Claude Code, Codex) running. One key press:

- **Hides the screen.** Every display is covered, so nobody sees what you are working on.
- **Locks the keyboard and mouse.** Nobody at your desk can disturb the work. Input from your agents and automations still goes through.
- **Keeps the Mac awake.** Long jobs, builds and remote connections do not drop.
- **Mutes sound** while you are away.
- **Lets you back in with Touch ID** or your Mac password. macOS checks it; Dodi never sees it.

It can also show what your agents are doing in the notch, how much of your plan's limits is left, and keep what you copy on a small shelf. Those are off until you turn them on.

A privacy cover, not a macOS lock. Keep your MacBook's lid open.

## Install

Requires macOS 13 or later, Apple Silicon or Intel.

1. Download the newest `Dodi-<version>.dmg` from **[Releases](https://github.com/muzafferatmaca/dodi-releases/releases/latest)**.
2. Open it and drag **Dodi** to **Applications**.
3. Open Dodi. macOS says it cannot verify the developer: click **Done**.
4. Open **System Settings → Privacy & Security**, scroll to the bottom, click **Open Anyway** next to Dodi and confirm with your password.
5. Dodi lives in the menu bar. Allow the Accessibility permission when asked; it is what lets Dodi lock the keyboard and mouse.

Dodi is free and not notarized by Apple, so step 3 and 4 are needed once. In Terminal the same is:

```bash
xattr -dr com.apple.quarantine /Applications/Dodi.app
```

### Kurulum (Türkçe)

1. **[Releases](https://github.com/muzafferatmaca/dodi-releases/releases/latest)** sayfasından en son `Dodi-<sürüm>.dmg` dosyasını indir.
2. Aç ve **Dodi**'yi **Uygulamalar** klasörüne sürükle.
3. Dodi'yi aç. macOS geliştiricinin doğrulanamadığını söyler: **Bitti**'ye bas.
4. **Sistem Ayarları → Gizlilik ve Güvenlik**'i aç, en alta kaydır, Dodi'nin yanındaki **Yine de Aç**'a bas ve parolanla onayla.
5. Dodi menü çubuğunda çalışır. İstendiğinde Erişilebilirlik iznini ver.

## Updates

Once a day, and when you open its panel (at most every half hour), Dodi reads [`update.json`](update.json) from this repository. When a newer version is there, the panel offers it; **Update** downloads the disk image, checks it and restarts Dodi.

- The file and every disk image are signed with the developer's key (Ed25519). Dodi installs nothing that does not carry that signature, wherever it came from.
- Nothing about you or your Mac is sent: it is a plain download of a public file.
- A release can name the oldest version that is still supported. An older Dodi then asks to be updated before it is used again.

## Privacy

Dodi has no account, no analytics and no server. By itself it connects only for the update check above. Two features that are off until you turn them on also connect:

- **Weather** asks [Open-Meteo](https://open-meteo.com) for the place you chose: its rounded coordinates, or the city name while you search. If you use your location, it is rounded to about 10 km first.
- **Outage news** reads the public status pages of Claude and OpenAI (`status.claude.com`, `status.openai.com`) while an agent is working.

Neither sends an account, a key or a cookie. Like any website, these services and GitHub see the IP address a request comes from.

Reading your plan's limits is done by your own installed `claude` and `codex` tools, with their own sign-in; Dodi reads no token, cookie or password. Message text, prompts and tool output are never read or stored.

If you turn on answering agents from the notch, Dodi reads what the card has to show you: the command or file change waiting for permission, the plan or the question. It is kept in memory only and dropped once you answer.

## Remove

Quit Dodi from its panel, move `/Applications/Dodi.app` to the Trash, then remove Dodi from the Accessibility list in System Settings.

---

Claude and Codex are trademarks of their owners. Dodi is an independent tool and is not affiliated with or endorsed by Anthropic or OpenAI.
