<a href="https://www.yara-x.com"><img src="assets/banner.png" alt="YARA.X. Something looks suspicious? Find out what it does. 50+ free security tools." width="100%"></a>

I'm Napoli, and I build **[YARA.X](https://www.yara-x.com)**: 50+ free tools for looking into suspicious files, links, commands and packages. No account, nothing to install.

### Try it

| You have | Use |
|---|---|
| A Windows program you don't trust | [Static Sandbox](https://www.yara-x.com/sandbox) |
| An npm, PyPI or VS Code package | [Package Analyzer](https://www.yara-x.com/package) |
| A browser extension | [Extension Analyzer](https://www.yara-x.com/extension) |
| A command line you don't understand | [Command Explainer](https://www.yara-x.com/cmdexplain) |
| A company domain to check for stolen logins | [Domain Exposure](https://www.yara-x.com/exposure) |
| Your own scripts and tools | [Free API](https://www.yara-x.com/developers) |

### Open source: [package-check](https://github.com/69Napoli/package-check)

The package engine from YARA.X as a GitHub Action. It checks the npm packages in your lockfile on every pull request, before anyone installs them.

```yaml
- uses: actions/checkout@v7
- uses: 69Napoli/package-check@v1
```

### Tested on real malware, misses included

I test the detection on malware that wasn't used to write the rules, and publish what it misses too.

- [1,064 malicious packages](https://www.yara-x.com/blog/testing-package-scanner-malicious-npm-pypi-vscode): 71% caught on npm, 81% on PyPI, only 35% of the VS Code extensions.
- [All articles](https://www.yara-x.com/blog)

---

Based in Belgium. Also developer at GV Productions, and open to freelance security and web work: [69napoli.dev](https://69napoli.dev)
