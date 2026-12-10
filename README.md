# Cristian Chiriac

**Detection Engineer · Threat Hunter · Open Source Contributor**

I work on detection engineering and threat hunting, and I spend a good part of my open-source time on Apache Caldera, the adversary emulation platform. Most of my other upstream fixes land in tools defenders depend on every day: Sigma backends, Velociraptor, OpenCTI connectors and cloud compliance checks.

<!-- BEGIN UPSTREAM TOTAL -->
**168** merged upstream pull requests · **109** upstream repositories
<!-- END UPSTREAM TOTAL -->

![Profile views](https://komarev.com/ghpvc/?username=cristianchiriac&label=Profile+views&color=0a0a0a&style=flat-square)

---

## Featured project · Apache Caldera (incubating)

<table>
  <tr>
    <td width="190" align="center" valign="middle">
      <a href="https://github.com/apache/caldera">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/caldera-logo-dark-theme.png">
          <img src="assets/caldera-logo-light-theme.png" width="150" alt="Apache Caldera logo">
        </picture>
      </a>
    </td>
    <td valign="middle">
      <a href="https://github.com/apache/caldera"><b>apache/caldera</b></a> is an automated adversary emulation platform built on MITRE ATT&amp;CK, now in incubation at the Apache Software Foundation.<br><br>
      I contribute to the core platform as an outside contributor. My current work makes Caldera easier to install, configure and support: catching broken installs and bad configuration before the server starts, and producing diagnostics that are safe to share.<br><br>
      <a href="https://github.com/apache/caldera">Project</a> · <a href="https://github.com/apache/caldera/pulls?q=is%3Apr+author%3Acristianchiriac">My Caldera pull requests</a>
    </td>
  </tr>
</table>

### Selected contributions

| Pull request | What it does | Status |
| --- | --- | --- |
| [#3447](https://github.com/apache/caldera/pull/3447) | Privacy-preserving support diagnostic bundles: an allowlisted report that leaves out credentials and operational data | ![#3447 status](https://img.shields.io/github/pulls/detail/state/apache/caldera/3447?style=flat-square&label=) |
| [#3446](https://github.com/apache/caldera/pull/3446) | Install Python dependencies only for the plugins you enable | ![#3446 status](https://img.shields.io/github/pulls/detail/state/apache/caldera/3446?style=flat-square&label=) |
| [#3445](https://github.com/apache/caldera/pull/3445) | Configuration validator that reports file, line, column and a suggested fix before startup | ![#3445 status](https://img.shields.io/github/pulls/detail/state/apache/caldera/3445?style=flat-square&label=) |
| [#3442](https://github.com/apache/caldera/pull/3442) | Check Node.js and Go versions against plugin requirements (builds on #3441) | ![#3442 status](https://img.shields.io/github/pulls/detail/state/apache/caldera/3442?style=flat-square&label=) |
| [#3441](https://github.com/apache/caldera/pull/3441) | Standalone installation doctor for dependencies, plugins and the frontend build | ![#3441 status](https://img.shields.io/github/pulls/detail/state/apache/caldera/3441?style=flat-square&label=) |
| [#3419](https://github.com/apache/caldera/pull/3419) | Fix the `wheel`/`packaging` dependency conflict. Shipped unchanged in Caldera 5.4.0 through [#3432](https://github.com/apache/caldera/pull/3432) | ![#3432 status](https://img.shields.io/github/pulls/detail/state/apache/caldera/3432?style=flat-square&label=via%20%233432) |
| [#3417](https://github.com/apache/caldera/pull/3417) | Correct the versioned clone command in the installation docs | ![#3417 status](https://img.shields.io/github/pulls/detail/state/apache/caldera/3417?style=flat-square&label=) |

<table>
  <tr>
    <td valign="top" width="50%">
      <b>What I work on now</b><br><br>
      Platform development<br>
      Installation and configuration tooling<br>
      Dependency compatibility<br>
      Supportability and safe diagnostics<br>
      Installation documentation
    </td>
    <td valign="top" width="50%">
      <b>Where I want to go next</b><br><br>
      Security hardening, release validation and regression testing<br>
      Adversary emulation and purple teaming<br>
      Detection-as-Code and automated detection validation<br>
      Measuring MITRE ATT&amp;CK coverage
    </td>
  </tr>
</table>

---

## Other open-source work

| Project | Selected contributions |
| --- | --- |
| **[SigmaHQ](https://github.com/SigmaHQ)** | Fixed OR/AND precedence bugs that silently widened generated queries in the [Splunk](https://github.com/SigmaHQ/pySigma-backend-splunk/pull/77) and [CrowdStrike](https://github.com/SigmaHQ/pySigma-backend-crowdstrike/pull/25) backends. Ported several backends and pipelines to pySigma 2.0. |
| **[Velociraptor](https://github.com/Velocidex/velociraptor)** | Replaced [revoked ATT&amp;CK technique IDs](https://github.com/Velocidex/velociraptor/pull/5047) in artifacts and fixed [process creation times](https://github.com/Velocidex/velociraptor/pull/5075) in Windows process listings. |
| **[OpenCTI connectors](https://github.com/OpenCTI-Platform/connectors)** | Stopped the [CrowdStrike connector](https://github.com/OpenCTI-Platform/connectors/pull/7682) from paginating after API errors and fixed [AlienVault timestamp parsing](https://github.com/OpenCTI-Platform/connectors/pull/7784). |
| **[Steampipe AWS Compliance](https://github.com/turbot/steampipe-mod-aws-compliance)** | Fixed controls that reported the wrong result, including an [audit logging check that always passed](https://github.com/turbot/steampipe-mod-aws-compliance/pull/1011) and [inverted root access key checks](https://github.com/turbot/steampipe-mod-aws-compliance/pull/1010). |
| **[ComplianceAsCode](https://github.com/ComplianceAsCode/content)** | Corrected CIS benchmark mappings for [Amazon Linux 2023](https://github.com/ComplianceAsCode/content/pull/15165) and [Debian 12](https://github.com/ComplianceAsCode/content/pull/15164). |

**Personal project:** [Local Mail Guardian](https://github.com/cristianchiriac/Yahoo-IMAP-Spam-Cleaner), a local phishing and spam scanner for Yahoo Mail. It explains which signals flagged each message and starts in dry-run mode.

---

## Focus areas

<table>
  <tr>
    <th align="left" width="33%">Security operations</th>
    <th align="left" width="34%">Detection engineering and automation</th>
    <th align="left" width="33%">Security research</th>
  </tr>
  <tr>
    <td valign="top">Threat hunting<br>Detection engineering<br>Incident response<br>OT/ICS security</td>
    <td valign="top">Detection-as-Code<br>SIEM integrations<br>Detection validation<br>CI/CD workflows<br>MITRE ATT&amp;CK</td>
    <td valign="top">Adversary emulation<br>Purple teaming<br>Open-source security<br>AI security</td>
  </tr>
</table>

**Tools I work with:** Splunk Enterprise Security · Google SecOps · Apache Caldera · Sigma · OpenCTI · GitHub Actions · Windows security · Python

---

## Open-source activity

<!-- BEGIN AUTO-GENERATED CONTRIBUTIONS -->
Of the 109 upstream repositories I contributed to, 34 merged two or more of my pull requests.

[Browse my merged upstream PRs](https://github.com/search?q=author%3Acristianchiriac+is%3Apr+is%3Amerged+is%3Apublic+-user%3Acristianchiriac&type=pullrequests) · Updated 10 Dec 2026 (UTC).
<!-- END AUTO-GENERATED CONTRIBUTIONS -->

<a href="https://github.com/stats-organization/github-stats-extended">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=cristianchiriac&amp;show_icons=true&amp;hide_rank=true&amp;hide_border=true&amp;bg_color=00000000&amp;title_color=EDEDED&amp;text_color=B5B5B5&amp;icon_color=EDEDED">
    <img height="165" src="https://github-stats-extended.vercel.app/api?username=cristianchiriac&amp;show_icons=true&amp;hide_rank=true&amp;hide_border=true&amp;bg_color=00000000&amp;title_color=0A0A0A&amp;text_color=363636&amp;icon_color=0A0A0A" alt="GitHub profile statistics for cristianchiriac">
  </picture>
</a>
<a href="https://github.com/stats-organization/github-stats-extended">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs?username=cristianchiriac&amp;layout=compact&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true&amp;custom_title=Public%20repository%20languages&amp;title_color=EDEDED&amp;text_color=B5B5B5">
    <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs?username=cristianchiriac&amp;layout=compact&amp;hide_border=true&amp;bg_color=00000000&amp;disable_animations=true&amp;custom_title=Public%20repository%20languages&amp;title_color=0A0A0A&amp;text_color=363636" alt="Public repository languages for cristianchiriac">
  </picture>
</a>

<a href="https://github.com/DenverCoder1/github-readme-streak-stats">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=cristianchiriac&amp;hide_border=true&amp;background=00000000&amp;ring=EDEDED&amp;fire=EDEDED&amp;currStreakNum=EDEDED&amp;sideNums=EDEDED&amp;currStreakLabel=EDEDED&amp;sideLabels=B5B5B5&amp;dates=8B8B8B&amp;stroke=363636">
    <img src="https://streak-stats.demolab.com/?user=cristianchiriac&amp;hide_border=true&amp;background=00000000&amp;ring=0A0A0A&amp;fire=0A0A0A&amp;currStreakNum=0A0A0A&amp;sideNums=0A0A0A&amp;currStreakLabel=0A0A0A&amp;sideLabels=363636&amp;dates=6B6B6B&amp;stroke=D0D0D0" alt="Current and longest GitHub contribution streaks for cristianchiriac">
  </picture>
</a>

<sub>Language statistics reflect public repositories only and are not a measure of proficiency.</sub>

<!--
Enable after cristianchiriac/github-stats publishes overview.svg on its generated branch.

![GitHub statistics for cristianchiriac](https://github.com/cristianchiriac/github-stats/blob/generated/overview.svg#gh-dark-mode-only)
![GitHub statistics for cristianchiriac](https://github.com/cristianchiriac/github-stats/blob/generated/overview.svg#gh-light-mode-only)

[Generated with jstrieb/github-stats](https://github.com/jstrieb/github-stats)
-->
