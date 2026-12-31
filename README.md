<div align='center'>
  <a href="https://www.producthunt.com/posts/zealot?utm_source=badge-featured&utm_medium=badge&utm_souce=badge-zealot" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=322207&theme=light" style="width: 250px; height: 54px" width="250" height="54" /></a>

  <h1>Zealot</h1>

  <h4>
    Continuous everything. Automate the lifecycle of your apps. Connect your CI to build in the cloud, test on thousands of real devices, distribute to beta testers and app stores. All in one place. En Taro Adun! 🖖
  </h4>

  <a href="https://github.com/tryzealot/zealot/blob/develop/CHANGELOG.md">
    <img alt="changelog" src="https://img.shields.io/github/v/release/tryzealot/zealot?include_prereleases">
  </a>
  <a href="https://ghcr.io/tryzealot/zealot">
    <img alt="docker image" src="https://img.shields.io/docker/pulls/tryzealot/zealot.svg">
  </a>
  <a href="https://t.me/+csa3Y2KOx44wMGRl">
    <img alt="chat on telegram" src="https://img.shields.io/badge/chat-on%20telegram-important.svg">
  </a>
  <a title="Crowdin" target="_blank" href="https://crowdin.com/project/zealot"><img src="https://badges.crowdin.net/zealot/localized.svg"></a>
  <a href="https://codeclimate.com/github/tryzealot/zealot/maintainability">
    <img alt="codeclimate" src="https://api.codeclimate.com/v1/badges/f79b2fed0ce166b2ea2c/maintainability" />
  </a>
  <a href="https://www.codacy.com/gh/tryzealot/zealot/dashboard?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=tryzealot/zealot&amp;utm_campaign=Badge_Grade">
    <img alt="codacy" src="https://app.codacy.com/project/badge/Grade/5e5c7bbeb1214fa39b11a7414f0d7171"/>
  </a>

  <div>
    <a href="https://zealot.ews.im/docs/self-hosted">Install</a> •
    <a href="https://zealot.ews.im/docs/developer-guide/api">REST API</a> •
    <a href="https://zealot.ews.im/docs/developer-guide">Developer guide</a> •
    <a href="https://zealot.ews.im/docs/user-guide">User guide</a>
  </div>
</div>

![Zealot Showcase](https://github.com/tryzealot/docs/blob/main/static/img/showcase-light.png#gh-light-mode-only)
![Zealot Showcase](https://github.com/tryzealot/docs/blob/main/static/img/showcase-dark.png#gh-dark-mode-only)

> **This is a private fork** of [tryzealot/zealot](https://github.com/tryzealot/zealot)
> (branch `en-locale-default`) maintained for self-hosted deployment.
> Its purpose is a complete, high-quality **English localization** of the Zealot
> admin UI, plus a staff engineering review
> ([STAFF_ENGINEERING_REVIEW_2026-12-29.md](STAFF_ENGINEERING_REVIEW_2026-12-29.md)).
> The English locale file is bind-mounted read-only into the production Docker
> container (see `../zealot-deploy/docker-compose.yml`), so changes here take
> effect on the next container (re)creation.

## Features (from upstream)

- 🌏 **Multi-platform app hosting**: macOS, iOS, Android (apk/aab), Windows, Linux and generic platforms
- 📱 **Test devices under one roof**: automatically sync iOS test-device info; register new devices to the Apple Developer portal in one click
- 🧑‍💻 **Rich developer toolkit**: REST API, [iOS][zealot-ios-sdk] and [Android][android-android-sdk] SDKs, and the [fastlane][fastlane-plugin-zealot] automation plugin
- 💥 **Dissect what's inside your apps**: parse metadata of iOS/Android app binaries and iOS provisioning profiles
- 🚨 **Built-in event notifications**: customize incoming webhooks to any notification service
- 🗄 **Multi-channel management**: organize app channels freely by scenario and product shape
- 🎳 **Multi-architecture deployment**: amd64/arm64 with a variety of deployment options
- 🔑 **Third-party sign-in**: Feishu, GitLab, GitHub, Google, LDAP and OIDC out of the box
- 🌑 **Dark mode**: switch between light and dark at will

## Live demo (upstream)

- Demo site: https://tryzealot.ews.im
- English account: `en_admin@zealot.com` / `ze@l0t`

> **Note**: the demo environment is re-initialized daily and carries no warranty;
> do not rely on it for anything important.

## Fork-specific notes

- **Base**: upstream `develop` @ `b6597f3b`; production image runs tag `6.2.2` (`4e60b233`).
  The histories are grafted — see the staff engineering review for why a plain
  rebase is impossible and how to rebase with `git rebase --onto 4e60b233`.
- **Locale coverage**: `config/locales/zealot/en.yml` covers every key present in
  the 6.2.2 tag's file (verified by parsed key-set diff and by resolving every
  key through the `i18n` gem inside the running production container).
- **Remotes**: `origin` = this private fork (push allowed); `upstream` =
  tryzealot/zealot (fetch only, push URL disabled).

## Become a donor (upstream)

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/sponsors/icyleaf">
        <img src="https://camo.githubusercontent.com/369f5e3f574fd9693f5b1b6e193eb5211827ccacd0eec91ede06f7574e20f0c7/68747470733a2f2f6769746875622e6769746875622e636f6d2f696d616765732f6d6f64756c65732f736974652f73706f6e736f72732f6c6f676f2d6d6f6e612e737667" width="46" height="46" alt="Github Sponsor" title="Become a Github Sponsor" />
      </a><br />
      <sub>Become A Sponsor</sub>
    </td>
    <td align="center">
      <a href="https://buymeacoffee.com/icyleaf">
        <img src="https://studio.buymeacoffee.com/assets/img/bmc-meta-new/new/apple-icon-120x120.png" height="46" width="46" alt="Buy Me A Coffee" title="Buy Me A Coffee" />
      </a><br />
      <sub>Buy Me A Beer</sub>
    </td>
  </tr>
</table>

## Development statistics

![Alt](https://repobeats.axiom.co/api/embed/caba5e356c0e8258d395aaa9f70fec475a2eb643.svg "Repobeats analytics image")

## License

[MIT][mit-link]

[zealot-ios-sdk]: https://github.com/tryzealot/zealot-ios
[android-android-sdk]: https://github.com/tryzealot/zealot-android
[fastlane-plugin-zealot]: https://github.com/tryzealot/fastlane-plugin-zealot
[mit-link]: https://github.com/tryzealot/zealot/blob/develop/LICENSE