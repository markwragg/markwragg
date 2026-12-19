# 👋 Hi, I'm Mark

```powershell
PS> Get-Engineer -Name 'Mark Wragg' | Format-List

Location : Hampshire, UK
Likes    : PowerShell, Pester, Automation, Security
Building : AzureCAF, Bylaw, ModuleManager
Writing  : https://wragg.io
```

I'm a cloud, automation and security engineer. I like making repetitive tasks automatic, and PowerShell is usually how I do it.

Most of what's here started out as a personal or professional problem I needed to solve, and I thought the solution might be useful to other people too. Some of it is practical, some of it exists purely because it was fun to build (such as my [XKCD module](https://github.com/markwragg/PowerShell-XKCD)).

## 🔨 What I'm working on

- [awesome-powershell-modules](https://github.com/markwragg/awesome-powershell-modules) - a curated list of PowerShell modules worth knowing about
- [AzureCAF](https://github.com/markwragg/PowerShell-AzureCAF) - a module that generates Azure resource names following the Cloud Adoption Framework naming recommendations
- [Bylaw](https://github.com/markwragg/PowerShell-Bylaw) - a module that gives Azure Policy authors a Pester-style DSL for writing policy definitions
- [ModuleManager](https://github.com/markwragg/PowerShell-ModuleManager) - a module for seeing, updating and cleaning up your installed PowerShell modules, with an interactive terminal UI

## 📦 Things I've built

I currently maintain 20 modules on the [PowerShell Gallery](https://www.powershellgallery.com/profiles/markwragg), which have been downloaded over <!--DOWNLOADS-->2.1 million<!--/DOWNLOADS--> times between them. A few favourites:

<!--MODULES-->
| Module | What it does | Latest Version | Downloads |
| --- | --- | --- | --- |
| [Subnet](https://github.com/markwragg/PowerShell-Subnet#readme) | Network subnet calculations | [![PowerShell Gallery Version](https://img.shields.io/powershellgallery/v/Subnet?label=PS%20Gallery)](https://www.powershellgallery.com/packages/Subnet) | [![Downloads](https://img.shields.io/powershellgallery/dt/Subnet?color=D3D3D3)](https://www.powershellgallery.com/packages/Subnet) |
| [Influx](https://github.com/markwragg/PowerShell-Influx#readme) | Send metrics to InfluxDB | [![PowerShell Gallery Version](https://img.shields.io/powershellgallery/v/Influx?label=PS%20Gallery)](https://www.powershellgallery.com/packages/Influx) | [![Downloads](https://img.shields.io/powershellgallery/dt/Influx?color=D3D3D3)](https://www.powershellgallery.com/packages/Influx) |
| [Watch](https://github.com/markwragg/PowerShell-Watch#readme) | Re-run a scriptblock until its output changes | [![PowerShell Gallery Version](https://img.shields.io/powershellgallery/v/Watch?label=PS%20Gallery)](https://www.powershellgallery.com/packages/Watch) | [![Downloads](https://img.shields.io/powershellgallery/dt/Watch?color=D3D3D3)](https://www.powershellgallery.com/packages/Watch) |
| [HashCopy](https://github.com/markwragg/PowerShell-HashCopy#readme) | Copy only the files that have actually changed | [![PowerShell Gallery Version](https://img.shields.io/powershellgallery/v/HashCopy?label=PS%20Gallery)](https://www.powershellgallery.com/packages/HashCopy) | [![Downloads](https://img.shields.io/powershellgallery/dt/HashCopy?color=D3D3D3)](https://www.powershellgallery.com/packages/HashCopy) |
| [Lumos](https://github.com/markwragg/PowerShell-Lumos#readme) | Switch your OS between light and dark themes at sunrise and sunset | [![PowerShell Gallery Version](https://img.shields.io/powershellgallery/v/Lumos?label=PS%20Gallery)](https://www.powershellgallery.com/packages/Lumos) | [![Downloads](https://img.shields.io/powershellgallery/dt/Lumos?color=D3D3D3)](https://www.powershellgallery.com/packages/Lumos) |
| [AzCostTools](https://github.com/markwragg/PowerShell-AzCostTools#readme) | See where your Azure money is going | [![PowerShell Gallery Version](https://img.shields.io/powershellgallery/v/AzCostTools?label=PS%20Gallery)](https://www.powershellgallery.com/packages/AzCostTools) | [![Downloads](https://img.shields.io/powershellgallery/dt/AzCostTools?color=D3D3D3)](https://www.powershellgallery.com/packages/AzCostTools) |
<!--/MODULES-->

## ✍️ Latest from the blog

<!--POSTS-->
- [Following Microsoft’s ‘Build policies to enforce compliance’ Azure Policy tutorial with Bylaw](https://wragg.io/following-the-azure-policy-tutorial-with-bylaw/)
- [Getting started with Bylaw: A PowerShell DSL for authoring Azure Policy](https://wragg.io/getting-started-with-bylaw-for-azure-policy/)
- [Introducing Bylaw: a PowerShell DSL for Azure Policy](https://wragg.io/bylaw-a-powershell-dsl-for-azure-policy/)
<!--/POSTS-->

More at [wragg.io](https://wragg.io).

## 🎤 Talks and other bits

<table>
<tr>
<td width="33%" valign="top">

[![Pester testing](https://img.youtube.com/vi/BbOiQCgDDR8/hqdefault.jpg)](https://www.youtube.com/watch?v=BbOiQCgDDR8&list=PLgo0gr9mVOSkod-MZ1XLBzuuytdq7XY3P&index=2)

*PSDay.UK: Mastering PowerShell Testing with Pester*

</td>
<td width="33%" valign="top">

[![Monitoring with InfluxDB and Grafana](https://img.youtube.com/vi/V7PYt9tWFw8/hqdefault.jpg)](https://www.youtube.com/watch?v=V7PYt9tWFw8&list=PLgo0gr9mVOSkod-MZ1XLBzuuytdq7XY3P&index=3)

*PSDay.UK: Measure all the things with Influx, Grafana and PowerShell*

</td>
<td width="33%" valign="top">

[![Automate build/testing/deploy of PowerShell with Azure DevOps](https://img.youtube.com/vi/x5LXjIPEflU/hqdefault.jpg)](https://www.youtube.com/watch?v=x5LXjIPEflU)

*PSConf.eu MiniCon: Automate build / testing / deploy of PowerShell with Azure DevOps*

</td>
</tr>
</table>

- 🎙️ I was a guest on [The PowerShell Podcast](https://powershellpodcast.podbean.com/e/cloud-chronicles-mark-wraggs-journey-in-devops/)
- 📖 I wrote chapters for The PowerShell Conference Book, [volume 1](https://leanpub.com/powershell-conference-book) and [volume 2](https://leanpub.com/psconfbook2)

## 💬 Get in touch

Found a bug, got an idea, or just want to talk? Open an issue on the relevant repo, or find me on [LinkedIn](https://www.linkedin.com/in/mwragg).

---

<sub>🤖 This README updates itself every day using [PowerShell](.github/workflows/Update-Readme.ps1) and [GitHub Actions](.github/workflows/update-readme.yml).</sub>
