# Nuvio CN Providers

A curated collection of filtered provider manifests for Nuvio.

## Provider manifests

Add any of the following manifest URLs in Nuvio:

| Collection | Providers | Manifest |
|---|---:|---|
| Yoru (filtered) | 19 | [Open manifest](https://raw.githubusercontent.com/123Jack007/nuvio-cn-providers/main/yoru/manifest.json) |
| Dustico (filtered) | 14 | [Open manifest](https://raw.githubusercontent.com/123Jack007/nuvio-cn-providers/main/dustico/manifest.json) |
| CB Providers (filtered) | 20 | [Open manifest](https://raw.githubusercontent.com/123Jack007/nuvio-cn-providers/main/cb/manifest.json) |

## What was changed

- Removed duplicate scraper IDs within each source.
- Excluded providers clearly targeted at Arabic-language or India-specific catalogs.
- Excluded entries identified as disabled, notably slow, incompatible, or requiring unnecessary credentials.
- Retained other providers where their metadata did not clearly indicate regional targeting.

The three collections remain separate. They are not merged into a single manifest.

## Important notes

- These are community-maintained filtered manifests, not official Nuvio releases.
- Provider availability, playback quality, subtitle coverage, and regional accessibility are not guaranteed.
- The manifest entries currently reference JavaScript provider files hosted by their respective upstream repositories. Those files have not been mirrored into this repository.
- Nuvio compatibility and runtime behavior have not yet been independently verified on every platform, including Apple TV / tvOS.
- A manifest URL being reachable does not mean its provider services will be reachable on your network.
- Please respect the laws and copyright rules that apply in your location, and use content sources you are authorized to access.

## Credits and licensing

Provider metadata and JavaScript files remain associated with their respective upstream projects and authors. This repository currently provides filtered manifest indexes; it does not claim ownership of upstream provider code. Please refer to each upstream repository for its license, attribution requirements, and redistribution terms.

## Repository

[123Jack007/nuvio-cn-providers](https://github.com/123Jack007/nuvio-cn-providers)
