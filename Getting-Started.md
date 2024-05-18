# Getting Started with W.I.L.L.Y
Welcome to W.I.L.L.Y (**W**ebRTC **I**nteractive **L**ive **L**ayer **Y**ard), an Electron app that allows you to share your screen and collaborate in real-time through an interactive drawing canvas. This guide will help you get started with installing and setting up W.I.L.L.Y on macOS.

**Version: 0.3.2**

## Table of Contents
- [Downloading the Application](#downloading-the-application)
- [Preparing the Application](#preparing-the-application)
- [Running the Application](#running-the-application)
- [Common Issues](#common-issues)
- [Contact and Support](#contact-and-support)

## Downloading the Application
1. Visit the [Releases](https://github.com/Brackstonian/W.I.L.L.Y/releases) page of the W.I.L.L.Y repository.
2. Download the latest release for macOS.

## Preparing the Application
Due to macOS security features, you might encounter a warning stating that the application is damaged and can't be opened. This is a common message for apps downloaded outside of the Mac App Store. To bypass this issue:

1. Open the Terminal application.
2. Execute the following command:
   ```sh
   xattr -c /Applications/W.I.L.L.Y.app
