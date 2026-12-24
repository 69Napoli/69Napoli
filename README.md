<a href="https://www.infoseckit.com"><img src="assets/banner.png" alt="InfoSecKit. Something looks suspicious? Find out what it does. 50+ free security tools." width="100%"></a>

I'm Napoli, and I build **[InfoSecKit](https://www.infoseckit.com)**: 50+ free tools for looking into suspicious files, links, commands and packages. No account, nothing to install. It was called YARA.X until December 2026.

### Try it

| You have | Use |
|---|---|
| A Windows program you don't trust | [Static Sandbox](https://www.infoseckit.com/sandbox) |
| An npm, PyPI or VS Code package | [Package Analyzer](https://www.infoseckit.com/package) |
| A browser extension | [Extension Analyzer](https://www.infoseckit.com/extension) |
| A command line you don't understand | [Command Explainer](https://www.infoseckit.com/cmdexplain) |
| A company domain to check for stolen logins | [Domain Exposure](https://www.infoseckit.com/exposure) |
| Your own scripts and tools | [Free API](https://www.infoseckit.com/developers) |

### Open source: [package-check](https://github.com/69Napoli/package-check)

The package engine from InfoSecKit as a GitHub Action. It checks the npm packages in your lockfile on every pull request, before anyone installs them.

```yaml
- uses: actions/checkout@v7
- uses: 69Napoli/package-check@v1
```

### Tested on real malware, misses included

I test the detection on malware that wasn't used to write the rules, and publish what it misses too.

- [1,064 malicious packages](https://www.infoseckit.com/blog/testing-package-scanner-malicious-npm-pypi-vscode): 71% caught on npm, 81% on PyPI, only 35% of the VS Code extensions.
- [All articles](https://www.infoseckit.com/blog)

---

Based in Belgium. Also developer at GV Productions, and open to freelance security and web work: [69napoli.dev](https://69napoli.dev)
