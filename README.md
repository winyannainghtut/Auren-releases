# AUREN downloads

AUREN is a small Windows app that copies stock and option trades from a Tiger Brokers Singapore account into an Excel
workbook, and keeps it up to date. It can only look at an account. It cannot buy, sell or move money.

This page is only for downloading the app. The source code is not published here.

## Get it

1. Open [Releases](https://github.com/winyannainghtut/Auren-releases/releases) and download `Auren.exe` from the newest one.
2. Make a folder for it, such as `Documents\AUREN`, and put `Auren.exe` in it.
3. Double-click it. **Try Demo** uses made-up trades and needs no account.

You need Windows 10 or 11, and Excel for the workbook.

## New versions

From version 0.2.0 on, AUREN tells you when there is a new version and shows what changed. Choose **Update now**, and it does the
rest. You need no GitHub account. It installs only versions that were signed by the developer, which is what `update.json` is for.

To move from an older version, choose **Exit** from AUREN's menu near the clock and replace only `Auren.exe`. Your trades, notes and
workbook stay as they are.

## Check your download

Each release lists the SHA-256 of `Auren.exe`. To compare it, open PowerShell in the folder and run:

```powershell
Get-FileHash Auren.exe
```

If the two differ, delete the file. Windows may warn you, because the app has no code-signing certificate yet.

The "Source code" files that GitHub adds to every release hold only this page.
