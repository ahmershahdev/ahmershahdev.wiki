# RackLedger

Auditable server deployment history with a microversioned API, retry-safe events, failure analytics and SHA-256 integrity verification.

[Project page](https://ahmershahdev.github.io/ahmershahdev/projects/rackledger/) · [Narrated walkthrough (1:47)](https://ahmershahdev.github.io/ahmershahdev/projects/rackledger/walkthrough-720.mp4) · [Case study (6 min)](https://ahmershahdev.github.io/ahmershahdev/projects/rackledger/case-study.html) · [Article (7 min)](https://ahmershahdev.github.io/ahmershahdev/projects/rackledger/article.html)

| Deployment overview | Deployment detail |
| --- | --- |
| ![Sample deployment overview](https://raw.githubusercontent.com/ahmershahdev/ahmershahdev/master/projects/rackledger/overview.webp) | ![Failed deployment and verified event chain](https://raw.githubusercontent.com/ahmershahdev/ahmershahdev/master/projects/rackledger/deployment.webp) |
| **Mobile workspace** | **About and installation** |
| ![Mobile dashboard](https://raw.githubusercontent.com/ahmershahdev/ahmershahdev/master/projects/rackledger/mobile.webp) | ![Project documentation](https://raw.githubusercontent.com/ahmershahdev/ahmershahdev/master/projects/rackledger/about.webp) |

## Verification

Five disposable operator containers ran 500 deployment workloads with 5,730 expected HTTP statuses. The measured Python application coverage reached 340/340 branches. The public demo uses seeded data; the performance measurements describe the local audit environment.

- [Canonical source and architecture (archived)](https://github.com/ahmershahdev/rackledger)
- [GitLab source mirror (archived)](https://gitlab.com/ahmershahdev/rackledger)
- [Codeberg source mirror (archived)](https://codeberg.org/ahmershahdev/rackledger)
- [Bitbucket source mirror](https://bitbucket.org/ahmershahdev/rackledger)
- [Signed v1.0.2 container release](https://github.com/ahmershahdev/rackledger/releases/tag/v1.0.2)
- [Artifact Hub container package (Signed, Verified Publisher)](https://artifacthub.io/packages/container/rackledger/rackledger)
- [Release audit](https://github.com/ahmershahdev/rackledger/blob/main/docs/release-audit.md)
