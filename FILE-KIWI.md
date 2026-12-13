# 🚀 Automated Upload to file.kiwi with GitHub Actions

**Securely upload files to [file.kiwi](https://file.kiwi) — the fastest E2E encrypted file sharing service — directly from GitHub Actions.**

Get instant shareable links with end-to-end encryption (zero-knowledge). No file size limits. Perfect for CI/CD pipelines, release assets, backups, or large file distribution.
 <!-- Replace with actual image if needed -->

## ✨ Features

- **Full E2E Encryption**: Client-side AES-128-GCM encryption (RFC 8188). The server never sees your plaintext files.
- **Automated Uploads**: Trigger via workflow dispatch or on push/tag/release.
- **Support for Large Files**: No artificial size limits (limited only by your runner).
- **aria2c Integration**: Test downloads using high-speed multi-connection aria2c.
- **Easy Sharing**: Get a direct `https://file.kiwi/XXXX#secretkey` link instantly.
- **Custom Titles**: Set meaningful titles for your WebFolders.

## 📋 Requirements

- A GitHub repository with the files you want to upload.
- Node.js (handled automatically in the workflow).

## 🛠️ Setup

1. Create the workflow file: `.github/workflows/upload-to-filekiwi.yml`
2. Copy the content below into it.
3. Commit and push.
4. Go to **Actions** → "Upload to file.kiwi" → **Run workflow**.

> **Note**: The `@file-kiwi/node` action handles encryption, WebFolder creation, and chunked uploads automatically.

## 📖 How It Works

1. **Checkout** your repository files.
2. **Node.js + @file-kiwi/node** creates a WebFolder with client-side encryption.
3. You receive a secure link containing the decryption key in the URL fragment (`#secretkey`).
4. **aria2c** tests multi-threaded download speed (optional but recommended).

The recipient opens the link in any browser — decryption happens locally.

## 🔧 Customization Options

- **Multiple files**: Use glob patterns like `dist/**` or `*.zip`.
- **Scheduled uploads**: Add `schedule` trigger.
- **On release**: Trigger on `release` event.
- **Environment variables**: Store custom defaults using GitHub Secrets/Variables.

## 📊 Benefits of file.kiwi + GitHub Actions

- **Privacy-first**: True end-to-end encryption.
- **Blazing fast**: Links ready in seconds, even for large files.
- **No account needed**.
- **High-speed downloads** with aria2c, IDM, or any downloader.
- **Automation**: Perfect for DevOps, backups, and release pipelines.

## 🧪 Manual Testing (Local)

```bash
# Quick upload from terminal
npx @file-kiwi/node --title "My Project Build" ./myfile.zip

# Or install globally
npm install -g @file-kiwi/node
filekiwi myfile.zip
```

## 📚 Useful Links

- [file.kiwi Official Site](https://file.kiwi)
- [API Documentation](https://file.kiwi/api)
- [@file-kiwi/node on GitHub](https://github.com/file-kiwi/node)
- [aria2c Documentation](https://aria2.github.io)

---

**Made for secure, automated, and lightning-fast file sharing.**

Star this repo if it helps you! ⭐  
Questions or improvements? Open an issue.

*Keywords: file.kiwi github actions, automated encrypted upload, large file sharing ci/cd, aria2c file.kiwi download*

