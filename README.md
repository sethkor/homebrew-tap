# homebrew-tap

Homebrew and Scoop packages for these tools:

| Tool | What it is |
|---|---|
| [s3kor](https://github.com/sethkor/s3kor) | Fast S3 tools in Go: parallel multipart copy, sync, list and remove |
| [connect-backup](https://github.com/sethkor/connect-backup) | Back up and restore an Amazon Connect instance |

**Mac or Linux**, with [Homebrew](https://brew.sh/) (for connect-backup, change the name in both commands):

```
brew trust --cask sethkor/tap/s3kor
brew install --cask sethkor/tap/s3kor
```

**Windows**, with [Scoop](https://scoop.sh/): add the bucket once, then install either tool:

```
scoop bucket add sethkor https://github.com/sethkor/homebrew-tap
scoop install sethkor/s3kor
scoop install sethkor/connect-backup
```

The packages are written by each tool's release workflow; don't edit them by hand. Problems with a tool go to that
tool's own issues.
