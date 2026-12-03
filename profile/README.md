<a href="https://github.com/rubythems"><img alt="rubythems Logo by Aboling0, CC BY-SA 4.0" src="https://logos.galtzo.com/assets/images/rubythems/avatar-192px.svg" width="14%" align="right"/></a>

# RubyThems

<!-- kettle-sponsors:shields:start -->
<a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/healthsherpa.svg" alt="sponsor: HealthSherpa"></a> <a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/microsoft.svg" alt="compute: Microsoft"></a> <a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/github.svg" alt="services: GitHub"></a>
<!-- kettle-sponsors:shields:end -->

RubyThems builds federated Ruby gem server experiments and package URL (`purl`-spec)
tooling for installing gems from alternate registries alongside RubyGems.

## Community And Support

[![Ruby Users Forum][ruby-forum-img]][ruby-forum]
[![Live Chat on Discord][discord-img]][discord]

Use [Ruby Users Forum][ruby-forum] for longer-form design notes and support
threads. Discord is available for live coordination.

### Financial Support

Support RubyThems through [Open Collective][fund],
[GitHub Sponsors][sponsor], or [Liberapay][liberapay].

### Corporate Sponsorship

<!-- kettle-sponsors:cards:start -->
<a href="https://healthsherpa.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/healthsherpa.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/healthsherpa.svg" align="top" alt="Sponsor: HealthSherpa - GitHub Sponsors =&gt; @pboling (maintainer)"></picture></a> <a href="https://opensource.microsoft.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/microsoft.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/microsoft.svg" align="top" alt="Sponsor: Microsoft - Azure compute resources"></picture></a> <a href="https://github.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/github.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/github.svg" align="top" alt="Sponsor: GitHub - Copilot Max"></picture></a>

<sub>Create sponsorship badges for your project with [kettle-sponsors](https://github.com/kettle-dev/kettle-sponsors).</sub>
<!-- kettle-sponsors:cards:end -->

## Projects

| Project | Description | RubyGems | Current CI | Funding |
|---------|-------------|----------|------------|---------|
| [gemserver-purl](https://github.com/rubythems/gemserver-purl) | Enable gemspec & Gemfile dependencies on alternate gemservers via `purl`-spec package URLs. | [![gemserver-purl][gemserver-purl-rank-img]][gemserver-purl-rank] | [![CI Current][gemserver-purl-ci-img]][gemserver-purl-ci] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [gemserver-gem_coop](https://github.com/rubythems/gemserver-gem_coop) | Preset `gemserver-purl` configuration for gems published at `gem.coop`. | [![gemserver-gem_coop][gemserver-gem-coop-rank-img]][gemserver-gem-coop-rank] | [![CI Current][gemserver-gem-coop-ci-img]][gemserver-gem-coop-ci] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [gemserver-gems_bridgetownrb_com](https://github.com/rubythems/gemserver-gems_bridgetownrb_com) | Preset `gemserver-purl` configuration for gems published at `gems.bridgetownrb.com`. | [![gemserver-gems_bridgetownrb_com][gemserver-bridgetown-rank-img]][gemserver-bridgetown-rank] | [![CI Current][gemserver-bridgetown-ci-img]][gemserver-bridgetown-ci] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [them-server](https://github.com/rubythems/them-server) | Federated gem server experiment for us and them. | - | [![CI Current][them-server-ci-img]][them-server-ci] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |

[ruby-forum]: https://www.rubyforum.org/tag/rubythems
[ruby-forum-img]: https://img.shields.io/discourse/topics?server=https%3A%2F%2Fwww.rubyforum.org&style=for-the-badge&logo=discourse&label=Ruby%20Users%20Forum
[discord]: https://discord.gg/3qme4XHNKN
[discord-img]: https://img.shields.io/discord/1373797679469170758?style=for-the-badge&logo=discord
[fund]: https://opencollective.com/galtzo-floss
[sponsor]: https://github.com/sponsors/pboling
[liberapay]: https://liberapay.com/pboling/donate
[gemserver-purl-rank]: https://bestgems.org/gems/gemserver-purl
[gemserver-purl-rank-img]: https://img.shields.io/gem/rd/gemserver-purl.svg
[gemserver-purl-ci]: https://github.com/rubythems/gemserver-purl/actions/workflows/current.yml
[gemserver-purl-ci-img]: https://github.com/rubythems/gemserver-purl/actions/workflows/current.yml/badge.svg?branch=main
[gemserver-gem-coop-rank]: https://bestgems.org/gems/gemserver-gem_coop
[gemserver-gem-coop-rank-img]: https://img.shields.io/gem/rd/gemserver-gem_coop.svg
[gemserver-gem-coop-ci]: https://github.com/rubythems/gemserver-gem_coop/actions/workflows/current.yml
[gemserver-gem-coop-ci-img]: https://github.com/rubythems/gemserver-gem_coop/actions/workflows/current.yml/badge.svg?branch=main
[gemserver-bridgetown-rank]: https://bestgems.org/gems/gemserver-gems_bridgetownrb_com
[gemserver-bridgetown-rank-img]: https://img.shields.io/gem/rd/gemserver-gems_bridgetownrb_com.svg
[gemserver-bridgetown-ci]: https://github.com/rubythems/gemserver-gems_bridgetownrb_com/actions/workflows/current.yml
[gemserver-bridgetown-ci-img]: https://github.com/rubythems/gemserver-gems_bridgetownrb_com/actions/workflows/current.yml/badge.svg?branch=main
[them-server-ci]: https://github.com/rubythems/them-server/actions/workflows/current.yml
[them-server-ci-img]: https://github.com/rubythems/them-server/actions/workflows/current.yml/badge.svg?branch=main
